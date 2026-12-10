# 04 — Kafka Topology

### Purpose
Document every Kafka topic from `PROMPT.md` §8.1, showing producers, consumer groups, partitioning keys, ordering guarantees, retention policies, and per-consumer-group Dead Letter Queues (`*.dlq`).

### Actors
- **Producers**: `MT5 Bridge`, `Ark Bridge`, `Normalizer`, `Outbox Relay`, `Copy Engine`, `API` (via Outbox), `Market Guard` (via Outbox), `Scheduler` (via Outbox).
- **Consumers**: `Normalizer`, `Copy Engine`, `Exec Results`, `Market Guard`, `Socket Gateway`, `Scheduler`, `MT5 Bridge`, `Ark Bridge`, `API` (control responses / heartbeat monitor).

```mermaid
flowchart LR
    classDef prod fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px
    classDef topic fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef cons fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef dlq fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    MT5["MT5 Bridge"]:::prod
    Ark["Ark Bridge"]:::prod
    Norm["Normalizer"]:::cons
    Relay["Outbox Relay<br/>(copy-engine / api / guard / sched)"]:::prod
    CE["Copy Engine<br/>(cg: copy-engine)"]:::cons
    StatsC["Stats Consumer<br/>(cg: stats)"]:::cons
    ER["Exec Results<br/>(cg: exec-results)"]:::cons
    MG["Market Guard<br/>(cg: market-guard)"]:::cons
    SG["Socket Gateway<br/>(cg: socket-gateway)"]:::cons
    PlatCtrl["Platform Control & Heartbeat<br/>(cg: platform-control)"]:::cons

    T_MT5[["mt5.trade.events<br/>key: brokerId:login"]]:::topic
    T_ARK[["ark.trade.events<br/>key: brokerId:login"]]:::topic
    T_NORM[["trade.events.normalized<br/>key: leaderAccountId / brokerId:login"]]:::topic
    T_CMD_MT5[["copy.exec.commands.mt5<br/>key: brokerId:login"]]:::topic
    T_CMD_ARK[["copy.exec.commands.ark<br/>key: brokerId:login"]]:::topic
    T_RES[["copy.exec.results<br/>key: brokerId:login"]]:::topic
    T_ACC[["bridge.account.updates<br/>key: brokerId:login"]]:::topic
    T_TICK[["bridge.prices.ticks<br/>key: brokerId:symbol"]]:::topic
    T_CREQ[["bridge.control.requests<br/>key: brokerId"]]:::topic
    T_CRES[["bridge.control.responses<br/>key: brokerId"]]:::topic
    T_HB[["bridge.heartbeat<br/>key: brokerId"]]:::topic
    T_DLQ[["*.dlq<br/>(one per consumer group)"]]:::dlq

    MT5 --> T_MT5 --> Norm
    Ark --> T_ARK --> Norm
    Norm --> T_NORM
    T_NORM --> CE
    T_NORM --> StatsC

    Relay --> T_CMD_MT5 --> MT5
    Relay --> T_CMD_ARK --> Ark

    MT5 --> T_RES
    Ark --> T_RES
    T_RES --> ER

    MT5 --> T_ACC
    Ark --> T_ACC
    T_ACC --> MG
    T_ACC --> SG

    MT5 --> T_TICK
    Ark --> T_TICK
    T_TICK --> MG

    Relay --> T_CREQ
    T_CREQ --> MT5
    T_CREQ --> Ark

    MT5 --> T_CRES
    Ark --> T_CRES
    T_CRES --> PlatCtrl

    MT5 --> T_HB
    Ark --> T_HB
    T_HB --> PlatCtrl

    CE -.->|"Zod/poison failure"| T_DLQ
    ER -.->|"Zod/poison failure"| T_DLQ
    MG -.->|"Zod/poison failure"| T_DLQ
    Norm -.->|"Zod/poison failure"| T_DLQ
```

### Topic Specification Table

