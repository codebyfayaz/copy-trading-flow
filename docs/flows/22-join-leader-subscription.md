# 22 — Join Leader & Subscription Creation (Validation, Loop Check & Open-Trade Sync)

### Purpose
Detail every validation gate when a follower subscribes to a leader—from visibility, invite codes, self-copy, and cycle detection (`A → B → A`) to cross-broker flags, minimum deposit, broker limits, settings validation, and optionally copying the leader's existing open trades on join.

### Actors
- `Broker CRM` (`POST /api/broker/v1/subscriptions`) or `Broker User` (`Web App` → `POST /api/app/subscriptions`)
- `API`
- `MongoDB` (`leaders`, `subscriptions`, `subscriptionSettingsHistory`, `inviteLinks`, `tradingAccounts`, `brokers`, `leaderPositions`, `outbox`)
- `Redis` (invalidate cached active subscriptions for `leaderId`)
- `Copy Engine` / `Outbox Relay` / `Notifier` / `Socket Gateway`

### Diagram A: Subscription Eligibility & Settings Validation Flowchart

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Start(["Join Leader Request<br/>(followerAccountId, leaderId, settings, inviteCode?)"]) --> LCheck{"Leader exists &<br/>status == ACTIVE?"}
    LCheck -->|"No"| E1["404 / 409 LEADER_NOT_ACTIVE"]:::danger
    LCheck -->|"Yes"| VisCheck{"Visibility == PUBLIC<br/>OR valid inviteCode?"}
    VisCheck -->|"PRIVATE/HIDDEN & invalid invite"| E2["403 INVITE_REQUIRED_OR_INVALID"]:::danger

    VisCheck -->|"OK"| SelfCheck{"followerUserId == leader.userId<br/>OR followerAccountId == leader.accountId?"}
    SelfCheck -->|"Yes"| E3["400 SELF_COPY_FORBIDDEN"]:::danger

    SelfCheck -->|"No"| LoopCheck["Run BFS/DFS on active subscriptions graph:<br/>Can leader reach followerUserId?"]
    LoopCheck -->|"Cycle detected (A->B->A)"| E4["409 COPY_LOOP_DETECTED"]:::danger

    LoopCheck -->|"Acyclic"| CrossCheck{"followerBrokerId != leaderBrokerId?"}
    CrossCheck -->|"Same broker"| DupCheck
    CrossCheck -->|"Cross-broker"| CrossFlags{"followerBroker.allowExternalLeaders AND<br/>leaderBroker.exposeLeadersExternally?"}
    CrossFlags -->|"False"| E5["403 CROSS_BROKER_NOT_ALLOWED"]:::danger

    CrossFlags -->|"True"| DupCheck{"Active subscription already exists<br/>for (followerAccountId, leaderId)?"}
    DupCheck -->|"Yes"| E6["409 SUBSCRIPTION_ALREADY_ACTIVE"]:::danger

    DupCheck -->|"No"| MinDep{"Follower equity >=<br/>leader.minDeposit?"}
    MinDep -->|"Below minimum"| E7["422 MIN_DEPOSIT_NOT_MET"]:::danger

    MinDep -->|"OK"| SettingsCheck{"Zod + Broker limits + Symbol specs OK?<br/>(maxLot, maxLeverage, allowed REVERSE flag)"}
    SettingsCheck -->|"Invalid"| E8["422 INVALID_COPY_SETTINGS"]:::danger
    SettingsCheck -->|"Valid"| CreateSub["Create subscription + settingsVersion=1<br/>+ subscriptionSettingsHistory"]:::happy
