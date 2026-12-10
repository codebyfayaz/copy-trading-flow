# 00 — Legend, Notation & Conventions

This document defines the visual conventions, participant names, status colours, and naming rules used across all flow diagrams under `docs/flows/`. Every identifier matches `copy-trading-platform-backend-prompt.md` (`PROMPT.md`).

## 1. Consistent Sequence Diagram Participants

All sequence diagrams draw from the following fixed participant list:

| Alias | Rendered Name | Role |
|---|---|---|
| `BrokerCRM` | `Broker CRM` | External broker server / CRM calling `/api/broker/v1/*` and receiving webhooks |
| `BrokerUser` | `Broker User` | End-user (follower or leader) interacting via browser or broker redirect |
| `Admin` | `Admin` | Platform staff (`SUPER_ADMIN`, `ADMIN`, `COMPLIANCE`, `SUPPORT`) |
| `WebApp` | `Web App` | Hosted frontend (user dashboard, broker portal, admin panel) |
| `API` | `API` | `apps/api` (Express 4 REST API + OAuth2 + Socket.IO entrypoint) |
| `MongoDB` | `MongoDB` | MongoDB 7 replica set (transactions, time-series, TTL indexes) |
| `Redis` | `Redis` | Redis 7 (cache, Redlock distributed locks, rate limits, Socket.IO adapter, BullMQ) |
| `Kafka` | `Kafka` | Apache Kafka (KRaft mode) event backbone |
| `Normalizer` | `Normalizer` | Bridge adapter/normalizer translating raw MT5/Ark events to canonical schema |
| `CopyEngine` | `Copy Engine` | `apps/copy-engine` (lot calc, SL/TP resolution, risk checks, outbox fan-out) |
| `OutboxRelay` | `Outbox Relay` | Polls/streams `outbox` collection and publishes reliably to `Kafka` |
| `MT5Bridge` | `MT5 Bridge` | External .NET MT5 manager bridge (or `apps/mock-bridge` in dev) |
| `ArkBridge` | `Ark Bridge` | External Node.js Ark Trader bridge (or `apps/mock-bridge` in dev) |
| `ExecResults` | `Exec Results` | `apps/exec-results` (consumes `copy.exec.results`, updates positions, notifies) |
| `MarketGuard` | `Market Guard` | `apps/market-guard` (virtual SL/TP, equity stop, daily loss, subscription TP) |
| `Notifier` | `Notifier` | `apps/notifier` (email via Mailpit/SMTP, in-app notifications, signed broker webhooks) |
| `SocketGateway` | `Socket Gateway` | Socket.IO server with Redis adapter pushing live room events |
| `Scheduler` | `Scheduler` | `apps/scheduler` (BullMQ jobs: stats, leaderboard, reconciliation, cleanup) |

## 2. Status Colour Palette

Flowcharts and state diagrams apply consistent semantic colours via Mermaid `classDef`:

```mermaid
flowchart LR
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef pending fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
    classDef neutral fill:#e2e8f0,stroke:#475569,color:#0f172a,stroke-width:2px
    classDef infra fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef broker fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px

    H["FILLED / APPROVED / ACTIVE / OPEN"]:::happy
    P["PENDING / SUBMITTED / SENT / UNDER_REVIEW"]:::pending
    W["PAUSED / CHANGES_REQUESTED / PARTIAL / DETACHED / UNKNOWN"]:::warn
    D["REJECTED / FAILED / EXPIRED / SUSPENDED / STOPPED / SKIPPED"]:::danger
    N["DRAFT / CLOSED / DETACHED_MANUAL_CLOSE"]:::neutral
    I["Kafka / MongoDB / Redis / Infra"]:::infra
    B["External Broker / Bridge"]:::broker
```

### Purpose
Provide a single visual reference for node colours, sequence participant names, and protocol notation used across all diagrams.

### Actors
All platform processes, data stores, bridges, and external actors.

### Steps
1. Green (`happy`) marks terminal or healthy active states (`FILLED`, `APPROVED`, `ACTIVE`, `OPEN`).
2. Amber (`pending`) marks in-flight or waiting states (`PENDING`, `SUBMITTED`, `SENT`, `UNDER_REVIEW`, `RESUBMITTED`).
3. Orange (`warn`) marks recoverable interruptions or conditional states (`PAUSED`, `CHANGES_REQUESTED`, `PARTIAL`, `DETACHED`, `UNKNOWN`).
4. Red (`danger`) marks terminal rejections, failures, or halts (`REJECTED`, `FAILED`, `EXPIRED`, `SUSPENDED`, `STOPPED`, `SKIPPED`).
5. Slate (`neutral`) marks inactive or completed lifecycle end states (`DRAFT`, `CLOSED`, `DETACHED_MANUAL_CLOSE`).
6. Blue (`infra`) marks internal infrastructure; Violet (`broker`) marks external broker/bridge systems.

### Failure Handling
Not applicable (reference legend).

### Related Files / Modules
- `copy-trading-platform-backend-prompt.md` (§2, §3, §6, §8)
- `docs/flows/README.md`
