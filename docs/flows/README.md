# Architecture Flow Design — Multi-Broker Copy Trading Platform

Complete Mermaid flow design derived from `copy-trading-platform-backend-prompt.md` (`PROMPT.md`).

> **Interactive Viewer**: Open [`viewer.html`](./viewer.html) in a browser (via local static server or direct file open) to browse all diagrams with sidebar navigation, search, light/dark mode, zoom/pan, and SVG export.

---

## Recommended Reading Order & Diagram Index

| # | File | One-Line Description |
|---|---|---|
| 00 | [00-legend.md](./00-legend.md) | Visual notation, status colour palette, and consistent sequence participant names. |
| 01 | [01-system-context.md](./01-system-context.md) | System context (`flowchart LR`) of Broker CRMs, users, admins, bridges, trading servers, S3, email, and Doppler. |
| 02 | [02-containers-processes.md](./02-containers-processes.md) | Modular monolith processes (`apps/*`), MongoDB, Redis, Kafka, Socket.IO, BullMQ, and communication protocols. |
| 03 | [03-deployment.md](./03-deployment.md) | Local dev (`docker-compose`) and production topology (Ubuntu Docker, Nginx/Certbot, Windows MT5 Bridge, Ark Bridge). |
| 04 | [04-kafka-topology.md](./04-kafka-topology.md) | Every Kafka topic, message key, consumer group, retention, ordering guarantee, and `*.dlq` routing. |
| 05 | [05-data-model-erd.md](./05-data-model-erd.md) | Entity-relationship diagrams and indexes for all 32 MongoDB collections in `PROMPT.md` §6. |
| 10 | [10-broker-onboarding.md](./10-broker-onboarding.md) | Broker self-registration, email verification, multi-step KYB draft, document upload, and submission. |
| 11 | [11-admin-review.md](./11-admin-review.md) | Admin KYB review, `bridge.manager.test`, request-changes loop, `bridge.broker.register` approval, and rejection. |
| 12 | [12-api-keys-hmac.md](./12-api-keys-hmac.md) | Middleware flowchart for API key lookup, revocation, IP allowlist, 300 s timestamp drift, HMAC, rate limit, and idempotency. |
| 13 | [13-sso-oauth.md](./13-sso-oauth.md) | Sequence diagrams for `POST /sso/launch` (60 s one-time code) and OAuth 2.0 Authorization Code + PKCE. |
| 14 | [14-webhooks.md](./14-webhooks.md) | Outbox → `Notifier` → signed POST (`X-Webhook-Signature`), 24 h exponential backoff, dead-lettering, and portal log. |
| 20 | [20-user-account-linking.md](./20-user-account-linking.md) | `users/upsert`, trading account linking via `bridge.account.info`, query, and safe unlinking. |
| 21 | [21-leader-community-invites.md](./21-leader-community-invites.md) | Become-leader application, optional broker approval, `PUBLIC`/`PRIVATE`/`HIDDEN` visibility, invites, and auto-suspend. |
| 22 | [22-join-leader-subscription.md](./22-join-leader-subscription.md) | Eligibility & cycle-detection checks, Broker API & Web App subscription creation, and copying existing open trades. |
| 30 | [30-copy-open-flow.md](./30-copy-open-flow.md) | End-to-end leader open → Normalizer → Copy Engine fan-out (<100 ms p95) → Outbox → Bridge → Exec Results + `SKIPPED` pipeline. |
| 31 | [31-lot-calculation.md](./31-lot-calculation.md) | Lot calculation across all 5 copy modes, step normalization, clamping, `LOT_TOO_SMALL`, and worked numerical examples. |
| 32 | [32-sltp-resolution.md](./32-sltp-resolution.md) | SL/TP source resolution (`FOLLOW_LEADER`/`OWN`/`BOTH`/`NONE`), unit conversion, and native vs virtual stops. |
| 33 | [33-copy-close-flow.md](./33-copy-close-flow.md) | Leader close sequence + decision table for `MIRROR`, `ONLY_IN_PROFIT`, `ONLY_IN_LOSS`, `MANUAL`, and `DETACHED`. |
| 34 | [34-modify-and-partial-close.md](./34-modify-and-partial-close.md) | Leader SL/TP modification mirroring and proportional partial close volume step rounding & dust handling. |
| 35 | [35-execution-results-failures.md](./35-execution-results-failures.md) | Execution outcomes (`FILLED`/`PARTIAL`/`REJECTED`/`FAILED`/`EXPIRED`/`UNKNOWN`), retries, alerts, and auto-pause. |
| 36 | [36-manual-trades.md](./36-manual-trades.md) | Manual open/modify/close pipeline (`origin: MANUAL`) and detaching copied positions (`DETACHED_MANUAL_CLOSE`). |
| 40 | [40-market-guard.md](./40-market-guard.md) | Equity stop, daily loss limit, subscription TP target, and virtual SL/TP with Redis Redlock deduplication. |
| 41 | [41-kill-switch-circuit-breaker.md](./41-kill-switch-circuit-breaker.md) | Hierarchical kill-switch check (`Global → Broker → Leader → Symbol`) and `bridge.heartbeat` circuit breaker. |
| 42 | [42-reconciliation.md](./42-reconciliation.md) | Periodic `bridge.positions.snapshot` comparison, orphan/mismatch resolution, and `UNKNOWN` order healing. |
| 43 | [43-outbox-idempotency-dlq.md](./43-outbox-idempotency-dlq.md) | Transactional outbox, 3-layer idempotency (event, `commandId`, bridge), and `*.dlq` admin replay. |
| 50 | [50-realtime-live-feed.md](./50-realtime-live-feed.md) | Socket.IO rooms, private community authorization, Redis adapter, 1/s throttling, and anonymised aggregates. |
| 51 | [51-dashboards-notifications.md](./51-dashboards-notifications.md) | User/Leader/Broker/Admin dashboard live vs cached reads and notification (`created → pushed → read`) lifecycle. |
| 52 | [52-stats-leaderboard.md](./52-stats-leaderboard.md) | Scheduler TWR, risk score (1–10), leaderboard ranking, visibility rules, and delayed entry prices for non-members. |
| 60 | [60-state-machines.md](./60-state-machines.md) | Formal `stateDiagram-v2` lifecycles for broker, subscription, copyOrder, position, leader, and webhook delivery. |
| — | [OPEN_QUESTIONS.md](./OPEN_QUESTIONS.md) | Open questions, gaps, and ambiguities identified in `PROMPT.md`. |