```

### Diagram B: End-to-End Join Sequence (Broker API & Web App + Copy Existing Open Trades)

```mermaid
sequenceDiagram
    autonumber
    participant BrokerCRM as Broker CRM
    participant WebApp as Web App
    participant API as API
    participant MongoDB as MongoDB
    participant Redis as Redis
    participant OutboxRelay as Outbox Relay
    participant Kafka as Kafka
    participant Notifier as Notifier

    alt Join via Broker API
        BrokerCRM->>API: POST /api/broker/v1/subscriptions { userRef, accountLogin, leaderId, inviteCode?, settings }
    else Join via Web App
        WebApp->>API: POST /api/app/subscriptions { accountId, leaderId, inviteCode?, settings }
    end

    API->>MongoDB: Run eligibility checks (leader ACTIVE, invite, self-copy, graph cycle, cross-broker flags, minDeposit, broker limits)
    alt Any check fails
        API-->>BrokerCRM: 4xx Structured rejection error
    else All checks pass
        API->>MongoDB: Tx: insert subscriptions (status=ACTIVE, settingsVersion=1, hwm=followerEquity), subscriptionSettingsHistory, increment inviteLinks.uses (if invite), insert outbox (subscription.created webhook + emails)
        API->>Redis: Invalidate active subscriptions cache for leaderId

        opt copyExistingOpenTrades == true
            API->>MongoDB: Load leaderPositions (status=OPEN) for leaderId
            API->>API: Run copyEngine lot/SL-TP/risk calc & slippage check against current market price
            API->>MongoDB: Tx: insert copyOrders (PENDING or SKIPPED) + outbox (copy.exec.commands.{platform})
            OutboxRelay->>Kafka: Publish OPEN commands (key: followerBrokerId:login)
        end

        Notifier->>MongoDB: Consume outbox -> send subscription started email (user) + new follower email (leader) + webhook subscription.created
        API-->>BrokerCRM: 201 Subscription created (with any existing-trade copyOrders summary)
    end
```

### Steps
1. **Eligibility & graph cycle checks**: `API` checks leader status (`ACTIVE`), visibility/invite validity, self-copy prohibition, and performs a directed graph traversal (`leader → followers`) to reject any copy cycle (`A → B → A`).
2. **Cross-broker & deposit checks**: If leader and follower belong to different brokers, both `followerBroker.settings.allowExternalLeaders` and `leaderBroker.settings.exposeLeadersExternally` must be `true`. Follower account equity must meet `leader.minDeposit`.
3. **Settings validation**: Validates `copyMode`, lot bounds, `slTpSource`, `closeStrategy`, `REVERSE` permission (only if admin-enabled per broker), equity stop, daily loss, and broker max leverage/lot limits.
4. **Atomic creation**: Creates `subscriptions` (enforced by MongoDB partial unique index on active `(followerAccountId, leaderId)`), writes initial `subscriptionSettingsHistory` (`version: 1`), consumes invite use if applicable, invalidates Redis subscription cache for `leaderId`, and queues `subscription.created` webhook + user/leader emails in `outbox`.
5. **Copy existing open trades on join**: If `copyExistingOpenTrades` is `true`, `API` queries `leaderPositions` (`status: OPEN`), evaluates slippage vs current price and risk/lot rules, and enqueues `OPEN` commands via `outbox` to `copy.exec.commands.{platform}`.

### Failure Handling
- **Concurrent duplicate join**: MongoDB partial unique index rejects concurrent duplicate active subscriptions with `E11000` → `409 SUBSCRIPTION_ALREADY_ACTIVE`.
- **Slippage exceeded on existing open trade**: Existing trade is recorded as `copyOrder` `SKIPPED` (slippage exceeded) without blocking subscription creation.
- **Settings update later**: `PATCH /subscriptions/{id}` increments `settingsVersion`, appends a new `subscriptionSettingsHistory` snapshot, invalidates Redis cache, and fires `subscription.updated` webhook.

### Related Files / Modules
- `src/modules/subscriptions/`, `src/modules/leaders/`, `src/modules/copyEngine/`, `src/modules/brokerApi/`
- Collections: `subscriptions`, `subscriptionSettingsHistory`, `leaders`, `inviteLinks`, `tradingAccounts`, `brokers`, `leaderPositions`, `copyOrders`, `outbox`
