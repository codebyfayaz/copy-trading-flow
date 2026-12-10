# 35 — Execution Results, Failures, Timeouts & Auto-Pause

### Purpose
Show how `Exec Results` and `Scheduler` process every bridge execution outcome (`FILLED`, `PARTIAL`, `REJECTED`, `FAILED`, `EXPIRED`, and command timeouts → `UNKNOWN` with reconciliation query, **never a blind resend**), handle retries, send notifications/webhooks, and auto-pause subscriptions on repeated failures.

### Actors
- `MT5 Bridge` / `Ark Bridge` (`copy.exec.results`)
- `Kafka`
- `Exec Results` (`apps/exec-results`)
- `Scheduler` (`apps/scheduler` — sweeps timed-out `SENT` commands)
- `MongoDB` (`copyOrders`, `positions`, `positionLinks`, `subscriptions`, `notifications`, `outbox`)
- `Notifier` & `Socket Gateway`

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Start(["Consume copy.exec.results<br/>(or Scheduler Timeout Sweep)"]) --> Dedupe{"copyOrder already terminal<br/>(FILLED / REJECTED / etc.)?"}
    Dedupe -->|"Yes"| Ignore["Idempotent ignore"]:::warn
    Dedupe -->|"No"| Outcome{"Result Status"}

    Outcome -->|"FILLED"| Fill["Update copyOrder=FILLED<br/>Create/Update position & positionLinks<br/>Push socket + webhook copy.trade.opened/closed"]:::happy
    Outcome -->|"PARTIAL"| Partial["Update copyOrder=PARTIAL (filledVolume)<br/>Create/Update position for filledVolume<br/>Notify user of partial fill"]:::warn
    Outcome -->|"EXPIRED"| Exp["Update copyOrder=EXPIRED<br/>(ttl > 5s before bridge ran)<br/>Notify user + webhook copy.trade.failed"]:::danger
    Outcome -->|"No Result > N sec<br/>(Timeout)"| Unknown["Mark copyOrder=UNKNOWN<br/>NEVER blind resend!<br/>Send bridge.position.get / snapshot recon"]:::warn

    Outcome -->|"REJECTED / FAILED"| ErrCheck{"Retryable error?<br/>(TIMEOUT / PRICE_CHANGED)<br/>& retries < 2 & now < expiresAt?"}
    ErrCheck -->|"Yes"| Retry["Increment retryCount<br/>Enqueue new command (new commandId)<br/>within expiry window"]:::warn
    ErrCheck -->|"No (e.g. NOT_ENOUGH_MONEY,<br/>MARKET_CLOSED, INVALID_VOLUME)"| Fail["Update copyOrder=REJECTED/FAILED<br/>Save notification + email (if opted in)<br/>+ webhook copy.trade.failed + live feed"]:::danger

    Fail --> Consec{"Consecutive failures<br/>(e.g. 3x NOT_ENOUGH_MONEY)?"}
    Consec -->|"Yes"| AutoPause["Auto-pause subscription (status=PAUSED)<br/>Notify user & webhook subscription.paused"]:::danger
    Consec -->|"No"| Done(["Done"])
```

### Error Classification & Retry Policy

| Error Code (`PROMPT.md` §5.11) | Retryable? | Max Retries | Action & Side Effects |
|---|---|---|---|
| `TIMEOUT` | Yes | 2 (within `expiresAt`) | Retry only if bridge explicitly confirmed non-execution or within safe retry rules; otherwise treat as `UNKNOWN` → reconcile |
| `PRICE_CHANGED` | Yes | 2 (within `expiresAt`) | Re-issue with fresh quote / slippage tolerance while `now < expiresAt` |
| `NOT_ENOUGH_MONEY` | **No** | 0 | Never retry; save in-app notification, email (if opted in), `copy.trade.failed` webhook; 3 in a row → auto-pause subscription |
| `MARKET_CLOSED` | **No** | 0 | Mark `REJECTED`; notify user & broker webhook |
| `INVALID_VOLUME` | **No** | 0 | Mark `REJECTED`; alert & verify symbol `volumeMin`/`volumeStep` sync |
| `TRADE_DISABLED` | **No** | 0 | Mark `REJECTED`; notify user (account trade disabled) |
| `ACCOUNT_NOT_FOUND` | **No** | 0 | Mark `FAILED`; flag `tradingAccount` for re-verification |

### Steps
1. **Idempotent result consumption**: `Exec Results` consumes `copy.exec.results` and checks `copyOrder.status` so duplicate result messages are safely ignored.
2. **`FILLED` / `PARTIAL`**: Atomically updates `copyOrders`, creates or updates `positions` and `positionLinks` (for `OPEN`) or closes/updates `positions` (for `CLOSE`/`MODIFY`), emits `copy.order.updated` & `position.*` to `Socket Gateway`, and queues webhooks (`copy.trade.opened` / `closed`).
3. **Retryable failure (`TIMEOUT`, `PRICE_CHANGED`)**: Retries at most 2 times if `now < expiresAt`; once exhausted or expired, marks terminal failure.
4. **Non-retryable failure (`NOT_ENOUGH_MONEY`, etc.)**: Persists `copyOrders` failure, creates an in-app notification in `notifications`, sends email (if user opted in) + `copy.trade.failed` webhook via `outbox`, and pushes live feed updates.
5. **Auto-pause on repeated failures**: Tracks consecutive `NOT_ENOUGH_MONEY` (or fatal) errors per subscription; reaching threshold (e.g. 3 in a row) transitions `subscriptions.status` to `PAUSED`, invalidates Redis cache, and notifies user + broker (`subscription.paused`).
6. **Command timeout (`UNKNOWN`)**: If a `SENT` command receives no result within N seconds, `Scheduler` transitions it to `UNKNOWN` and triggers a reconciliation query (`bridge.position.get` / `bridge.positions.snapshot`)—**never** a blind resend, preventing duplicate opens.

### Failure Handling
- **Reconciliation discovers `UNKNOWN` actually filled on broker**: Reconciliation repairs `copyOrder` to `FILLED`, creates `positions` + `positionLinks`, and reconciles state.
- **Consumer crash mid-processing**: MongoDB transactions ensure `copyOrders` + `positions` + `outbox` commit together; Kafka offset commits only after DB commit.

### Related Files / Modules
- `apps/exec-results/index.js`, `apps/scheduler/index.js`, `apps/notifier/index.js`
- `src/modules/execution/`, `src/modules/notifications/`, `src/modules/webhooks/`
- Collections: `copyOrders`, `positions`, `positionLinks`, `subscriptions`, `notifications`, `outbox`
- `docs/flows/OPEN_QUESTIONS.md` (#12 on command timeout `N` seconds & `TIMEOUT` retry vs `UNKNOWN`)
