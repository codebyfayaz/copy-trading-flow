# 05 — Data Model (MongoDB Collections ERD)

### Purpose
Document all 32 MongoDB collections defined in `PROMPT.md` §6, showing key fields, money representation (`Decimal128` or smallest-unit integer—never floats), relationships, and unique/TTL/time-series indexes.

### Actors
`MongoDB` 7 replica set accessed by `API`, `Copy Engine`, `Exec Results`, `Market Guard`, `Notifier`, `Scheduler`, and `Outbox Relay`.

Because 32 collections exceed the readability limit (~25 nodes) in a single ERD, the model is split into **two complementary diagrams**:
1. **Diagram A — Broker, Auth, Security & Webhook Entities** (13 collections)
2. **Diagram B — Trading, Copy Engine, Risk, Stats & Platform Ops Entities** (19 collections)

### Diagram A: Broker, Auth, Security & Webhooks

```mermaid
erDiagram
    brokers ||--o{ brokerStatusHistory : "tracks transitions"
    brokers ||--o{ brokerReviewComments : "has thread"
    brokers ||--o{ brokerDocuments : "uploads KYB"
    brokers ||--o{ brokerStaff : "employs"
    brokers ||--o{ apiKeys : "owns"
    brokers ||--o{ oauthClients : "registers"
    brokers ||--o{ oauthCodes : "issues"
    brokers ||--o{ ssoLaunchCodes : "issues"
    brokers ||--o{ webhookEndpoints : "configures"
    webhookEndpoints ||--o{ webhookDeliveries : "delivers"
    brokers ||--o{ symbols : "maps"

    brokers {
        objectId _id PK
        string slug UK "unique"
        string status "DRAFT..APPROVED|REJECTED|SUSPENDED"
        string platform "MT5|ARK"
        object company
        object encryptedManagerCreds "AES-256-GCM"
        object settings "allowExternalLeaders, exposeLeadersExternally"
        object limits "maxLeverage, maxLot"
    }
    brokerStatusHistory {
        objectId _id PK
        objectId brokerId FK
        string fromStatus
        string toStatus
        objectId actorId
        datetime createdAt
    }
    brokerReviewComments {
        objectId _id PK
        objectId brokerId FK
        string authorRole
        string comment
        array affectedItems
        datetime createdAt
    }
    brokerDocuments {
        objectId _id PK
        objectId brokerId FK
        string type "incorporation|license|address|id|aml"
        string storageKey
        string status "PENDING|ACCEPTED|REJECTED"
        string reviewerNote
    }
    brokerStaff {
        objectId _id PK
        objectId brokerId FK
        string email UK
        string role "BROKER_OWNER|BROKER_STAFF"
        string totpSecret
    }
    apiKeys {
        objectId _id PK
        objectId brokerId FK
        string env "live|test"
        string publicId UK "pk_live_xxx unique"
        string secretHash
        array ipAllowlist
        array scopes
        datetime lastUsedAt
        datetime revokedAt
    }
    oauthClients {
        objectId _id PK
        objectId brokerId FK
        string clientId UK
        array redirectUris
        array scopes
    }
    oauthCodes {
        objectId _id PK
        string code UK
        objectId brokerId FK
        string codeChallenge
        datetime expiresAt "TTL index"
    }
    ssoLaunchCodes {
        objectId _id PK
        string code UK
        objectId brokerId FK
        string userRef
        datetime expiresAt "TTL 60s"
    }
    webhookEndpoints {
        objectId _id PK
        objectId brokerId FK
        string url
        string secret
        array events
        boolean active
    }
    webhookDeliveries {
        objectId _id PK
        objectId endpointId FK
        objectId brokerId FK
        string eventType
        string status
        int attempts
        datetime nextRetryAt
    }
    symbols {
        objectId _id PK
        objectId brokerId FK "UK(brokerId, brokerSymbol)"
        string brokerSymbol
        string canonicalSymbol
        json specs "digits, contractSize, volumeMin/Step/Max"
    }
```

### Diagram B: Users, Leaders, Copy Engine, Risk & Operations