| Topic | Producer | Consumer Group(s) | Message Key | Partition Strategy & Ordering Guarantee | Retention (Recommended) | DLQ Topic |
|---|---|---|---|---|---|---|
| `mt5.trade.events` | `MT5 Bridge` | `normalizer-mt5` | `brokerId:login` | Per-account ordering on raw MT5 trade events | 7 days | `normalizer-mt5.dlq` |
| `ark.trade.events` | `Ark Bridge` | `normalizer-ark` | `brokerId:login` | Per-account ordering on raw Ark trade events | 7 days | `normalizer-ark.dlq` |
| `trade.events.normalized` | `Normalizer` | `copy-engine`, `stats` | `leaderAccountId` or `brokerId:login` | Strict ordering per leader account (open before modify/close) | 7 days | `copy-engine.dlq`, `stats.dlq` |
| `copy.exec.commands.mt5` | `Outbox Relay` (`copy-engine`, `api`, `market-guard`) | `mt5-bridge` | `brokerId:login` | Strict ordering per follower MT5 account | 24 hours (commands carry 5s `expiresAt`) | `mt5-bridge.dlq` |
| `copy.exec.commands.ark` | `Outbox Relay` (`copy-engine`, `api`, `market-guard`) | `ark-bridge` | `brokerId:login` | Strict ordering per follower Ark account | 24 hours (commands carry 5s `expiresAt`) | `ark-bridge.dlq` |
| `copy.exec.results` | `MT5 Bridge`, `Ark Bridge` | `exec-results` | `brokerId:login` | Per follower account ordering for command fills/errors | 7 days | `exec-results.dlq` |
| `bridge.account.updates` | `MT5 Bridge`, `Ark Bridge` | `market-guard`, `socket-gateway` | `brokerId:login` | Latest-state ordering per trading account | 24 hours (or compact) | `market-guard.dlq` |
| `bridge.prices.ticks` | `MT5 Bridge`, `Ark Bridge` | `market-guard` | `brokerId:symbol` | Per-broker-symbol tick ordering (optional, throttled) | 1–6 hours | `market-guard.dlq` |
| `bridge.control.requests` | `Outbox Relay` (`api`, `scheduler`) | `mt5-bridge`, `ark-bridge` | `brokerId` | Per-broker ordering for register, manager test, sync, snapshots | 24 hours | `bridge-control.dlq` |
| `bridge.control.responses` | `MT5 Bridge`, `Ark Bridge` | `platform-control` | `brokerId` | Per-broker ordering correlated by request/correlation ID | 24 hours | `platform-control.dlq` |
| `bridge.heartbeat` | `MT5 Bridge`, `Ark Bridge` | `platform-control` / `market-guard` | `brokerId` | Periodic 5 s liveness signal per broker bridge | 1 hour | — |
| `*.dlq` | Failed consumers | Admin DLQ viewer / replay tool | Original key | Preserves original payload, headers, error stack, and consumer group | 30 days | — |

### Steps
1. **Raw ingestion**: `MT5 Bridge` and `Ark Bridge` publish raw trade events to `mt5.trade.events` and `ark.trade.events` keyed by `brokerId:login`.
2. **Normalization**: `Normalizer` invokes `src/events/adapters/{mt5,ark}.js`, validates against Zod schemas (`src/events/schemas`), and emits canonical events to `trade.events.normalized` keyed by `leaderAccountId` (or `brokerId:login`).
3. **Copy & manual execution**: `Copy Engine`, `API` (manual trades), and `Market Guard` (virtual stops/equity stop) write commands into MongoDB `outbox`; `Outbox Relay` publishes to `copy.exec.commands.mt5` or `copy.exec.commands.ark` keyed by `followerBrokerId:accountLogin`.
4. **Execution feedback**: Bridges execute and reply on `copy.exec.results`, consumed by `Exec Results`.
5. **Telemetry & risk**: Bridges emit `bridge.account.updates` and `bridge.prices.ticks` (consumed by `Market Guard` and `Socket Gateway`) plus `bridge.heartbeat` every 5 s.
6. **Control plane**: Admin manager tests, broker onboarding (`bridge.broker.register`), account verification (`bridge.account.info`), symbol sync (`bridge.symbols.sync`), on-demand position lookup (`bridge.position.get`), and reconciliation (`bridge.positions.snapshot`) flow over `bridge.control.requests` / `bridge.control.responses`.

### Failure Handling
- **Zod schema validation failure**: Invalid messages are routed immediately to the consumer group's `*.dlq` topic without blocking partition progress.
- **Transient processing error**: Consumer retries with bounded backoff; after max attempts, commits offset and writes to `*.dlq` for admin inspection and replay.
- **Partition count & scaling**: Topics must be created via `scripts/kafka-topics.js` with sufficient partitions (see `OPEN_QUESTIONS.md` #3) so `copy-engine` scales horizontally while preserving per-leader ordering.

### Related Files / Modules
- `scripts/kafka-topics.js`, `docs/EVENTS.md`
- `src/infra/kafka.js`, `src/events/schemas/`, `src/events/adapters/{mt5,ark}.js`
- `docs/flows/OPEN_QUESTIONS.md` (#3, #4, #5)
