# 42 — Position Reconciliation & Orphan Resolution

### Purpose
Detail the periodic reconciliation job (every 1–5 minutes) and daily mismatch report (`PROMPT.md` §5.18): `Scheduler` requests live open positions from bridges via `bridge.positions.snapshot`, compares them against `MongoDB` `positions`, resolves the three orphan/mismatch cases, and resolves stuck `UNKNOWN` orders.

### Actors
`Scheduler` (`apps/scheduler`), `Outbox Relay`, `Kafka`, `MT5 Bridge` / `Ark Bridge`, `MongoDB` (`positions`, `copyOrders`, `tradingAccounts`, `notifications`, `outbox`, `auditLogs`), `Notifier`, `Admin`

### Diagram A: Reconciliation Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Scheduler as Scheduler
    participant MongoDB as MongoDB
    participant OutboxRelay as Outbox Relay
    participant Kafka as Kafka
    participant MT5Bridge as MT5 Bridge
    participant Notifier as Notifier
    participant Admin as Admin

    Note over Scheduler: BullMQ cron every 1-5 min (plus daily report job)
    Scheduler->>MongoDB: Fetch active follower tradingAccounts grouped by brokerId
    Scheduler->>MongoDB: Insert outbox (bridge.control.requests: bridge.positions.snapshot)
    OutboxRelay->>Kafka: Publish bridge.positions.snapshot (key: brokerId)
    Kafka->>MT5Bridge: Query live open positions on MT5/Ark server
    MT5Bridge->>Kafka: Publish snapshot to bridge.control.responses
    Kafka->>Scheduler: Consume snapshot (tickets, symbols, sides, volumes, sl, tp)

    Scheduler->>MongoDB: Load DB OPEN positions & UNKNOWN copyOrders for those accounts
    Scheduler->>Scheduler: Diff broker snapshot vs DB state (see Decision Flowchart)
    Scheduler->>MongoDB: Apply safe auto-fixes + insert alerts/outbox + auditLogs
    Notifier->>MongoDB: Send mismatch alerts / daily per-broker mismatch report
    Admin->>MongoDB: Inspect unresolved mismatches on Admin Execution Monitor
```

### Diagram B: Diff & Orphan Resolution Flowchart

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Diff(["Compare Broker Snapshot vs DB OPEN Positions"]) --> Match{"Match by<br/>accountId + ticket?"}

    Match -->|"In Both: Same volume"| OK["In sync (no action)"]:::happy

    Match -->|"In Both: Volume mismatch"| VolDiff["Update DB remaining volume to match broker<br/>(or handle missed partial close)<br/>Log mismatch + alert Admin/Broker"]:::warn

    Match -->|"In DB OPEN,<br/>Missing at Broker"| DBOnly["Closed at broker (missed SL/TP/SO/manual event)<br/>Mark DB position CLOSED (recon) + notify user"]:::warn

    Match -->|"At Broker,<br/>Missing in DB"| CheckUnk{"Matches a stuck UNKNOWN<br/>or SENT copyOrder (comment/magic)?"}
    CheckUnk -->|"Yes (CT: comment match)"| HealUnk["Resolve copyOrder UNKNOWN -> FILLED<br/>Create missing position + positionLink!"]:::happy
    CheckUnk -->|"No (untracked / manual)"| Untracked["Import as MANUAL position (or flag orphan)<br/>Raise Admin/Broker mismatch alert"]:::danger
```

### Steps
1. **Schedule snapshot (1–5)**: Every 1–5 minutes, BullMQ in `Scheduler` queries active follower accounts and emits `bridge.positions.snapshot` over `bridge.control.requests` (keyed by `brokerId`).
2. **Receive broker truth (6)**: `MT5 Bridge` / `Ark Bridge` returns the authoritative list of open tickets, volumes, prices, SL/TP, comments (`CT:...`), and magic numbers on `bridge.control.responses`.
3. **Compare & heal (7–8 & Diagram B)**:
   - **Open at broker, missing in DB**: If `comment` matches a stuck `UNKNOWN` `copyOrder`, resolve it to `FILLED` and create `positions` + `positionLinks`; otherwise record/import as untracked/manual and raise an alert.
   - **Open in DB, missing at broker**: Mark DB `positions` as `CLOSED` (missed bridge close/SL/TP event) and notify the user.
   - **Volume mismatch**: Sync DB volume to broker truth (missed partial close) and log mismatch for daily report.
4. **Daily mismatch report (9–10)**: A daily BullMQ job aggregates all discrepancies per broker and delivers a summary report to Admin/brokers.

### Failure Handling
- **Snapshot arrives mid-execution**: Only compare positions older than a short grace window (e.g., 10 s) so in-flight `OPEN`/`CLOSE` commands aren't falsely flagged as orphans.
- **Bridge unreachable**: Skip reconciliation for brokers whose circuit breaker is `OPEN` and retry next cycle.

### Related Files / Modules
- `apps/scheduler/index.js`, `src/jobs/`, `src/modules/execution/`
- Collections: `positions`, `positionLinks`, `copyOrders`, `tradingAccounts`, `outbox`, `notifications`, `auditLogs`
