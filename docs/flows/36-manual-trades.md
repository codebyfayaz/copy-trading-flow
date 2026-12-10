# 36 — Manual Trades (Open, Modify, Close & Detaching Copied Positions)

### Purpose
Show how users manually open, modify SL/TP, close, or partially close trades from the Web App (`/api/app/*`) or Broker API (`/api/broker/v1/trades/*`) through the same Kafka execution pipeline with `origin: MANUAL`, including how manually closing a copied position sets `DETACHED_MANUAL_CLOSE`.

### Actors
- `Broker User` (via `Web App`) or `Broker CRM` (via `/api/broker/v1/trades/*`)
- `API`
- `MongoDB` (`tradingAccounts`, `symbols`, `brokers`, `positions`, `copyOrders`, `outbox`)
- `Outbox Relay` & `Kafka` (`copy.exec.commands.{platform}`, `copy.exec.results`)
- `MT5 Bridge` / `Ark Bridge`
- `Exec Results`, `Notifier`, `Socket Gateway`

```mermaid
sequenceDiagram
    autonumber
    participant BrokerUser as Broker User
    participant WebApp as Web App
    participant API as API
    participant MongoDB as MongoDB
    participant OutboxRelay as Outbox Relay
    participant Kafka as Kafka
    participant MT5Bridge as MT5 Bridge
    participant ExecResults as Exec Results
    participant SocketGateway as Socket Gateway
    participant Notifier as Notifier

    alt Open Manual Trade
        BrokerUser->>WebApp: Submit open order (accountId, symbol, side, volume, sl?, tp?)
        WebApp->>API: POST /api/app/trades/open (or Broker API POST /trades/open)
    else Close / Partial Close / Modify Existing Position
        BrokerUser->>WebApp: Close, partial close, or modify SL/TP on positionId
        WebApp->>API: POST /trades/{positionId}/close { volume? } or PATCH /trades/{positionId}
    end

    API->>MongoDB: Verify account ownership, tradeAllowed flag, symbol specs (min/step/max), broker limits (maxLot/maxLeverage)
    alt Pre-check fails (trade disabled, invalid volume, unknown symbol/position)
        API-->>WebApp: 400 / 422 VALIDATION_OR_PRECHECK_FAILED
    else Pre-checks pass
        API->>MongoDB: Tx: Insert copyOrder (origin=MANUAL, OPEN|CLOSE|MODIFY, PENDING) + outbox (copy.exec.commands.{platform})
        API-->>WebApp: 202 Order accepted (commandId)
        OutboxRelay->>Kafka: Publish command (origin: MANUAL, key: brokerId:login)
    end

    Kafka->>MT5Bridge: Deliver manual execution command
    MT5Bridge->>Kafka: Execute on MT5/Ark -> publish result to copy.exec.results
    Kafka->>ExecResults: Consume result

    alt Result == FILLED / PARTIAL
        alt Manual Open
            ExecResults->>MongoDB: Tx: Create positions (origin=MANUAL, status=OPEN) + outbox (webhook trade.manual.opened)
        else Manual Full Close of a COPY position
            ExecResults->>MongoDB: Tx: Update positions status=DETACHED_MANUAL_CLOSE, closeReason=MANUAL, pnl + outbox (trade.manual.closed)
            Note over ExecResults,MongoDB: Future leader close events will ignore DETACHED_MANUAL_CLOSE
        else Manual Full Close of a MANUAL position
            ExecResults->>MongoDB: Tx: Update positions status=CLOSED, closeReason=MANUAL + outbox (trade.manual.closed)
        else Manual Partial Close or Modify
            ExecResults->>MongoDB: Update position remaining volume or SL/TP
        end
        ExecResults-->>SocketGateway: Push position.opened / modified / closed + copy.order.updated
        Notifier->>MongoDB: Poll outbox -> dispatch broker webhook
    else Result == REJECTED / FAILED
        ExecResults->>MongoDB: Update copyOrder failure + insert notifications
        ExecResults-->>SocketGateway: Push copy.order.updated + notification.new
    end
```

### Steps
1. **Request entry (1–2)**: User initiates via Web App (`/api/app/*`) or Broker CRM calls `POST /api/broker/v1/trades/open`, `POST /trades/{positionId}/close` (optional `volume` for partial close), or `PATCH /trades/{positionId}` (modify SL/TP).
2. **Pre-checks (3)**: `API` validates account ownership/tenant scoping, verifies `tradeAllowed`, checks `symbols` specs (`volumeMin`, `volumeStep`, `volumeMax`, `tradeMode`), and enforces `brokers.limits`.
3. **Unified pipeline dispatch (4–6)**: `API` writes a `copyOrder` with `origin: MANUAL` (or execution order record) and an `outbox` command in one MongoDB transaction; `Outbox Relay` publishes to `copy.exec.commands.{platform}`.
4. **Manual close of copied position (9–11)**: When a user manually closes a position whose `origin` is `COPY`, `Exec Results` transitions it to **`DETACHED_MANUAL_CLOSE`** (`closeReason: MANUAL`), ensuring subsequent leader close events ignore it (`PROMPT.md` §5.12).
5. **Realtime & webhook updates (13–14)**: `Socket Gateway` pushes live position updates to `user:{userId}` and `Notifier` dispatches `trade.manual.opened` / `trade.manual.closed` webhooks.

### Failure Handling
- **Manual partial close of a copied position**: Reduces `positions.volume` while keeping remaining volume open (or detaches if configured; see `OPEN_QUESTIONS.md` #13).
- **Bridge rejection**: `NOT_ENOUGH_MONEY`, `MARKET_CLOSED`, etc., mark the order rejected and emit an in-app notification to the user without affecting subscription auto-pause counters.

### Related Files / Modules
- `src/modules/positions/`, `src/modules/execution/`, `src/modules/brokerApi/`
- `apps/api/index.js`, `apps/exec-results/index.js`
- Collections: `positions`, `copyOrders`, `tradingAccounts`, `symbols`, `outbox`, `notifications`
- `docs/flows/OPEN_QUESTIONS.md` (#13)
