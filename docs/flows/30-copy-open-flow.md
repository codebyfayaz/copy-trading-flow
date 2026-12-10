# 30 — Copy Engine: Open Flow (End-to-End & Per-Follower Pipeline)

### Purpose
Document the core trade-copying open flow end-to-end—from leader execution in MT5/Ark through normalization, deduplication, fan-out calculation (< 100 ms p95 for 1,000 followers), atomic `copyOrders` + `outbox` persistence, bridge execution, and result processing—along with the per-follower decision pipeline producing `PENDING` or `SKIPPED` reason codes.

### Actors
`MT5 Bridge`, `Ark Bridge`, `Kafka`, `Normalizer`, `Copy Engine`, `Redis`, `MongoDB`, `Outbox Relay`, `Exec Results`, `Notifier`, `Socket Gateway`

### Diagram A: End-to-End Copy Open Sequence

```mermaid
sequenceDiagram
    autonumber
    participant MT5Bridge as MT5 Bridge
    participant Kafka as Kafka
    participant Normalizer as Normalizer
    participant CopyEngine as Copy Engine
    participant Redis as Redis
    participant MongoDB as MongoDB
    participant OutboxRelay as Outbox Relay
    participant ExecResults as Exec Results
    participant Notifier as Notifier
    participant SocketGateway as Socket Gateway

    MT5Bridge->>Kafka: Publish raw trade event to mt5.trade.events (key: brokerId:login)
    Kafka->>Normalizer: Consume raw event (or ark.trade.events from Ark Bridge)
    Normalizer->>Normalizer: Translate via mt5.js/ark.js adapter + Zod validate
    Normalizer->>Kafka: Emit canonical POSITION_OPENED to trade.events.normalized (key: leaderAccountId)

    Kafka->>CopyEngine: Consume event (ordered per leaderAccountId)
    CopyEngine->>Redis: SETNX dedupe key (platform:brokerId:login:ticket:eventType) + TTL
    alt Duplicate in Redis or MongoDB processedEvents
        CopyEngine-->>CopyEngine: Ack & ignore duplicate event
    else Fresh event
        CopyEngine->>MongoDB: Insert processedEvents (TTL 7d) + check if account is ACTIVE leader
        alt Not an active leader community
            CopyEngine->>MongoDB: If known user account, save as normal position only
        else Active leader
            CopyEngine->>MongoDB: Save leaderPositions (status=OPEN)
            CopyEngine->>Redis: Load active subscriptions (fallback MongoDB) & check killSwitches
            CopyEngine->>CopyEngine: Parallel fan-out (bounded concurrency): symbol map, filters, lot calc, SL/TP, margin hint
            CopyEngine->>MongoDB: Tx: Insert copyOrders (PENDING or SKIPPED) + outbox (copy.exec.commands.{platform})
            OutboxRelay->>MongoDB: Poll/stream PENDING outbox records
            OutboxRelay->>Kafka: Publish commands (commandId, expiresAt +5s, key: followerBrokerId:login)
        end
    end

    Kafka->>MT5Bridge: Deliver command from copy.exec.commands.mt5 (or copy.exec.commands.ark)
    MT5Bridge->>MT5Bridge: Check commandId dedupe & expiresAt -> execute on MT5
    MT5Bridge->>Kafka: Publish result (FILLED/REJECTED/etc.) to copy.exec.results
    Kafka->>ExecResults: Consume result
    ExecResults->>MongoDB: Tx: Update copyOrders, create positions (COPY) & positionLinks, write outbox (notif + webhook)
    ExecResults->>Redis: Publish position.opened & copy.order.updated via pub/sub
    SocketGateway-->>SocketGateway: Broadcast to leader:{id} & user:{id} rooms
    Notifier->>MongoDB: Consume outbox -> send webhooks & opted-in emails
```

