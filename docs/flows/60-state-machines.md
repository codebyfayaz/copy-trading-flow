# 60 — Entity State Machines

### Purpose
Provide formal `stateDiagram-v2` specifications for the six core lifecycle entities in `PROMPT.md`, labelling every transition with the triggering event or actor.

### Actors
`Broker CRM` / Broker Staff, `Admin`, `Broker User`, `API`, `Copy Engine`, `Exec Results`, `Market Guard`, `Scheduler`, `Notifier`.

### 1. Broker Application Lifecycle (`brokers.status`)

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Broker Staff registers + verifies email
    DRAFT --> SUBMITTED : Broker Staff submits complete KYB
    SUBMITTED --> UNDER_REVIEW : Admin claims review
    UNDER_REVIEW --> CHANGES_REQUESTED : Admin requests changes + comment
    CHANGES_REQUESTED --> RESUBMITTED : Broker Staff edits & resubmits
    RESUBMITTED --> UNDER_REVIEW : Admin resumes review
    UNDER_REVIEW --> APPROVED : Admin approves (keys + bridge.broker.register)
    UNDER_REVIEW --> REJECTED : Admin rejects (reason required)
    APPROVED --> SUSPENDED : Admin suspends broker
    SUSPENDED --> APPROVED : Admin reinstates broker
    REJECTED --> [*]
```

### 2. Subscription Lifecycle (`subscriptions.status`)

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : User/Broker CRM joins leader (POST /subscriptions)
    ACTIVE --> PAUSED : User or Broker CRM calls /pause
    ACTIVE --> PAUSED : Exec Results auto-pause (e.g. 3x NOT_ENOUGH_MONEY)
    ACTIVE --> PAUSED : Market Guard daily loss limit reached (until next broker day)
    ACTIVE --> PAUSED : Market Guard equity stop / max drawdown (if configured to pause)
    PAUSED --> ACTIVE : User or Broker CRM calls /resume (or next day reset)
    ACTIVE --> STOPPED : User/Broker CRM/Admin calls /stop (optional closePositions)
    PAUSED --> STOPPED : User/Broker CRM/Admin calls /stop
    ACTIVE --> STOPPED : Market Guard subscription TP target (+X%) or equity stop (stop mode)
    STOPPED --> [*]
```

### 3. Copy Order Lifecycle (`copyOrders.status`)

```mermaid
stateDiagram-v2
    [*] --> SKIPPED : Copy Engine filter/lot/risk/mapping rejected
    [*] --> PENDING : Copy Engine writes copyOrder + outbox in Mongo tx
    PENDING --> SENT : Outbox Relay publishes to copy.exec.commands.{platform}
    SENT --> FILLED : Bridge returns FILLED on copy.exec.results
    SENT --> PARTIAL : Bridge returns PARTIAL on copy.exec.results
    SENT --> REJECTED : Bridge returns REJECTED (non-retryable or retries exhausted)
    SENT --> FAILED : Bridge returns FAILED
    SENT --> EXPIRED : Bridge reports command past expiresAt (5s)
    SENT --> UNKNOWN : Scheduler timeout (no result within N sec; never blind resend)
    UNKNOWN --> FILLED : Reconciliation finds position opened (CT comment match)
    UNKNOWN --> FAILED : Reconciliation confirms command did not execute
    SKIPPED --> [*]
    FILLED --> [*]
    PARTIAL --> [*]
    REJECTED --> [*]
    FAILED --> [*]
    EXPIRED --> [*]
```

### 4. Follower Position Lifecycle (`positions.status`)

```mermaid
stateDiagram-v2
    [*] --> OPEN : Exec Results processes FILLED/PARTIAL OPEN (COPY or MANUAL)
    OPEN --> CLOSED : Leader close mirrored (closeReason=COPY_CLOSE)
    OPEN --> CLOSED : Bridge SL / TP / SO (follower.position.closed)
    OPEN --> CLOSED : Market Guard virtual stop / equity stop (origin=GUARD)
    OPEN --> CLOSED : User manual close of MANUAL position (closeReason=MANUAL)
    OPEN --> DETACHED : Leader closes with ONLY_IN_PROFIT / ONLY_IN_LOSS unmet or MANUAL strategy
    OPEN --> DETACHED_MANUAL_CLOSE : User manually closes a COPY position (ignores future leader close)
    DETACHED --> CLOSED : Own SL/TP/SO, Market Guard, or manual close
    CLOSED --> [*]
    DETACHED_MANUAL_CLOSE --> [*]
```

### 5. Leader Lifecycle (`leaders.status`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : User applies (requireLeaderApproval=true)
    [*] --> ACTIVE : User applies (requireLeaderApproval=false)
    PENDING --> ACTIVE : Broker Staff approves
    PENDING --> [*] : Broker Staff rejects
    ACTIVE --> PAUSED : Leader pauses community (no new copies)
    PAUSED --> ACTIVE : Leader resumes community
    ACTIVE --> SUSPENDED : Admin suspends OR Scheduler auto-suspend (DD/inactivity/martingale)
    PAUSED --> SUSPENDED : Admin or Scheduler suspends
    SUSPENDED --> ACTIVE : Admin reinstates
    ACTIVE --> CLOSED : Leader closes community (notifies followers)
    PAUSED --> CLOSED : Leader closes community
    CLOSED --> [*]
```

### 6. Webhook Delivery Lifecycle (`webhookDeliveries`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Notifier picks up outbox webhook event
    PENDING --> DELIVERED : Broker CRM returns HTTP 2xx
    PENDING --> RETRYING : Non-2xx or timeout (exponential backoff < 24h)
    RETRYING --> DELIVERED : Retry succeeds (HTTP 2xx)
    RETRYING --> RETRYING : Retry fails & elapsed < 24h
    RETRYING --> DEAD_LETTERED : Elapsed >= 24h (alert email "webhook failing")
    DELIVERED --> [*]
    DEAD_LETTERED --> [*]
```

### Steps
1. **Broker application**: Tracks KYB from `DRAFT` through `UNDER_REVIEW` and iterative `CHANGES_REQUESTED ↔ RESUBMITTED` loops to `APPROVED` / `REJECTED` / `SUSPENDED` (persisted in `brokerStatusHistory`).
2. **Subscription**: Moves between `ACTIVE`, `PAUSED` (manual or automated risk/failure pauses), and terminal `STOPPED`.
3. **Copy order**: Separates pre-dispatch `SKIPPED` from `PENDING → SENT → terminal`, with `UNKNOWN` resolved strictly by reconciliation.
4. **Position**: Distinguishes normal `CLOSED` from `DETACHED` (still open on broker, decoupled from leader) and `DETACHED_MANUAL_CLOSE` (already closed manually by user).
5. **Leader**: Models optional `PENDING` approval, community `PAUSED`/`CLOSED`, and risk/admin `SUSPENDED`.
6. **Webhook delivery**: Captures initial dispatch, 24 h exponential backoff retries, and dead-lettering (see `OPEN_QUESTIONS.md` #15 on exact `webhookDeliveries` status enum strings).

### Failure Handling
- Invalid state transitions (e.g. approving a `DRAFT` broker or resuming a `STOPPED` subscription) are rejected by domain guards with `409 INVALID_STATE_TRANSITION`.

### Related Files / Modules
- `src/modules/{brokers,subscriptions,execution,positions,leaders,webhooks}/`
- Collections: `brokers`, `brokerStatusHistory`, `subscriptions`, `copyOrders`, `positions`, `leaders`, `webhookDeliveries`
- `docs/flows/OPEN_QUESTIONS.md` (#15)