---

## `PROMPT.md` Coverage Cross-Check Table

### 1. Processes (`PROMPT.md` §3 & §5.7/§8.1)

| Process | Covered In |
|---|---|
| `api` | `01`, `02`, `03`, `10`, `11`, `12`, `13`, `14`, `20`, `21`, `22`, `36`, `43`, `50`, `51`, `52` |
| `copy-engine` | `01`, `02`, `03`, `04`, `30`, `31`, `32`, `33`, `34`, `41`, `43` |
| `exec-results` | `01`, `02`, `03`, `04`, `30`, `33`, `34`, `35`, `36`, `40`, `43`, `50`, `51` |
| `market-guard` | `01`, `02`, `03`, `04`, `32`, `40`, `41`, `43` |
| `scheduler` | `01`, `02`, `03`, `04`, `21`, `35`, `42`, `51`, `52` |
| `notifier` | `01`, `02`, `03`, `10`, `11`, `14`, `21`, `22`, `30`, `33`, `35`, `36`, `40`, `41`, `42`, `50`, `51` |
| `mock-bridge` | `01`, `02`, `03` |
| `Normalizer` & `Outbox Relay` | `02`, `04`, `11`, `14`, `20`, `22`, `30`, `33`, `34`, `36`, `40`, `42`, `43` |

### 2. Kafka Topics & Control Commands (`PROMPT.md` §8.1 & §5)

| Topic / Control Message | Covered In |
|---|---|
| `mt5.trade.events` | `01`, `02`, `04`, `30`, `33`, `34` |
| `ark.trade.events` | `01`, `02`, `04`, `30`, `33`, `34` |
| `trade.events.normalized` | `02`, `04`, `30`, `33`, `34`, `43` |
| `copy.exec.commands.mt5` | `01`, `02`, `04`, `22`, `30`, `32`, `33`, `34`, `36`, `40`, `43` |
| `copy.exec.commands.ark` | `01`, `02`, `04`, `22`, `30`, `32`, `33`, `34`, `36`, `40`, `43` |
| `copy.exec.results` | `01`, `02`, `04`, `30`, `33`, `34`, `35`, `36`, `40`, `43` |
| `bridge.account.updates` | `01`, `02`, `04`, `33`, `40`, `50` |
| `bridge.prices.ticks` | `01`, `02`, `04`, `40` |
| `bridge.control.requests` (`bridge.manager.test`, `bridge.broker.register`, `bridge.account.info`, `bridge.symbols.sync`, `bridge.position.get`, `bridge.positions.snapshot`) | `01`, `02`, `04`, `11`, `20`, `33`, `35`, `42` |
| `bridge.control.responses` | `01`, `02`, `04`, `11`, `20`, `33`, `42` |
| `bridge.heartbeat` | `01`, `02`, `04`, `41`, `51` |
| `*.dlq` | `04`, `30`, `43`, `51` |

