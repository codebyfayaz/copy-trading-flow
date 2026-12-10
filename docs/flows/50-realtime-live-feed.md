# 50 — Realtime Live Community Feed & Socket.IO Gateway

### Purpose
Document Socket.IO room topology (`leader:{leaderId}`, `user:{userId}`, `broker:{brokerId}`, `admin`), room authorization (especially `PRIVATE`/`HIDDEN` communities), live P&L throttling (at most 1 update/s per room), multi-instance scaling via Redis adapter, and how follower copy statuses are aggregated per leader position without leaking PII.

### Actors
- `Broker User` (Leader or Follower on `Web App`)
- `Broker CRM` / Broker Staff & `Admin` (on `Web App`)
- `Socket Gateway` (inside `apps/api`, Socket.IO with Redis adapter)
- `Redis` (Socket.IO pub/sub adapter + rate/throttle state)
- `Kafka` (`bridge.account.updates`)
- `Exec Results` & `Notifier` (emit room events)
- `MongoDB` (`leaders`, `subscriptions`, `copyOrders`, `leaderPositions`)

```mermaid
sequenceDiagram
    autonumber
    participant BrokerUser as Broker User
    participant WebApp as Web App
    participant SocketGateway as Socket Gateway
    participant Redis as Redis
    participant MongoDB as MongoDB
    participant ExecResults as Exec Results
    participant MT5Bridge as MT5 Bridge
    participant Kafka as Kafka

    BrokerUser->>WebApp: Open Live Community Feed
    WebApp->>SocketGateway: Connect WSS + JWT auth handshake
    SocketGateway->>SocketGateway: Verify JWT -> bind userId, brokerId, role
    SocketGateway->>Redis: Join personal room user:{userId} (or broker:{brokerId} / admin)

    WebApp->>SocketGateway: emit("join:leader", { leaderId })
    SocketGateway->>MongoDB: Check leader visibility & user subscription status
    alt Leader is PRIVATE/HIDDEN and user is NOT active member or leader owner
        SocketGateway-->>WebApp: emit("error", FORBIDDEN_PRIVATE_COMMUNITY)
    else Authorized
        SocketGateway->>Redis: Join room leader:{leaderId} (via Redis adapter across API pods)
        SocketGateway-->>WebApp: Joined leader:{leaderId} + initial open positions & aggregate counts
    end

    Note over ExecResults,SocketGateway: Trade Copy Execution Broadcast
    ExecResults->>MongoDB: Aggregate follower copyOrders for leaderPositionId (filled, failed, skipped, pending, totalVolume, reasonSummary)
    ExecResults->>Redis: Publish position.opened & copy.order.updated
    Redis->>SocketGateway: Fan out across all API instances
    SocketGateway-->>WebApp: To leader:{leaderId}: anonymised aggregate counts only
    SocketGateway-->>WebApp: To user:{followerId}: full follower copyOrder & position row

    Note over MT5Bridge,SocketGateway: Throttled Live P&L Stream
    MT5Bridge->>Kafka: High-frequency bridge.account.updates
    Kafka->>SocketGateway: Consume account/position floating P&L
    SocketGateway->>Redis: Check throttle key (<= 1 update/sec per room)
    alt Within 1s throttle window
        SocketGateway-->>SocketGateway: Coalesce / drop intermediate frame
    else Window elapsed
        SocketGateway-->>WebApp: emit("account.equity") / live P&L (max 1/s per room)
    end
```

### Room & Event Authorization Matrix

| Room | Allowed Subscribers | Events Delivered | Privacy / Visibility Rule |
|---|---|---|---|
| `user:{userId}` | Authenticated `userId` only | `position.*`, `copy.order.updated`, `notification.new`, `account.equity` | Full detail of the user's own orders, positions, failure reasons, and equity |
| `leader:{leaderId}` | `PUBLIC` → any auth user; `PRIVATE`/`HIDDEN` → active follower or leader owner only | `position.opened\|modified\|closed` (leader), `copy.order.updated` (aggregated) | Leader & members see **anonymised aggregates** (`filled`, `failed`, `skipped`, `pending`, total volume, reason counts); delayed entry price for non-members if configured |
| `broker:{brokerId}` | `BROKER_OWNER`, `BROKER_STAFF` of `brokerId` | Tenant execution alerts, bridge outage banners | Strictly tenant-scoped |
| `admin` | Platform staff (`ADMIN`, `SUPER_ADMIN`, `COMPLIANCE`, `SUPPORT`) | Global kill-switch state, bridge outages, system alerts | Platform-wide visibility |

### Steps
1. **Authenticated handshake (1–4)**: Client connects with JWT; `Socket Gateway` automatically joins `user:{userId}` (or `broker:{brokerId}` / `admin` for staff).
2. **Room authorization (5–9)**: Subscribing to `leader:{leaderId}` checks `leaders.visibility` and `subscriptions` membership in `MongoDB` so non-members cannot eavesdrop on `PRIVATE` or `HIDDEN` communities.
3. **Aggregate fan-out (10–14)**: When `Exec Results` processes fills or skips, it pushes detailed personal events to `user:{userId}` and anonymised summary counts (`filled / failed / skipped / pending`, total volume, failure reasons) to `leader:{leaderId}`.
4. **Cross-instance Redis adapter**: All `apps/api` replicas share rooms seamlessly via `@socket.io/redis-adapter`.
5. **1 update/sec throttling (15–19)**: High-frequency `bridge.account.updates` are throttled to at most 1 frame/second per room.

### Failure Handling
- **Expired JWT on reconnect**: Handshake rejects with unauthorized error; client refreshes token via `/api/auth/refresh` and reconnects.
- **Redis pub/sub disconnect**: Automatic reconnect; clients re-sync initial snapshot via REST (`/api/app/*`) on reconnect.

### Related Files / Modules
- `src/infra/socket.js`, `apps/api/index.js`, `apps/exec-results/index.js`, `apps/notifier/index.js`
- Collections: `leaders`, `subscriptions`, `copyOrders`, `leaderPositions`, `positions`
