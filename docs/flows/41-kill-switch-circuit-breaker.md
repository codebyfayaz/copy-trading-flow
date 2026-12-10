# 41 — Kill Switches & Bridge Heartbeat Circuit Breaker

### Purpose
Document the hierarchical kill-switch evaluation order (**Global → Broker → Leader → Symbol**) and the bridge heartbeat circuit breaker that monitors `bridge.heartbeat` (every 5 s), pauses copying when a bridge goes silent, alerts Admin/dashboards, and handles recovery.

### Actors
- `Admin` (toggles Global, Broker, Leader, Symbol kill switches via `/api/admin/*`)
- `Broker CRM` / Broker Staff (toggles Broker-level kill switch via `/api/broker-portal/*`)
- `MT5 Bridge` / `Ark Bridge` (emits `bridge.heartbeat` every 5 s)
- `Copy Engine` (evaluates kill-switch hierarchy on every trade event)
- `Market Guard` / Platform Heartbeat Monitor (detects missed heartbeats)
- `MongoDB` (`killSwitches`, `brokers`, `auditLogs`, `outbox`)
- `Redis` (cached kill-switch flags + bridge heartbeat TTL keys)
- `Notifier` & `Socket Gateway`

### Diagram A: Kill-Switch Check Order (Global → Broker → Leader → Symbol)

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Event(["Incoming Trade Event / Manual Pre-Check"]) --> G{"1. GLOBAL Kill Switch<br/>active in Redis/killSwitches?"}
    G -->|"Active"| H1["Drop all copy fan-out<br/>Reason: KILL_SWITCH_GLOBAL"]:::danger
    G -->|"Off"| B{"2. BROKER Kill Switch<br/>(leaderBroker OR followerBroker)<br/>OR Circuit Breaker OPEN?"}
    B -->|"Active / Open"| H2["Drop / SKIPPED for affected broker<br/>Reason: KILL_SWITCH_BROKER / BRIDGE_DOWN"]:::danger
    B -->|"Off"| L{"3. LEADER Kill Switch<br/>active for leaderId?"}
    L -->|"Active"| H3["Drop copy fan-out for leader<br/>Reason: KILL_SWITCH_LEADER"]:::danger
    L -->|"Off"| S{"4. SYMBOL Kill Switch<br/>active for canonicalSymbol?"}
    S -->|"Active"| H4["SKIPPED for this symbol<br/>Reason: KILL_SWITCH_SYMBOL"]:::danger
    S -->|"Off"| Proceed["Proceed with Copy Engine<br/>lot & SL/TP pipeline"]:::happy
```

### Diagram B: Bridge Heartbeat Circuit Breaker & Recovery Sequence

```mermaid
sequenceDiagram
    autonumber
    participant MT5Bridge as MT5 Bridge
    participant Kafka as Kafka
    participant MarketGuard as Market Guard
    participant Redis as Redis
    participant MongoDB as MongoDB
    participant Notifier as Notifier
    participant SocketGateway as Socket Gateway
    participant Admin as Admin

    loop Every 5 seconds (Healthy)
        MT5Bridge->>Kafka: Publish bridge.heartbeat { brokerId, platform, ts } (key: brokerId)
        Kafka->>MarketGuard: Consume heartbeat
        MarketGuard->>Redis: SET bridge:hb:{brokerId} EX 15s (or refresh timestamp)
    end

    Note over MT5Bridge,Redis: Bridge crashes or loses network connectivity
    MarketGuard->>Redis: Periodic / TTL check detects missing heartbeat (> threshold, e.g. 15s)
    MarketGuard->>MongoDB: Tx: Trip circuit breaker (killSwitches/broker pause for brokerId) + auditLogs + outbox (admin alert)
    MarketGuard->>Redis: Set broker circuitBreaker=OPEN + invalidate cache
    SocketGateway-->>Admin: Push outage banner to Admin & Broker dashboards
    Notifier-->>Admin: Alert Admin (bridge outage notification/email)

    Note over MT5Bridge,Admin: Bridge recovers & resumes heartbeating
    MT5Bridge->>Kafka: Publish fresh bridge.heartbeat signals (N consecutive healthy beats)
    MarketGuard->>Redis: Verify healthy heartbeats & check auto-recovery vs manual Admin reset
    Admin->>MongoDB: (If manual reset required) Clear circuit breaker / resume broker copying + auditLogs
    MarketGuard->>Redis: Set circuitBreaker=CLOSED
    SocketGateway-->>Admin: Clear outage banner & trigger reconciliation snapshot
```

### Steps
1. **Kill-switch toggle**: `Admin` (`killswitch.toggle` permission) toggles any scope (`GLOBAL`, `BROKER`, `LEADER`, `SYMBOL`) in `killSwitches` + `auditLogs`; Broker Staff can toggle their own `BROKER` kill switch in the Broker Portal; changes propagate immediately to `Redis`.
2. **Hierarchical check**: `Copy Engine` evaluates kill switches in strict order: `GLOBAL` → `BROKER` (including bridge circuit breaker state) → `LEADER` → `SYMBOL`. Failing early short-circuits fan-out for 1,000+ followers cleanly.
3. **Heartbeat monitoring**: Bridges emit `bridge.heartbeat` every 5 s keyed by `brokerId`. The heartbeat consumer refreshes a Redis key with a short timeout threshold (e.g. 15 s = 3 missed beats).
4. **Circuit breaker trip**: When a bridge stops heartbeating, copying pauses for that broker, dashboards display the outage immediately via `Socket Gateway`, and `Notifier` alerts the Admin.
5. **Recovery & reconciliation**: Once heartbeats resume (and Admin clears or half-open recovery succeeds; see `OPEN_QUESTIONS.md` #14), copying resumes and reconciliation verifies no positions were missed during the outage.

### Failure Handling
- **False positive on single dropped packet**: 3 missed heartbeats (~15 s) avoids flapping on transient 1-second jitter.
- **Orders already in flight when circuit breaker trips**: Short 5 s command `expiresAt` ensures stale commands expire safely instead of executing much later.

### Related Files / Modules
- `src/modules/admin/`, `src/modules/brokers/`, `src/modules/copyEngine/`, `apps/market-guard/index.js`
- Collections: `killSwitches`, `brokers`, `auditLogs`, `outbox`
- `docs/flows/OPEN_QUESTIONS.md` (#14 on auto-recovery vs manual Admin reset)