### Diagram B: Per-Follower Decision Pipeline (Copy Engine Fan-Out)

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef skip fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Sub(["Active Subscription<br/>(followerAccountId, settingsVersion)"]) --> KS{"Kill switch active?<br/>(Global / Broker / Leader / Symbol)"}
    KS -->|"Yes"| S_KS["SKIPPED: KILL_SWITCH_ACTIVE"]:::skip
    KS -->|"No"| SymMap{"Map leader symbol -> canonical<br/>-> follower brokerSymbol?"}
    SymMap -->|"No mapping"| S_MAP["SKIPPED: SYMBOL_NOT_MAPPED<br/>(alert broker)"]:::skip
    SymMap -->|"Mapped"| SymFilt{"Passes whitelist/blacklist<br/>& follower symbol tradeMode?"}
    SymFilt -->|"No"| S_FILT["SKIPPED: SYMBOL_FILTERED"]:::skip
    SymFilt -->|"Yes"| DirFilt{"Side matches copyDirection<br/>(BOTH / BUY_ONLY / SELL_ONLY / REVERSE)?"}
    DirFilt -->|"No"| S_DIR["SKIPPED: DIRECTION_FILTERED"]:::skip
    DirFilt -->|"Yes"| Hours{"Inside subscription<br/>tradingHours window?"}
    Hours -->|"No"| S_HRS["SKIPPED: OUTSIDE_TRADING_HOURS"]:::skip
    Hours -->|"Yes"| DailyLoss{"Daily loss limit<br/>not breached?"}
    DailyLoss -->|"Breached"| S_DL["SKIPPED: DAILY_LOSS_REACHED"]:::skip
    DailyLoss -->|"OK"| MaxPos{"Open copied positions < maxOpen<br/>& exposure < maxTotalExposure?"}
    MaxPos -->|"Exceeded"| S_EXP["SKIPPED: MAX_EXPOSURE_OR_POSITIONS"]:::skip
    MaxPos -->|"OK"| Slip{"Market drift <=<br/>maxSlippage?"}
    Slip -->|"Moved too far"| S_SLP["SKIPPED: SLIPPAGE_EXCEEDED"]:::skip
    Slip -->|"OK"| LotCalc["Calculate Lot + Normalize to<br/>volumeMin/Step/Max + Clamp"]
    LotCalc -->|"Rounds < volumeMin"| S_LOT["SKIPPED: LOT_TOO_SMALL"]:::skip
    LotCalc -->|"Valid volume"| SLTP["Resolve SL/TP (native vs virtual)<br/>+ optional margin hint"]
    SLTP --> Emit["Create copyOrder (PENDING)<br/>+ Outbox command (expiresAt +5s)"]:::happy
```

### Steps
1. **Bridge ingestion (1–4)**: `MT5 Bridge` / `Ark Bridge` publishes raw events to `mt5.trade.events` / `ark.trade.events`; `Normalizer` translates via `src/events/adapters/{mt5,ark}.js`, validates with Zod, and emits `POSITION_OPENED` to `trade.events.normalized` keyed by `leaderAccountId`.
2. **Deduplication (5–7)**: `Copy Engine` performs a fast Redis `SETNX` check on `(platform, brokerId, accountLogin, ticket, eventType)` backed by `processedEvents` unique index in `MongoDB`.
3. **Leader verification & persistence (8–10)**: Non-leader trades are recorded as regular user positions if applicable; active leader trades create a `leaderPositions` document (`OPEN`).
4. **Subscription & kill-switch load (11)**: Reads active subscriptions from Redis cache (invalidated on subscription/leader changes) and checks global, broker, leader, and symbol `killSwitches`.
5. **Parallel follower evaluation (12 & Diagram B)**: Evaluates symbol mapping, filters, trading hours, daily loss, position/exposure caps, slippage pre-check, lot calculation, and SL/TP resolution with bounded concurrency to stay under 100 ms p95 for 1,000 followers.
6. **Atomic write & relay (13–15)**: `copyOrders` (`PENDING` or `SKIPPED`) and `outbox` command records (`commandId`, `correlationId`, `comment: CT:<leaderShortId>:<copyOrderId>`, `expiresAt`) commit in one MongoDB transaction; `Outbox Relay` publishes to `copy.exec.commands.{platform}` keyed by `followerBrokerId:accountLogin`.
7. **Execution & downstream (16–22)**: Bridges execute, emit `copy.exec.results`, and `Exec Results` creates `positions` (`COPY`) + `positionLinks`, then notifies `Socket Gateway` and `Notifier`.

### Failure Handling
- **Invalid schema**: `Normalizer` or `Copy Engine` routes malformed messages to `*.dlq`.
- **Missing symbol mapping**: Marks `copyOrder` as `SKIPPED (SYMBOL_NOT_MAPPED)` and raises an alert to the broker.
- **Sub-minimum lot**: Marks `copyOrder` as `SKIPPED (LOT_TOO_SMALL)` without sending a doomed bridge command.
- **Bridge down / circuit breaker**: Kill switch or broker pause drops fan-out cleanly before writing commands.

### Related Files / Modules
- `apps/copy-engine/index.js`, `apps/exec-results/index.js`
- `src/modules/copyEngine/`, `src/modules/execution/`, `src/events/adapters/{mt5,ark}.js`
- Collections: `processedEvents`, `leaderPositions`, `subscriptions`, `symbols`, `killSwitches`, `copyOrders`, `outbox`, `positions`, `positionLinks`
- `docs/flows/OPEN_QUESTIONS.md` (#8 on standardized `SKIPPED` reason code enum)