### 3. MongoDB Collections (`PROMPT.md` §6 — All 32 Collections)

| Collection | Covered In |
|---|---|
| `brokers` | `05`, `10`, `11`, `12`, `22`, `31`, `36`, `41`, `51`, `52` |
| `brokerStatusHistory` | `05`, `10`, `11`, `60` |
| `brokerReviewComments` | `05`, `11` |
| `brokerDocuments` | `05`, `10`, `11` |
| `brokerStaff` | `05`, `10` |
| `apiKeys` | `05`, `11`, `12`, `51` |
| `oauthClients` | `05`, `13` |
| `oauthCodes` | `05`, `13` |
| `ssoLaunchCodes` | `05`, `13` |
| `webhookEndpoints` | `05`, `11`, `14` |
| `webhookDeliveries` | `05`, `14`, `51`, `60` |
| `users` | `05`, `13`, `20`, `21` |
| `tradingAccounts` | `05`, `20`, `22`, `31`, `35`, `36`, `40`, `42`, `51` |
| `accountSnapshots` | `05`, `40`, `51`, `52` |
| `leaders` | `05`, `21`, `22`, `50`, `52`, `60` |
| `inviteLinks` | `05`, `21`, `22` |
| `subscriptions` | `05`, `20`, `21`, `22`, `30`, `31`, `32`, `33`, `35`, `40`, `50`, `51`, `52`, `60` |
| `subscriptionSettingsHistory` | `05`, `22` |
| `leaderPositions` | `05`, `22`, `30`, `31`, `33`, `34`, `50`, `51`, `52` |
| `copyOrders` | `05`, `22`, `30`, `31`, `32`, `33`, `34`, `35`, `36`, `40`, `42`, `43`, `50`, `51`, `60` |
| `positions` | `05`, `30`, `32`, `33`, `34`, `35`, `36`, `40`, `42`, `50`, `51`, `60` |
| `positionLinks` | `05`, `30`, `33`, `34`, `35`, `42` |
| `symbols` | `05`, `30`, `31`, `32`, `34`, `36` |
| `processedEvents` | `05`, `30`, `33`, `34`, `43` |
| `outbox` | `05`, `10`, `11`, `14`, `20`, `21`, `22`, `30`, `33`, `34`, `35`, `36`, `40`, `41`, `42`, `43`, `51` |
| `notifications` | `05`, `14`, `21`, `35`, `36`, `40`, `42`, `51` |
| `leaderStats` | `05`, `21`, `51`, `52` |
| `leaderboardSnapshots` | `05`, `51`, `52` |
| `feeLedger` (Phase 2) | `05` |
| `killSwitches` | `05`, `30`, `41`, `51` |
| `platformSettings` | `05`, `21` |
| `auditLogs` | `05`, `11`, `12`, `20`, `21`, `41`, `42`, `43`, `51` |

### 4. Statuses & Reason Codes (`PROMPT.md` §5, §6, §8)

