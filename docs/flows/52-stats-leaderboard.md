# 52 — Leader Stats, Risk Score & Leaderboard Discovery

### Purpose
Show how `Scheduler` (BullMQ) computes time-weighted returns (TWR), drawdown, Sharpe-like ratio, and risk scores (1–10), materializes `leaderboardSnapshots`, and serves the discovery API (`GET /api/broker/v1/leaders`, `/api/app/leaders`) with community visibility rules (`PUBLIC` / `PRIVATE` / `HIDDEN`) and delayed entry prices for non-members.

### Actors
`Scheduler` (`apps/scheduler`), `Redis` (BullMQ + leaderboard cache), `MongoDB` (`leaderPositions`, `accountSnapshots`, `leaders`, `leaderStats`, `leaderboardSnapshots`, `subscriptions`), `API`, `Broker CRM`, `Broker User`

### Diagram A: Stats & Leaderboard Computation Pipeline (`Scheduler`)

```mermaid
flowchart TD
    classDef proc fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px

    Cron(["BullMQ Recurring Job<br/>(apps/scheduler)"]) --> Fetch["Load ACTIVE leaders, closed/open leaderPositions,<br/>& accountSnapshots (deposits/withdrawals excluded)"]
    Fetch --> TWR["Compute Time-Weighted Return (TWR)<br/>across periods: 7d, 30d, 90d, all"]:::proc
    TWR --> Metrics["Compute Max Drawdown, Win Rate, Sharpe-like Ratio,<br/>Avg Holding Time, Trades/Week, Avg Lot, Followers, AUM"]:::proc
    Metrics --> Risk["Compute Risk Score (1-10) from:<br/>drawdown, volatility, leverage use, martingale patterns"]:::proc
    Risk --> SaveStats["Upsert leaderStats & update leaders.statsCache"]
    SaveStats --> Eligible{"Track record >= 30d &<br/>min trades & risk threshold?"}
    Eligible -->|"Yes"| Rank["Compute weighted return adjusted for drawdown<br/>Rank leaders per period (7d/30d/90d/all)"]:::proc
    Eligible -->|"No"| SkipRank["Exclude from top leaderboard<br/>(still keep leaderStats)"]
    Rank --> Snap["Save leaderboardSnapshots + warm Redis cache"]:::happy
```

### Diagram B: Discovery API & Visibility / Delayed-Entry Sequence

```mermaid
sequenceDiagram
    autonumber
    participant BrokerCRM as Broker CRM
    participant WebApp as Web App
    participant API as API
    participant Redis as Redis
    participant MongoDB as MongoDB

    alt Broker API Listing
        BrokerCRM->>API: GET /api/broker/v1/leaders?sort=score&period=30d&platform=MT5&visibility=...
    else Web App Discovery
        WebApp->>API: GET /api/app/leaders?sort=return&period=30d
    end

    API->>MongoDB: Check caller broker.settings.allowExternalLeaders
    API->>Redis: Read cached leaderboardSnapshots (fallback MongoDB)
    API->>API: Filter out HIDDEN leaders & filter cross-broker unless exposeLeadersExternally==true
    API->>API: Tag action per card: PUBLIC -> Join | PRIVATE -> Invite only (join disabled)
    API-->>WebApp: 200 Paginated leader cards + stats

    Note over WebApp,API: View Leader Trades Summary (Non-Member Privacy)
    WebApp->>API: GET /api/broker/v1/leaders/{leaderId}/trades?status=open
    API->>MongoDB: Check if caller has ACTIVE subscription (or valid invite) & load leader privacy settings
    alt Caller is NOT a member & leader delays/hides open entries
        API->>MongoDB: Fetch open leaderPositions older than delay (e.g. 30 min) or redact entry prices
        API-->>WebApp: 200 Delayed / redacted open trade summary
    else Caller IS an active member (or no delay set)
        API-->>WebApp: 200 Full open/closed trade history
    end
```

### Steps
1. **Stats calculation (`Scheduler`)**: Periodically aggregates `leaderPositions` and `accountSnapshots` to calculate Time-Weighted Return (preventing deposit/withdrawal distortion), max drawdown, Sharpe-like ratio, win rate, avg holding time, trades/week, avg lot, followers count, AUM, and track-record age.
2. **Risk score (1–10)**: Quantifies drawdown severity, return volatility, effective leverage, and martingale sizing patterns; stores results in `leaderStats` and `leaders.statsCache`.
3. **Leaderboard ranking**: Filters candidates meeting minimum 30-day track record, minimum trade count, and risk thresholds, scores by drawdown-adjusted return per period (`7d`, `30d`, `90d`, `all`), and writes `leaderboardSnapshots`.
4. **Discovery visibility rules**:
   - `PUBLIC`: Listed; shows **Join** action.
   - `PRIVATE`: Listed; shows **Invite only** (Join disabled until an `inviteCode` is supplied).
   - `HIDDEN`: Never appears in public listings or leaderboard; reachable only via direct invite link.
   - Cross-broker leaders appear only if caller's broker has `allowExternalLeaders: true` and leader's broker has `exposeLeadersExternally: true`.
5. **Trade privacy**: Non-members querying `GET /leaders/{leaderId}/trades?status=open` see delayed open trades (e.g. after 30 min) or hidden entry prices according to the leader's privacy settings.

### Failure Handling
- **Redis cache miss**: `API` reads `leaderboardSnapshots` directly from `MongoDB` and repopulates Redis.
- **New leader (< 30 days)**: Excluded from official leaderboard ranks (`leaderboardSnapshots`) while still accessible via direct link and tracked in `leaderStats`.

### Related Files / Modules
- `apps/scheduler/index.js`, `src/jobs/`, `src/modules/stats/`, `src/modules/leaders/`, `src/modules/brokerApi/`
- Collections: `leaderStats`, `leaderboardSnapshots`, `leaders`, `leaderPositions`, `accountSnapshots`, `subscriptions`, `brokers`
