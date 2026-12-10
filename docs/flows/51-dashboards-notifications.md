# 51 — Dashboards & Notification Lifecycle

### Purpose
Map the data sources (cached vs live) powering the four dashboards (**User**, **Leader**, **Broker**, **Admin**) and trace the end-to-end **notification lifecycle** (`created → pushed → read`).

### Actors
`Broker User` (Follower / Leader), `Broker CRM` / Broker Staff, `Admin`, `Web App`, `API`, `MongoDB`, `Redis`, `Notifier`, `Socket Gateway`

### Diagram A: Dashboard Data Architecture (Live vs Cached Reads)

```mermaid
flowchart LR
    classDef ui fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px
    classDef api fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef store fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px

    subgraph Dashboards["Client Dashboards"]
        UD["User Dashboard<br/>(/api/app/dashboard)"]:::ui
        LD["Leader Dashboard<br/>(/api/app/leaders/me)"]:::ui
        BD["Broker Dashboard<br/>(/api/broker-portal/dashboard)"]:::ui
        AD["Admin Dashboard<br/>(/api/admin/dashboard)"]:::ui
    end

    API["apps/api<br/>(Tenant + RBAC Middleware)"]:::api

    subgraph Live["Live / Operational Data (MongoDB + Redis)"]
        L1["Redis / tradingAccounts.lastSnapshot<br/>(balance, equity, margin, live P&L)"]:::store
        L2["MongoDB: positions, copyOrders,<br/>subscriptions, notifications"]:::store
        L3["MongoDB: webhookDeliveries,<br/>apiKeys usage, killSwitches, auditLogs"]:::store
        L4["Kafka Lag / Prometheus /metrics<br/>+ bridge.heartbeat state"]:::store
    end

    subgraph Cached["Pre-Computed / Cached Data (Scheduler)"]
        C1["MongoDB: accountSnapshots (time-series)<br/>equity curve, daily/weekly/monthly P&L"]:::store
        C2["MongoDB: leaderStats, leaderboardSnapshots<br/>(TWR, drawdown, Sharpe-like, risk score, AUM)"]:::store
    end

    UD --> API
    LD --> API
    BD --> API
    AD --> API

    API --> L1
    API --> L2
    API --> L3
    API --> L4
    API --> C1
    API --> C2
```

### Diagram B: Notification Lifecycle (`created → pushed → read`)

```mermaid
sequenceDiagram
    autonumber
    participant ExecResults as Exec Results
    participant MongoDB as MongoDB
    participant Notifier as Notifier
    participant Redis as Redis
    participant SocketGateway as Socket Gateway
    participant WebApp as Web App
    participant API as API
    participant BrokerCRM as Broker CRM

    Note over ExecResults,MongoDB: Triggered by Exec Results, Market Guard, Scheduler, or API
    ExecResults->>MongoDB: Tx: Domain write + insert notifications (readAt=null) + insert outbox (push + email if opted in)
    Notifier->>MongoDB: Poll outbox (PENDING)
    Notifier->>Redis: Publish notification.new to user:{userId} (or broker:{brokerId} / admin)
    Redis->>SocketGateway: Deliver to active socket room
    SocketGateway-->>WebApp: emit("notification.new", { id, type, title, body, unreadCount })

    opt Email notification opted-in / mandatory
        Notifier->>Notifier: Render MJML template (branded per broker)
        Notifier-->>BrokerCRM: Send via Nodemailer (Mailpit dev / SMTP prod) + log delivery status
    end

    Note over WebApp,API: User Views & Marks Read
    WebApp->>API: GET /api/app/notifications (or Broker API GET /notifications/{userRef})
    API->>MongoDB: Query notifications (userId, readAt, cursor pagination) + unreadCount
    API-->>WebApp: 200 Notification list + unread count

    WebApp->>API: PATCH /api/app/notifications/{id}/read (or mark-all-read)
    API->>MongoDB: Update notifications set readAt = now
    API-->>WebApp: 200 Updated unreadCount
```

### Dashboard Data Breakdown (Live vs Cached)

| Dashboard | Live Data (Real-Time / Direct Query) | Cached / Pre-Computed Data (`Scheduler` / Time-Series) |
|---|---|---|
| **User** | Balance/equity/margin (`lastSnapshot` + Socket `account.equity`), open `positions` (`COPY` + `MANUAL`, via `/api/app/positions` & `GET /api/broker/v1/users/{userRef}/positions?status=open\|closed`), active `subscriptions` (`GET /api/broker/v1/users/{userRef}/subscriptions`), unread `notifications` | History P&L by day/week/month/leader/symbol, win rate, profit factor, max drawdown, `accountSnapshots` equity curve |
| **Leader** | Open `leaderPositions`, live anonymised follower copy aggregates, current followers & AUM | `leaderStats` (TWR return, monthly returns, max drawdown, Sharpe-like ratio, risk score 1–10, avg holding time, trades/week) |
| **Broker** | Active users/followers/leaders, bridge status, `killSwitches`, recent `webhookDeliveries`, failed executions | Copied volume aggregates, P&L & fees (`GET /api/broker/v1/reports/summary?from&to`), daily API usage metrics, daily mismatch reports |
| **Admin** | `brokers` review queue, `killSwitches`, stuck `UNKNOWN` `copyOrders`, consumer lag per topic, `*.dlq` viewer, `auditLogs` | Execution latency percentiles (p95), failure rates (`/metrics`), platform-wide stats |

### Steps
1. **Dashboard queries**: `API` enforces tenant scoping (`brokerId`) and RBAC before aggregating live `MongoDB`/`Redis` state and pre-computed `Scheduler` snapshots.
2. **Notification creation**: Any significant event (copy failure, equity stop, daily loss, leader suspended, KYB review comment) inserts a `notifications` document (`readAt: null`) and `outbox` task inside the triggering transaction.
3. **Real-time & email push**: `Notifier` broadcasts `notification.new` via Redis → `Socket Gateway` and sends MJML email if the user opted in (or if mandatory, such as KYB `CHANGES_REQUESTED`).
4. **Read acknowledgement**: Users fetch unread counts and list via `/api/app/notifications` (or Broker API `GET /notifications/{userRef}`) and mark items read (`readAt = now`).

### Failure Handling
- **User offline when notification fires**: Persisted in `notifications` (`readAt: null`) so unread badge and history load cleanly on next login.
- **Email SMTP error**: Delivery status logged; retried or manually resent by Admin/support.

### Related Files / Modules
- `src/modules/notifications/`, `src/modules/stats/`, `src/modules/admin/`, `src/modules/brokers/`
- `apps/notifier/index.js`, `apps/api/index.js`, `src/templates/email/`
- Collections: `notifications`, `outbox`, `accountSnapshots`, `leaderStats`, `tradingAccounts`, `webhookDeliveries`, `auditLogs`
