# 02 — Containers & Processes

### Purpose
Detail every Node.js process in `apps/` (modular monolith with separate entry points) alongside MongoDB, Redis, Kafka, Socket.IO, BullMQ, and the exact protocols/topics connecting them.

### Actors
- **Processes**: `api`, `copy-engine`, `exec-results`, `market-guard`, `scheduler`, `notifier`, `mock-bridge` (dev only).
- **Data & Messaging Stores**: `MongoDB` (replica set), `Redis` (cache, Redlock, Socket.IO pub/sub, BullMQ queues, rate limits), `Kafka` (KRaft).

```mermaid
flowchart TB
    classDef proc fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef store fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef ext fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px

    Clients["Web App / Broker CRM / Admin"]:::ext
    Bridges["MT5 Bridge / Ark Bridge<br/>(or apps/mock-bridge in dev)"]:::ext

    subgraph AppProcesses["Modular Monolith Processes (apps/*)"]
        API["apps/api<br/>REST + OAuth2 + Socket.IO Gateway"]:::proc
        Engine["apps/copy-engine<br/>Normalizer + Copy Engine + Outbox Relay"]:::proc
        Exec["apps/exec-results<br/>Execution Result Processor"]:::proc
        Guard["apps/market-guard<br/>Equity Stop / Daily Loss / Virtual SL-TP"]:::proc
        Sched["apps/scheduler<br/>BullMQ Workers (Stats, Recon, Cleanup)"]:::proc
        Notif["apps/notifier<br/>Email + In-App + Webhook Dispatcher"]:::proc
    end

    Mongo[("MongoDB 7 Replica Set<br/>Transactions + Time-Series + TTL")]:::store
    Redis[("Redis 7<br/>Cache + Redlock + RateLimit<br/>+ Socket.IO Adapter + BullMQ")]:::store
    Kafka[["Kafka (KRaft)<br/>Events, Commands, Control, Heartbeat"]]:::store

    Clients <-->|"HTTPS REST / WSS Socket.IO"| API
    Bridges <-->|"Kafka Topics"| Kafka

    API <-->|"Mongoose (read/write + tx)"| Mongo
    API <-->|"RateLimit, Cache, Idempotency,<br/>Socket.IO Pub/Sub"| Redis
    API -->|"Outbox records (manual trades,<br/>control requests, emails)"| Mongo

    Kafka -->|"mt5/ark.trade.events -> trade.events.normalized"| Engine
    Engine <-->|"Tx: copyOrders + outbox + processedEvents"| Mongo
    Engine <-->|"Sub cache + dedupe SETNX + Redlock"| Redis
    Engine -->|"copy.exec.commands.{mt5,ark}"| Kafka

    Kafka -->|"copy.exec.results"| Exec
    Exec <-->|"Update copyOrders, positions, outbox"| Mongo
    Exec -->|"Publish socket events via Redis pub/sub"| Redis

    Kafka -->|"bridge.prices.ticks, bridge.account.updates"| Guard
    Guard <-->|"Redlock close locks + account state"| Redis
    Guard <-->|"Outbox CLOSE commands + positions"| Mongo

    Sched <-->|"BullMQ queues"| Redis
    Sched <-->|"Stats, leaderboard, recon snapshots"| Mongo
    Sched -->|"bridge.positions.snapshot via outbox"| Kafka

    Mongo -->|"Poll/stream outbox (status=PENDING)"| Notif
    Notif -->|"SMTP/Mailpit & Signed Webhook POST"| Clients
    Notif -->|"notification.new via Redis pub/sub"| Redis
```

### Steps
1. **`apps/api`**: Serves `/api/auth/*`, `/api/sso/callback`, `/api/broker-portal/*`, `/api/admin/*`, `/api/app/*`, `/api/broker/v1/*`, `/docs`, `/health`, `/ready`, `/metrics`, and Socket.IO. Uses Redis for rate limiting, idempotency cache, subscription cache, and multi-instance Socket.IO Redis adapter. Writes outbox records in MongoDB transactions for manual trades, emails, webhooks, and bridge control requests.
2. **`apps/copy-engine`**: Houses raw bridge adapters/normalizer (`mt5.trade.events` / `ark.trade.events` → `trade.events.normalized`), fan-out copy logic (Redis dedupe + `processedEvents`, active subscription cache, lot/SL/TP/risk pipeline), and outbox relay publishing `copy.exec.commands.{mt5,ark}` (see `OPEN_QUESTIONS.md` #1 regarding whether Normalizer and Outbox Relay run embedded or as separate processes).
3. **`apps/exec-results`**: Consumes `copy.exec.results`, updates `copyOrders`, `positions`, `positionLinks`, writes notification/webhook outbox entries in MongoDB, and emits real-time updates through Redis pub/sub to Socket.IO.
4. **`apps/market-guard`**: Consumes `bridge.prices.ticks` and `bridge.account.updates`, writes `accountSnapshots`, evaluates equity stop, daily loss, subscription TP target, and virtual SL/TP using Redlock in Redis, and creates `CLOSE` outbox commands.
5. **`apps/scheduler`**: Runs BullMQ recurring jobs backed by Redis for leader stats, leaderboard snapshots, reconciliation (`bridge.positions.snapshot`), `UNKNOWN` order timeout sweeps, and cleanup.
6. **`apps/notifier`**: Consumes notification/email/webhook tasks from `outbox` (or change stream / BullMQ trigger), delivers MJML emails, persists `notifications`, pushes `notification.new` via Redis pub/sub, and delivers signed webhooks with exponential backoff.
7. **`apps/mock-bridge`** (dev only): Simulates both MT5 and Ark bridges over Kafka and exposes HTTP control endpoints `POST /mock/leader/:login/open`, `POST /mock/leader/:login/close`, `POST /mock/leader/:login/modify`, and `GET /mock/accounts`.

### Failure Handling
- **Process crash / restart**: Stateless workers drain Kafka consumers and commit offsets on graceful shutdown (`SIGTERM`); Redis locks expire via TTL; MongoDB `outbox` guarantees no lost messages.
- **Redis temporary unavailability**: Rate limiter / cache fails safe or falls back to MongoDB for subscription lookups; distributed locks fail closed (skip duplicate virtual stop rather than double-closing).
- **Kafka broker stall**: Writes remain persisted in MongoDB `outbox` (`PENDING`) and are relayed once Kafka recovers.

### Related Files / Modules
- `apps/{api,copy-engine,exec-results,market-guard,scheduler,notifier,mock-bridge}/index.js`
- `src/infra/{mongo,redis,kafka,socket,mailer,logger,crypto}.js`
- `src/events/adapters/{mt5,ark}.js`
