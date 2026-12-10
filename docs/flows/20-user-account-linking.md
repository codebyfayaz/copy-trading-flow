# 20 — User Upsert, Account Linking & Unlinking

### Purpose
Show how a broker upserts a follower/leader profile (`POST /users/upsert`), links a trading account (`POST /users/{userRef}/accounts` or Web App `/api/app/accounts`), verifies it live against MT5/Ark via `bridge.account.info`, and unlinks it (`DELETE /users/{userRef}/accounts/{login}`).

### Actors
- `Broker CRM` (via `/api/broker/v1/users/*`) or `Broker User` (via `Web App` + `/api/app/*`)
- `API`
- `MongoDB` (`users`, `tradingAccounts`, `subscriptions`, `auditLogs`, `outbox`)
- `Outbox Relay` & `Kafka` (`bridge.control.requests`, `bridge.control.responses`)
- `MT5 Bridge` / `Ark Bridge`

```mermaid
sequenceDiagram
    autonumber
    participant BrokerCRM as Broker CRM
    participant WebApp as Web App
    participant API as API
    participant MongoDB as MongoDB
    participant OutboxRelay as Outbox Relay
    participant Kafka as Kafka
    participant MT5Bridge as MT5 Bridge

    BrokerCRM->>API: POST /api/broker/v1/users/upsert { userRef, email, name, country, language }
    API->>API: Validate with Zod + enforce brokerId from API key
    API->>MongoDB: Upsert users by unique (brokerId, userRef)
    API-->>BrokerCRM: 200 { userId, userRef }

    alt Link from Broker API
        BrokerCRM->>API: POST /api/broker/v1/users/{userRef}/accounts { login, platform, currency, leverage }
    else Link from Web App
        WebApp->>API: POST /api/app/accounts { login, platform, currency, leverage }
    end

    API->>MongoDB: Check duplicate (brokerId, platform, login) & verify broker platform match
    alt Account already linked or platform mismatch
        API-->>BrokerCRM: 409 ACCOUNT_ALREADY_LINKED or 400 PLATFORM_MISMATCH
    else Ready to verify
        API->>MongoDB: Insert outbox (bridge.control.requests: bridge.account.info)
        OutboxRelay->>Kafka: Publish bridge.control.requests (key: brokerId)
        Kafka->>MT5Bridge: Query account (login, group, currency, leverage, balance, tradeAllowed)
        MT5Bridge->>Kafka: Publish bridge.control.responses
        Kafka->>API: Receive bridge.account.info result

        alt Account not found, wrong group mask, or bridge timeout
            API-->>BrokerCRM: 422 ACCOUNT_VERIFICATION_FAILED (or 504 BRIDGE_TIMEOUT)
        else Account verified
            API->>MongoDB: Upsert tradingAccounts (verifiedAt=now, group, leverage, currency, lastSnapshot)
            API-->>BrokerCRM: 201 Account linked & verified
        end
    end

    Note over BrokerCRM,API: Read & Unlink Flow
    BrokerCRM->>API: GET /api/broker/v1/users/{userRef}
    API->>MongoDB: Fetch user, linked tradingAccounts, active subscriptions summary
    API-->>BrokerCRM: 200 User summary

    BrokerCRM->>API: DELETE /api/broker/v1/users/{userRef}/accounts/{login}
    API->>MongoDB: Check active/paused subscriptions & open copied positions
    alt Copying still active or open copied positions exist
        API-->>BrokerCRM: 409 STOP_COPYING_FIRST
    else Safe to unlink
        API->>MongoDB: Unlink/archive tradingAccounts + write auditLogs
        API-->>BrokerCRM: 200 Account unlinked
    end
```

### Steps
1. **User upsert**: `POST /api/broker/v1/users/upsert` creates or updates the tenant-scoped profile in `users` using unique index `(brokerId, userRef)`.
2. **Account link initiation**: Both `Broker CRM` (`POST /users/{userRef}/accounts`) and `Broker User` (`/api/app/accounts`) trigger a pre-check against `(brokerId, platform, login)` uniqueness.
3. **Bridge verification**: `API` sends `bridge.account.info` over `bridge.control.requests` (keyed by `brokerId`) to `MT5 Bridge` (or `Ark Bridge`). The bridge checks that the login exists, matches the broker's allowed group masks, and returns currency, leverage, trade-allowed state, and initial snapshot.
4. **Persistence**: On valid verification, `tradingAccounts` is saved with `verifiedAt` and `lastSnapshot`.
5. **Query & unlink**: `GET /users/{userRef}` returns profile, accounts, and subscription summaries; `DELETE /users/{userRef}/accounts/{login}` refuses unlinking unless copying is `STOPPED` first.

### Failure Handling
- **Bridge unreachable / circuit breaker open**: Returns `503` / `504` (`BRIDGE_UNAVAILABLE` / `BRIDGE_TIMEOUT`) without creating an unverified active trading account.
- **Invalid account or disallowed MT5/Ark group**: Rejected with `422 ACCOUNT_VERIFICATION_FAILED`.
- **Unlink while copying**: Blocked with `409 STOP_COPYING_FIRST` to prevent orphaned follower positions.

### Related Files / Modules
- `src/modules/users/`, `src/modules/tradingAccounts/`, `src/modules/brokerApi/`
- Collections: `users`, `tradingAccounts`, `subscriptions`, `outbox`, `auditLogs`
