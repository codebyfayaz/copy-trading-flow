# 43 — Transactional Outbox, 3-Layer Idempotency & DLQ Replay

### Purpose
Document the three reliability pillars from `PROMPT.md` §5.18, §8.5, and §15:
1. **Transactional Outbox** (`MongoDB` transaction → `Outbox Relay` → `Kafka` → mark `SENT`).
2. **Three-Layer Idempotency** (Event dedupe → `commandId` dedupe → Bridge-side dedupe).
3. **Dead Letter Queue (`*.dlq`) & Replay Tool**.

### Actors
`API`, `Copy Engine`, `Exec Results`, `Market Guard`, `MongoDB` (`outbox`, `processedEvents`, `copyOrders`), `Redis`, `Outbox Relay`, `Kafka`, `MT5 Bridge`, `Ark Bridge`, `Admin`

### Diagram A: Transactional Outbox & 3-Layer Idempotency

```mermaid
flowchart LR
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef infra fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px

    subgraph L1["Layer 1: Event Dedupe (Copy Engine)"]
        Ev["Normalized Event"] --> R1["Redis SETNX<br/>(platform:brokerId:login:ticket:eventType)"]
        R1 -->|"Miss"| M1["Mongo processedEvents<br/>unique index (TTL 7d)"]
    end

    subgraph OutboxTx["Transactional Outbox (MongoDB Replica Set)"]
        M1 --> Tx["Single Mongo Tx:<br/>Write copyOrders + outbox (PENDING)"]:::happy
        Tx --> Relay["Outbox Relay<br/>polls/streams PENDING"]:::infra
        Relay -->|"Publish"| KCmd[["copy.exec.commands.{platform}"]]:::infra
        Relay -->|"Mark"| Sent["Update outbox status=SENT"]
    end

    subgraph L23["Layers 2 & 3: Command Idempotency"]
        KCmd --> Bridge["Bridge checks:<br/>1) commandId already executed?<br/>2) now > expiresAt (5s)?"]:::warn
        Bridge -->|"Fresh & valid"| Exec["Execute once & emit result<br/>(commandId)"]:::happy
        Exec --> ER["Exec Results:<br/>ignore if copyOrder already terminal"]
    end
```

### Diagram B: Consumer DLQ Routing & Admin Replay Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Kafka as Kafka
    participant CopyEngine as Copy Engine
    participant MongoDB as MongoDB
    participant Admin as Admin
    participant WebApp as Web App
    participant API as API

    Kafka->>CopyEngine: Deliver message from topic (e.g. trade.events.normalized)
    CopyEngine->>CopyEngine: Validate with Zod schema (src/events/schemas)
    alt Schema invalid OR poison error after max retries
        CopyEngine->>Kafka: Publish to <consumer-group>.dlq (headers: originalTopic, error, stack, ts)
        CopyEngine->>Kafka: Commit source offset (unblock partition!)
    end

    Note over Admin,API: Admin Execution Monitor & DLQ Replay
    Admin->>WebApp: Open DLQ Viewer
    WebApp->>API: GET /api/admin/dlq?topic=...
    API-->>WebApp: List failed messages, consumer lag & error details

    Admin->>WebApp: Fix root cause (e.g. add symbol mapping) & click Replay
    WebApp->>API: POST /api/admin/dlq/replay { messageIds / offsetRange }
    API->>MongoDB: Write auditLogs (admin replay action)
    API->>Kafka: Re-publish payload to original topic (preserves dedupe safety)
    API-->>WebApp: 200 Replayed
```

### Steps
1. **Layer 1 (Event dedupe)**: `Copy Engine` uses Redis `SETNX` + TTL backed by MongoDB `processedEvents` (unique key, 7-day TTL) so a redelivered Kafka event never triggers duplicate `copyOrders`.
2. **Transactional Outbox**: `copyOrders` (or `positions` / `brokers` / `subscriptions`) and `outbox` documents are committed in a single MongoDB replica-set transaction, eliminating dual-write drift between MongoDB and Kafka.
3. **Outbox Relay**: Reads `outbox` (`status: PENDING`), publishes to Kafka with the required partition key, and marks `SENT` (incrementing `attempts` on transient Kafka errors).
4. **Layer 2 (`commandId`) & Layer 3 (Bridge dedupe)**: Every command carries a UUID `commandId` (unique index on `copyOrders.commandId`) and a 5 s `expiresAt`. The bridge maintains a `commandId` dedupe cache/table so even at-least-once Kafka delivery never opens two trades on MT5/Ark.
5. **DLQ & Replay**: Messages failing Zod validation or throwing poison errors route to `<consumer-group>.dlq` so the main partition stays unblocked; Admins inspect consumer lag and replay DLQ messages safely from `/api/admin/*` (with `auditLogs`).

### Failure Handling
- **Outbox relay crash after Kafka publish before marking `SENT`**: On restart, relay re-publishes the record with the exact same `commandId`; Layer 3 bridge dedupe and `Exec Results` idempotency absorb the duplicate cleanly.
- **Poison pill on replay**: If the underlying issue wasn't fixed, the message routes back to `*.dlq` with updated attempt metadata.

### Related Files / Modules
- `src/infra/kafka.js`, `src/events/schemas/`
- `apps/copy-engine/index.js`, `apps/exec-results/index.js`, `src/modules/admin/`
- Collections: `outbox`, `processedEvents`, `copyOrders`, `auditLogs`
