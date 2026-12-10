# 33 — Copy Close Flow & Close Strategies

### Purpose
Specify how `Copy Engine` processes a leader full close (`POSITION_CLOSED`), resolves linked follower positions via `positionLinks`, fetches floating P&L when needed, applies the four close strategies (`MIRROR`, `ONLY_IN_PROFIT`, `ONLY_IN_LOSS`, `MANUAL`), handles `DETACHED` and already-closed follower positions, and issues `CLOSE` commands.

### Actors
`MT5 Bridge`, `Ark Bridge`, `Kafka`, `Normalizer`, `Copy Engine`, `MongoDB`, `Redis`, `Outbox Relay`, `Exec Results`, `Notifier`, `Socket Gateway`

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

    MT5Bridge->>Kafka: Raw leader close event -> mt5.trade.events
    Normalizer->>Kafka: Emit POSITION_CLOSED to trade.events.normalized
    Kafka->>CopyEngine: Consume event (dedupe in Redis + processedEvents)
    CopyEngine->>MongoDB: Update leaderPositions (status=CLOSED, closePrice, profit)
    CopyEngine->>MongoDB: Query positionLinks -> follower positions & subscriptions

    loop For each linked follower position
        alt Follower position already CLOSED or DETACHED_MANUAL_CLOSE
            CopyEngine-->>CopyEngine: Ignore (already closed by SL/TP/SO or user manual close)
        else Follower position is OPEN
            CopyEngine->>CopyEngine: Evaluate subscription.settings.closeStrategy
            alt Strategy == MANUAL
                CopyEngine->>MongoDB: Update position status=DETACHED (skip CLOSE command)
            else Strategy == ONLY_IN_PROFIT or ONLY_IN_LOSS
                CopyEngine->>Redis: Read latest floating P&L from bridge.account.updates cache
                opt Floating P&L unavailable or stale
                    CopyEngine->>MongoDB: Enqueue bridge.position.get on bridge.control.requests
                    OutboxRelay->>Kafka: Request bridge.position.get
                    MT5Bridge-->>Kafka: Return live floating P&L on bridge.control.responses
                end
                alt Condition NOT met (e.g. ONLY_IN_PROFIT & P&L <= 0)
                    CopyEngine->>MongoDB: Update position status=DETACHED (keep open under own SL/TP)
                else Condition met
                    CopyEngine->>MongoDB: Tx: Insert copyOrder (CLOSE, PENDING) + outbox CLOSE command
                end
            else Strategy == MIRROR
                CopyEngine->>MongoDB: Tx: Insert copyOrder (CLOSE, PENDING) + outbox CLOSE command
            end
        end
    end

    OutboxRelay->>Kafka: Publish CLOSE commands to copy.exec.commands.{platform}
    MT5Bridge->>Kafka: Execute close -> publish FILLED to copy.exec.results
    Kafka->>ExecResults: Update copyOrder=FILLED, position status=CLOSED (closeReason=COPY_CLOSE), stats & outbox
    Notifier->>MongoDB: Send user notifications + webhook copy.trade.closed
```

### Close Strategy Decision Table

| Follower Position State | Strategy | Floating P&L Condition | Action Taken | Resulting Position Status |
|---|---|---|---|---|
| `OPEN` | `MIRROR` | Any P&L | Issue `CLOSE` command (`volume = pos.volume`) | `CLOSED` (`closeReason: COPY_CLOSE`) upon fill |
| `OPEN` | `ONLY_IN_PROFIT` | `floatingPnl > 0` | Issue `CLOSE` command | `CLOSED` (`closeReason: COPY_CLOSE`) upon fill |
| `OPEN` | `ONLY_IN_PROFIT` | `floatingPnl <= 0` | Do **not** close; detach from leader | `DETACHED` (managed by own SL/TP or manual) |
| `OPEN` | `ONLY_IN_LOSS` | `floatingPnl < 0` | Issue `CLOSE` command | `CLOSED` (`closeReason: COPY_CLOSE`) upon fill |
| `OPEN` | `ONLY_IN_LOSS` | `floatingPnl >= 0` | Do **not** close; detach from leader | `DETACHED` (managed by own SL/TP or manual) |
| `OPEN` | `MANUAL` | Any P&L | Do **not** close; detach from leader | `DETACHED` (never auto-closed with leader) |
| `CLOSED` (SL/TP/SO) | Any | N/A | No-op (already closed earlier by bridge) | Remains `CLOSED` (`SL`/`TP`/`SO`) |
| `DETACHED_MANUAL_CLOSE` | Any | N/A | Ignore leader close | Remains `DETACHED_MANUAL_CLOSE` |

### Steps
1. **Leader close ingestion (1–4)**: `MT5 Bridge` / `Ark Bridge` → `Normalizer` → `Copy Engine` consumes `POSITION_CLOSED`, deduplicates, and updates `leaderPositions` (`CLOSED`).
2. **Follower lookup (5)**: Loads all `positionLinks` for `leaderPositionId` joined with `positions` and `subscriptions`.
3. **Already-closed / manual check (6)**: Positions already `CLOSED` (by SL/TP/SO) or `DETACHED_MANUAL_CLOSE` are skipped immediately.
4. **Floating P&L resolution (8–11)**: For `ONLY_IN_PROFIT` / `ONLY_IN_LOSS`, reads floating P&L from latest cached `bridge.account.updates`; if absent or stale, issues `bridge.position.get` via `bridge.control.requests` / `responses`.
5. **Detach vs close (7, 12–15)**: `MANUAL` or unmet profit/loss conditions mark the follower position `DETACHED`; matching conditions or `MIRROR` enqueue `CLOSE` commands via `outbox` with `positionTicket` and `volume`.
6. **Completion (16–19)**: `Exec Results` marks the position `CLOSED` (`closeReason: COPY_CLOSE`), updates leader/user stats, emits Socket.IO `position.closed`, and triggers `Notifier` (`copy.trade.closed` webhook + user alert).

### Failure Handling
- **`bridge.position.get` timeout**: If floating P&L cannot be confirmed for `ONLY_IN_PROFIT` / `ONLY_IN_LOSS`, fail safe (leave position untouched or retry within bounded window, logging warning; see `OPEN_QUESTIONS.md` #10).
- **Follower close rejected (`POSITION_NOT_FOUND`)**: Reconciliation (`bridge.positions.snapshot`) checks whether the position already closed via SL/TP on the broker side and syncs status.
- **Bridge reports independent SL/TP/SO close earlier**: `follower.position.closed` (`SL|TP|SO|MANUAL`) updates `positions` to `CLOSED` ahead of time so the later leader close cleanly no-ops.

### Related Files / Modules
- `src/modules/copyEngine/` (`closeStrategy`), `apps/copy-engine/index.js`, `apps/exec-results/index.js`
- Collections: `leaderPositions`, `positionLinks`, `positions`, `copyOrders`, `outbox`
- `docs/flows/OPEN_QUESTIONS.md` (#10)