```mermaid
erDiagram
    users ||--o{ tradingAccounts : "links"
    tradingAccounts ||--o{ accountSnapshots : "time-series"
    users ||--o| leaders : "becomes"
    tradingAccounts ||--o| leaders : "trades as"
    leaders ||--o{ inviteLinks : "generates"
    leaders ||--o{ subscriptions : "followed by"
    users ||--o{ subscriptions : "follows"
    tradingAccounts ||--o{ subscriptions : "receives copies"
    subscriptions ||--o{ subscriptionSettingsHistory : "versions"
    leaders ||--o{ leaderPositions : "opens"
    subscriptions ||--o{ copyOrders : "triggers"
    leaderPositions ||--o{ copyOrders : "fans out"
    copyOrders ||--o| positions : "executes"
    leaderPositions ||--o{ positionLinks : "links"
    positions ||--o{ positionLinks : "linked to"
    leaders ||--o{ leaderStats : "computes"
    subscriptions ||--o{ feeLedger : "Phase 2"

    users {
        objectId _id PK
        objectId brokerId FK "UK(brokerId, userRef)"
        string userRef
        array roleFlags "USER, LEADER"
        object profile
    }
    tradingAccounts {
        objectId _id PK
        objectId brokerId FK "UK(brokerId, platform, login)"
        objectId userId FK
        string platform "MT5|ARK"
        string login
        string currency
        int leverage
        string group
        datetime verifiedAt
        json lastSnapshot
    }
    accountSnapshots {
        datetime timestamp "time-series metaField: accountId"
        objectId accountId FK
        decimal128 balance
        decimal128 equity
        decimal128 margin
        decimal128 freeMargin
    }
    leaders {
        objectId _id PK
        objectId userId FK
        objectId accountId FK
        string visibility "PUBLIC|PRIVATE|HIDDEN"
        json fees
        string status "PENDING|ACTIVE|PAUSED|SUSPENDED|CLOSED"
        json statsCache
    }
    inviteLinks {
        objectId _id PK
        string code UK "unique"
        objectId leaderId FK
        datetime expiresAt
        int maxUses
        int uses
    }
    subscriptions {
        objectId _id PK
        objectId followerUserId FK
        objectId followerAccountId FK "UK active(followerAccountId, leaderId)"
        objectId leaderId FK
        string status "ACTIVE|PAUSED|STOPPED"
        json settings
        int settingsVersion
        decimal128 hwm
        datetime startedAt
    }
    subscriptionSettingsHistory {
        objectId _id PK
        objectId subscriptionId FK
        int version
        json settings
        datetime createdAt
    }
    leaderPositions {
        objectId _id PK
        objectId leaderId FK
        string ticket
        string symbol
        string side "BUY|SELL"
        decimal128 volume
        decimal128 openPrice
        decimal128 closePrice
        decimal128 sl
        decimal128 tp
        string status "OPEN|CLOSED"
    }
    copyOrders {
        objectId _id PK
        string commandId UK "unique UUID"
        objectId subscriptionId FK
        objectId leaderPositionId FK
        string type "OPEN|CLOSE|MODIFY"
        string status "PENDING|SENT|FILLED|PARTIAL|REJECTED|FAILED|EXPIRED|UNKNOWN|SKIPPED"
        string reasonCode
        decimal128 calculatedLot
        json calcTrace
        int settingsVersion
        datetime sentAt
        datetime resultAt
    }
    positions {
        objectId _id PK
        objectId brokerId FK
        objectId accountId FK
        string origin "COPY|MANUAL"
        string status "OPEN|CLOSED|DETACHED|DETACHED_MANUAL_CLOSE"
        string ticket
        decimal128 pnl
        string closeReason "SL|TP|SO|MANUAL|COPY_CLOSE"
    }
    positionLinks {
        objectId _id PK
        objectId leaderPositionId FK
        objectId followerPositionId FK
    }
    leaderStats {
        objectId _id PK
        objectId leaderId FK
        string period "7d|30d|90d|all"
        decimal128 twrReturn
        decimal128 maxDrawdown
        int riskScore
    }
    feeLedger {
        objectId _id PK
        objectId subscriptionId FK
        decimal128 amount
        string status "Phase 2"
    }
```

### Standalone Operational Collections (No Direct FK Graph Needed)

| Collection | Key Fields & Purpose | Index / Storage Notes |
|---|---|---|
| `processedEvents` | `dedupeKey` (`platform:brokerId:accountLogin:ticket:eventType`) | Unique `dedupeKey`; **TTL index: 7 days** |
| `outbox` | `topic`, `key`, `payload`, `status` (`PENDING\|SENT\|FAILED`), `attempts` | Compound index `(status, createdAt)` for relay polling |
| `notifications` | `userId`, `brokerId`, `type`, `title`, `body`, `data`, `readAt` | Index `(userId, readAt, createdAt)` |
| `leaderboardSnapshots` | `period`, `computedAt`, ranked `entries[]` (with risk score & return) | Index `(period, computedAt)` |
| `killSwitches` | `scope` (`GLOBAL\|BROKER\|LEADER\|SYMBOL`), `targetId`, `active`, `reason` | Unique `(scope, targetId)` |
| `platformSettings` | Singleton/versioned config: risk rules, auto-suspend thresholds, fee caps, templates | Versioned document |
| `auditLogs` | `actorId`, `role`, `action`, `targetType`, `targetId`, `before`, `after`, `ip`, `userAgent` | **Append-only**; indexed by `(brokerId, createdAt)` and `(action, createdAt)` |

### Steps
1. **Tenant isolation**: Every tenant-scoped collection carries `brokerId`, enforced by tenant middleware on every query.
2. **Money precision**: Monetary amounts (`balance`, `equity`, `margin`, `freeMargin`, `pnl`, `hwm`, `amount`, prices/lots) use `Decimal128` or smallest-unit integers—never IEEE-754 floats.
3. **Unique & TTL guarantees**: `brokers.slug`, `apiKeys.publicId`, `inviteLinks.code`, `copyOrders.commandId`, `processedEvents.dedupeKey`, `(brokerId, userRef)`, `(brokerId, platform, login)`, `(brokerId, brokerSymbol)`, and partial unique index on active `(followerAccountId, leaderId)` enforce invariants at DB level. `ssoLaunchCodes` (60 s), `oauthCodes`, and `processedEvents` (7 d) auto-expire via MongoDB TTL indexes.

### Failure Handling
- **Duplicate key error (`E11000`)**: Treated as idempotent no-op for `processedEvents` and `copyOrders.commandId`; returns `409 Conflict` for duplicate user/account/active-subscription registration.
- **Transaction abort**: Multi-document writes (`copyOrders` + `outbox`, `positions` + `positionLinks` + `outbox`) roll back atomically inside a MongoDB replica set session.

### Related Files / Modules
- `copy-trading-platform-backend-prompt.md` (§6)
- `src/modules/*/*.model.js`, `src/infra/mongo.js`