| Status / Reason Group | Values Covered | Covered In |
|---|---|---|
| Broker application | `DRAFT`, `SUBMITTED`, `UNDER_REVIEW`, `CHANGES_REQUESTED`, `RESUBMITTED`, `APPROVED`, `REJECTED`, `SUSPENDED` | `00`, `05`, `10`, `11`, `60` |
| Broker documents | `PENDING`, `ACCEPTED`, `REJECTED` | `10`, `11` |
| Subscription | `ACTIVE`, `PAUSED`, `STOPPED` | `00`, `05`, `22`, `35`, `40`, `60` |
| Leader | `PENDING`, `ACTIVE`, `PAUSED`, `SUSPENDED`, `CLOSED` | `05`, `21`, `22`, `60` |
| Community visibility | `PUBLIC`, `PRIVATE`, `HIDDEN` | `21`, `22`, `50`, `52` |
| Copy modes | `FIXED_LOT`, `MULTIPLIER`, `EQUITY_RATIO`, `FIXED_RISK_PERCENT`, `ALLOCATED_AMOUNT` | `31` |
| Copy direction & SL/TP & close strategy | `BOTH`, `BUY_ONLY`, `SELL_ONLY`, `REVERSE`; `FOLLOW_LEADER`, `OWN`, `BOTH`, `NONE`; `MIRROR`, `ONLY_IN_PROFIT`, `ONLY_IN_LOSS`, `MANUAL` | `30`, `32`, `33`, `34` |
| CopyOrder status | `PENDING`, `SENT`, `FILLED`, `PARTIAL`, `REJECTED`, `FAILED`, `EXPIRED`, `UNKNOWN`, `SKIPPED` | `00`, `05`, `30`, `35`, `42`, `60` |
| Position status & closeReason | `OPEN`, `CLOSED`, `DETACHED`, `DETACHED_MANUAL_CLOSE`; `SL`, `TP`, `SO`, `MANUAL`, `COPY_CLOSE` | `00`, `05`, `33`, `36`, `60` |
| Error / skip reason codes | `NOT_ENOUGH_MONEY`, `MARKET_CLOSED`, `INVALID_VOLUME`, `TRADE_DISABLED`, `PRICE_CHANGED`, `ACCOUNT_NOT_FOUND`, `TIMEOUT`, `LOT_TOO_SMALL`, `SYMBOL_NOT_MAPPED` | `30`, `31`, `35` |

### 5. REST, OAuth, Webhook & Socket Endpoints (`PROMPT.md` §5.4, §5.13, §7, §11)

| Endpoint / Group | Covered In |
|---|---|
| `/api/auth/*` (register, verify-email, refresh, 2FA) | `02`, `10`, `50` |
| `/api/sso/callback` | `02`, `13` |
| `/api/broker-portal/*` (application, documents, submit, resubmit, webhooks, dashboard) | `02`, `10`, `11`, `14`, `21`, `51` |
| `/api/admin/*` (review, test-manager, request-changes, approve, reject, kill switches, dlq, dashboard) | `02`, `11`, `41`, `43`, `51` |
| `/api/app/*` (accounts, become-leader, leaders, subscriptions, trades, notifications, dashboard) | `02`, `20`, `21`, `22`, `36`, `51`, `52` |
| `/api/broker/v1/users/upsert`, `POST /users/{userRef}/accounts`, `GET /users/{userRef}`, `DELETE /users/{userRef}/accounts/{login}` | `12`, `20` |
| `/api/broker/v1/sso/launch` | `12`, `13` |
| `GET /oauth/authorize`, `POST /oauth/token`, `POST /oauth/revoke`, `GET /oauth/userinfo` | `13` |
| `GET /leaders`, `GET /leaders/{leaderId}`, `GET /leaders/{leaderId}/trades?status=open\|closed` | `52` |
| `POST /subscriptions`, `GET /users/{userRef}/subscriptions`, `PATCH /subscriptions/{id}`, `POST /subscriptions/{id}/pause\|resume\|stop` | `22`, `51`, `60` |
| `GET /users/{userRef}/positions?status=open\|closed`, `POST /trades/open`, `POST /trades/{positionId}/close`, `PATCH /trades/{positionId}` | `36`, `51` |
| `GET /reports/summary?from&to`, `GET /notifications/{userRef}` | `51` |
| Webhooks (`broker.status_changed`, `subscription.*`, `copy.trade.*`, `trade.manual.*`, `account.equity_stop_triggered`, `leader.status_changed`, `fee.charged`) | `14`, `22`, `30`, `33`, `35`, `36`, `40` |
| Socket.IO rooms & events (`leader:`, `user:`, `broker:`, `admin`; `position.*`, `copy.order.updated`, `notification.new`, `account.equity`) | `50`, `51` |
| Mock bridge HTTP (`POST /mock/leader/:login/open`, `/close`, `/modify`, `GET /mock/accounts`) | `02` |
| Observability (`/health`, `/ready`, `/metrics`, `/docs`) | `02`, `03`, `51` |
