# 40 — Market Guard (Equity Stop, Daily Loss, Subscription TP & Virtual SL/TP)

### Purpose
Show how `Market Guard` (`apps/market-guard`) continuously monitors `bridge.prices.ticks` and `bridge.account.updates` to enforce equity stops/max drawdown, daily loss limits (in broker timezone), subscription take-profit targets (+X%), and virtual SL/TP, using Redlock in `Redis` so duplicate `CLOSE` commands are never emitted.

### Actors
`MT5 Bridge`, `Ark Bridge`, `Kafka`, `Market Guard`, `Redis` (Redlock + state), `MongoDB`, `Outbox Relay`, `Exec Results`, `Notifier`, `Socket Gateway`

### Diagram A: Market Guard Evaluation Flowchart

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    In(["Consume Kafka:<br/>bridge.account.updates OR bridge.prices.ticks"]) --> SaveSnap["Persist accountSnapshots (time-series)<br/>& update Redis live snapshot"]
    SaveSnap --> LoadSubs["Find ACTIVE subscriptions &<br/>OPEN virtual-SL/TP positions"]

    LoadSubs --> C1{"Equity Stop / Max Drawdown<br/>breached (% or amount)?"}
    C1 -->|"Yes"| Lock1["Acquire Redlock:<br/>lock:guard:sub:{subId}:equityStop"]
    Lock1 -->|"Acquired"| Act1["Issue CLOSE all copied positions (origin: GUARD)<br/>Pause or Stop subscription + notify + webhook<br/>account.equity_stop_triggered"]:::danger

    C1 -->|"No"| C2{"Daily Loss Limit breached?<br/>(broker timezone day)"}
    C2 -->|"Yes"| Lock2["Acquire Redlock:<br/>lock:guard:sub:{subId}:dailyLoss"]
    Lock2 -->|"Acquired"| Act2["Pause subscription until next day (broker TZ)<br/>Optionally close/halt new copies + notify user"]:::warn

    C2 -->|"No"| C3{"Subscription TP Target<br/>(+X%) reached?"}
    C3 -->|"Yes"| Lock3["Acquire Redlock:<br/>lock:guard:sub:{subId}:tpTarget"]
    Lock3 -->|"Acquired"| Act3["STOP subscription (+ close if configured)<br/>Notify user + webhook subscription.stopped"]:::happy

    C3 -->|"No"| C4{"Any position virtual SL/TP<br/>hit by current bid/ask tick?"}
    C4 -->|"Yes"| Lock4["Acquire Redlock:<br/>lock:guard:pos:{positionId}:close"]
    Lock4 -->|"Acquired"| Act4["Write outbox CLOSE command (origin: GUARD)<br/>for that position"]:::warn
    C4 -->|"No"| Done(["Wait next tick / update"])
```

### Diagram B: Virtual Stop & Equity Stop Close Sequence

```mermaid
sequenceDiagram
    autonumber
    participant MT5Bridge as MT5 Bridge
    participant Kafka as Kafka
    participant MarketGuard as Market Guard
    participant Redis as Redis
    participant MongoDB as MongoDB
    participant OutboxRelay as Outbox Relay
    participant ExecResults as Exec Results
    participant Notifier as Notifier

    MT5Bridge->>Kafka: Publish bridge.account.updates (or bridge.prices.ticks)
    Kafka->>MarketGuard: Consume update (key: brokerId:login or brokerId:symbol)
    MarketGuard->>MongoDB: Append accountSnapshots & update tradingAccounts.lastSnapshot
    MarketGuard->>MarketGuard: Detect breach (e.g. equity stop triggered)
    MarketGuard->>Redis: Redlock acquire lock:guard:sub:{subId} (TTL e.g. 10s)
    alt Lock already held by concurrent tick/instance
        MarketGuard-->>MarketGuard: Skip duplicate close emission
    else Lock acquired
        MarketGuard->>MongoDB: Tx: Update subscription (PAUSED or STOPPED), insert copyOrders (CLOSE, origin=GUARD), outbox commands + notification + webhook (account.equity_stop_triggered)
        MarketGuard->>Redis: Invalidate subscription cache for leaderId
        OutboxRelay->>Kafka: Publish CLOSE commands to copy.exec.commands.{platform}
        MT5Bridge->>Kafka: Close positions -> copy.exec.results
        Kafka->>ExecResults: Mark positions CLOSED, push live socket updates
        Notifier->>MongoDB: Send equity stop / daily loss email & broker webhook
    end
```

### Steps
1. **Telemetry ingestion**: `Market Guard` consumes `bridge.account.updates` (balance/equity/floating P&L) and `bridge.prices.ticks` (throttled symbol quotes) and appends `accountSnapshots` time-series entries.
2. **Subscription protections**: Evaluates equity stop / max drawdown (% or fixed amount), daily loss limit (resetting at midnight in **broker timezone**), and subscription take-profit target (+X%).
3. **Position virtual stops**: Checks `OPEN` positions carrying virtual SL/TP (for stops platforms cannot represent natively) against latest bid/ask.
4. **Redlock deduplication**: Acquires a short-TTL Redlock in `Redis` per subscription or position before writing `CLOSE` commands (`origin: GUARD`) so simultaneous ticks or parallel consumers never emit duplicate closes.
5. **State update & alert**: Atomically pauses/stops the subscription, invalidates Redis subscription cache, enqueues `CLOSE` commands via `outbox`, sends user email/in-app notification, and fires `account.equity_stop_triggered` / `subscription.paused` / `subscription.stopped` webhooks.

### Failure Handling
- **Redis lock acquisition fails (contention)**: Safe skip; the lock holder handles the close.
- **Redis down**: Fail closed on automatic virtual triggers (log critical alert) rather than risking unbounded duplicate `CLOSE` commands.
- **Daily loss timezone edge**: All timestamps are stored in UTC (`PROMPT.md` §15); daily loss boundaries are computed using the broker's configured timezone (`broker.settings.timezone`).

### Related Files / Modules
- `apps/market-guard/index.js`, `src/modules/marketGuard/`, `src/infra/redis.js`
- Collections: `accountSnapshots`, `tradingAccounts`, `subscriptions`, `positions`, `copyOrders`, `outbox`, `notifications`
