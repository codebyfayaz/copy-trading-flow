# 21 — Leader Application, Communities, Invites & Auto-Suspend

### Purpose
Cover the full lifecycle of a Strategy Provider (`leaders`): applying with a linked account, optional broker approval, managing community visibility (`PUBLIC` / `PRIVATE` / `HIDDEN`), invite links (`inviteLinks`), follower management, and automated risk suspension rules.

### Actors
- `Broker User` (applying as Leader or managing community via `Web App`)
- `API` (`/api/app/become-leader`, `/api/app/leaders/*`, `/api/app/invites/*`, `/api/broker-portal/*`)
- `Broker CRM` / Broker Staff (approving leader applications if `requireLeaderApproval` is enabled)
- `Scheduler` (running periodic auto-suspend checks for drawdown, inactivity, martingale/lot spikes)
- `MongoDB` (`leaders`, `users`, `tradingAccounts`, `inviteLinks`, `subscriptions`, `notifications`, `outbox`, `auditLogs`)
- `Notifier` & `Socket Gateway`

### Diagram A: Become Leader, Approval, Visibility & Invite Flow

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef pending fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Apply(["User applies: POST /api/app/become-leader<br/>accountId, nickname, bio, tags, minDeposit, fees, visibility"]) --> CheckAcc{"Verified account &<br/>fees <= platform/broker caps?"}
    CheckAcc -->|"No"| ErrApply["400 / 422 Invalid account or fee cap exceeded"]:::danger
    CheckAcc -->|"Yes"| ReqApp{"broker.settings.<br/>requireLeaderApproval?"}

    ReqApp -->|"true"| PendingL["Create leader status=PENDING<br/>Notify Broker Portal"]:::pending
    PendingL --> BrokerDec{"Broker Staff decision"}
    BrokerDec -->|"Reject"| RejL["Leader rejected + notify user"]:::danger
    BrokerDec -->|"Approve"| ActiveL["Set leader status=ACTIVE<br/>Add LEADER roleFlag on user<br/>Notify leader (approved)"]:::happy

    ReqApp -->|"false"| ActiveL

    ActiveL --> Vis{"Community Visibility"}
    Vis -->|"PUBLIC"| Pub["Listed in /leaders & discovery<br/>Anyone eligible can Join"]:::happy
    Vis -->|"PRIVATE"| Priv["Listed in /leaders & discovery<br/>Join disabled without valid inviteCode"]:::warn
    Vis -->|"HIDDEN"| Hid["Excluded from public listings<br/>Reachable via invite link only"]:::warn

    Priv --> InvCreate["Leader creates inviteLinks:<br/>code, expiresAt, maxUses"]
    Hid --> InvCreate
    InvCreate --> InvRedeem{"Redeem inviteCode:<br/>not revoked, !expired, uses < maxUses?"}
    InvRedeem -->|"Valid"| IncUse["Increment uses atomically<br/>Allow join flow"]:::happy
    InvRedeem -->|"Invalid / Exhausted / Expired"| ErrInv["400 / 410 INVITE_INVALID_OR_EXPIRED"]:::danger
```

### Diagram B: Auto-Suspend & Community Controls Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Scheduler as Scheduler
    participant API as API
    participant MongoDB as MongoDB
    participant Notifier as Notifier
    participant SocketGateway as Socket Gateway
    participant BrokerUser as Broker User

    Note over Scheduler,MongoDB: Automated Risk & Inactivity Monitoring
    Scheduler->>MongoDB: Load ACTIVE leaders, leaderStats, platformSettings auto-suspend thresholds
    Scheduler->>Scheduler: Evaluate rules: drawdown > X%, inactivity > N days, lot spike > 10x avg, martingale pattern
    alt Threshold breached
        Scheduler->>MongoDB: Tx: Update leader status ACTIVE -> SUSPENDED, pause/halt new copies, insert notifications + outbox (leader.status_changed + emails) + auditLogs
        Notifier->>MongoDB: Poll outbox -> email leader (auto-suspended) & notify all active followers
        SocketGateway-->>BrokerUser: Push notification.new (leader suspended)
    end

    Note over BrokerUser,API: Leader Community Controls
    BrokerUser->>API: POST /api/app/leaders/me/pause (or /close, or kick follower)
    API->>MongoDB: Update leader status (PAUSED or CLOSED) or stop kicked follower subscription + outbox (leader closed community / kicked)
    API-->>BrokerUser: 200 Updated (followers remain anonymised: alias, equity bucket, since date, total AUM)
```

### Steps
1. **Apply as leader**: User submits `accountId`, `nickname`, `avatar`, `bio`, trading style tags, self-declared risk level, `minDeposit`, fee structure (performance HWM %, monthly subscription, volume fee—validated against broker/platform caps), and `visibility`.
2. **Approval gate**: If `broker.settings.requireLeaderApproval` is enabled, `leaders.status` starts as `PENDING` until approved by Broker Staff; otherwise it activates immediately (`ACTIVE`) and grants the `LEADER` flag.
3. **Visibility & invites**: `PUBLIC` leaders allow direct join; `PRIVATE` leaders appear in listings but require an `inviteCode`; `HIDDEN` leaders are omitted from listings and accessible only by invite link. `inviteLinks` enforces `expiresAt`, `maxUses`, and revocation atomically (`uses < maxUses`).
4. **Community management**: Leaders can `PAUSED` (block new copies), `CLOSED` (close community and notify followers), kick individual followers, and view anonymised follower metrics + AUM.
5. **Auto-suspend**: `Scheduler` checks drawdown, inactivity, lot spikes (>10× average), and martingale patterns against `platformSettings` thresholds; breaches move the leader to `SUSPENDED` and notify both leader and followers.

### Failure Handling
- **Fee cap violation**: Returns `422` if requested performance/subscription/volume fees exceed platform or broker caps.
- **Race condition on last invite slot**: Atomic `findOneAndUpdate({ code, revokedAt: null, $expr: { $lt: ["$uses", "$maxUses"] } })` prevents oversubscription beyond `maxUses`.
- **Self-approval attempt**: Tenant + RBAC middleware blocks `USER` from calling broker-portal approval endpoints.

### Related Files / Modules
- `src/modules/leaders/`, `src/modules/brokers/`, `src/jobs/`, `apps/scheduler/index.js`
- Collections: `leaders`, `users`, `inviteLinks`, `subscriptions`, `notifications`, `outbox`, `platformSettings`, `auditLogs`
