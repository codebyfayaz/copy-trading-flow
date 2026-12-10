# Build Prompt — Multi-Broker Copy Trading Platform (Backend, Development Mode)

> Paste this whole document into Claude Code (or save it as `PROMPT.md` / `CLAUDE.md` at the repo root) and tell it: **"Build this project in development mode, phase by phase, following PROMPT.md."**

---

## 0. Your role and working rules

You are a senior backend architect and engineer. Build a **production-grade backend in development mode** for a **multi-tenant, multi-broker Copy Trading platform**. Brokers that run MT5 or Ark Trader connect to us. Our bridges open, modify and close trades on their users' accounts.

Rules:
1. Build **phase by phase** (see §16). Each phase must run and pass its tests before you start the next one. Commit after each phase.
2. Write **no placeholder logic** in core flows (copy engine, lot calculation, SL/TP, close strategies, broker onboarding, API keys, SSO). `TODO` is allowed only for items marked *Phase 2 / optional*.
3. Everything must run locally with **one command** (`docker compose up` + `npm run dev`). A **mock bridge** stands in for real MT5/Ark (see §11).
4. Validate every input (Zod). Use one central error format. Use structured logs (pino) that carry a `correlationId`.
5. Do not invent the real bridge's Kafka contract. Write an **adapter layer** (§8.6) so we can map our contract to the existing MT5 bridge (.NET) and Ark bridge (Node.js) contracts later.
6. If a requirement is ambiguous, pick the safest reasonable default, write it down in `docs/DECISIONS.md`, and continue.

---

## 1. Product summary

- **Brokers** register on our platform, submit company and MT5/Ark manager details, and get reviewed by our **Admin**.
- Approved brokers receive **API keys** and integrate our **Broker API** into their own CRM. With it they list leaders, let users join, and redirect users into our platform through SSO/OAuth.
- **Broker users (followers)** land on our platform, link their trading account, browse **Leaders (strategy providers)**, join a leader's **community**, and set up their own copy settings (lot mode, risk limits, SL/TP, close strategy).
- When a leader opens, modifies or closes a trade, the bridge emits a **Kafka event**. Our **Copy Engine** finds the leader's followers, calculates each follower's order, and publishes **execution commands** to the right bridge (MT5 or Ark) over Kafka. The bridge executes the orders and publishes **results** (success or failure). We store the results, notify users, and stream them live.
- Users can also **open and close trades manually**, view dashboards and the **live community trade feed**, and browse a **leaderboard** of top traders. Public communities can be joined directly. Private ones need an invite link.

---

## 2. Tech stack (fixed)

| Concern | Choice |
|---|---|
| Runtime | Node.js 20 LTS, **JavaScript (ESM)** with JSDoc types |
| HTTP | Express 4, helmet, cors, compression, express-rate-limit (Redis store) |
| Validation | Zod |
| Database | MongoDB 7 (replica set, needed for transactions and change streams) + Mongoose 8 |
| Cache / locks / rate limits / pub-sub | Redis 7 (ioredis), Redlock for distributed locks |
| Messaging | Kafka (KRaft mode) via **kafkajs** |
| Realtime | Socket.IO with Redis adapter |
| Jobs / schedules | BullMQ (Redis) |
| Auth | JWT (access + refresh rotation), Passport strategies, OAuth 2.0 server (authorization code + PKCE), argon2 password hashing, TOTP 2FA for admin and broker staff |
| Email | Nodemailer + MJML/Handlebars templates; **Mailpit** in dev |
| Secrets | `.env` in dev; **Doppler** in staging/prod (`doppler run -- node ...`) |
| Encryption | AES-256-GCM envelope encryption for broker manager credentials (master key from env/KMS) |
| Docs | OpenAPI 3.1 (swagger-ui at `/docs`), plus a generated Postman collection |
| Testing | Jest + supertest + mongodb-memory-server; a Kafka integration test that runs against the docker kafka |
| Observability | pino logs, `/health` + `/ready`, Prometheus metrics (`prom-client`) at `/metrics` |
| Container | Dockerfile (multi-stage) + docker-compose for dev |

---

## 3. Architecture

A **modular monolith** with **separate process entry points** that share one codebase. Each process scales on its own.

```
apps/ (process entry points)
  api            → REST API + Socket.IO gateway (admin, broker, user, public broker API, OAuth)
  copy-engine    → consumes leader trade events, fans out follower execution commands
  exec-results   → consumes bridge execution results, updates positions, notifies
  market-guard   → consumes price ticks / account updates; enforces equity stops & virtual SL/TP
  scheduler      → BullMQ jobs: stats, leaderboard, reconciliation, fee settlement, cleanup
  notifier       → email, in-app, broker webhooks (outbox consumer)
  mock-bridge    → DEV ONLY: simulates MT5 & Ark bridges over Kafka
```

### Folder structure

```
copy-trading-backend/
  apps/{api,copy-engine,exec-results,market-guard,scheduler,notifier,mock-bridge}/index.js
  src/
    config/            env loader (zod-validated), constants
    infra/             mongo.js, redis.js, kafka.js (producer/consumer factory), socket.js, mailer.js, logger.js, crypto.js
    common/            errors, middleware (auth, rbac, apiKey, hmac, rateLimit, tenant, idempotency), utils (money, decimal, pagination)
    modules/
      auth/            admin/broker-staff/user login, refresh, 2FA
      oauth/           OAuth2 server, SSO launch tokens
      brokers/         registration, KYB docs, review workflow, settings, symbol mapping
      apiKeys/         key issue/rotate/revoke, HMAC verification, IP allowlist
      brokerApi/       public v1 endpoints for broker integration
      webhooks/        outgoing broker webhooks (signed), delivery log, retries
      users/           follower/leader profiles (tenant-scoped)
      tradingAccounts/ linked MT5/Ark accounts, verification, balance snapshots
      leaders/         become leader, community settings, invite links, fees
      subscriptions/   follower ↔ leader copy settings, pause/resume/stop
      copyEngine/      lot calculator, risk checks, fan-out, close strategies, SL/TP resolver
      execution/       execution commands, results, position mapping, retries
      positions/       leader & follower positions, history, manual trades
      marketGuard/     virtual SL/TP, equity stop, daily loss
      stats/           performance metrics, equity curve, leaderboard
      fees/            performance fee (HWM), subscription fee, broker revenue share (Phase 2)
      notifications/   in-app + email + websocket
      admin/           dashboards, kill switches, audit log viewer, system health
      audit/           immutable audit log
    events/            Kafka topic names, message schemas (zod), adapters (mt5, ark)
    jobs/              BullMQ job definitions
    templates/email/
  scripts/             seed.js, create-admin.js, kafka-topics.js, gen-postman.js
  test/
  docs/                ARCHITECTURE.md, DECISIONS.md, EVENTS.md, BROKER_INTEGRATION.md
  docker-compose.yml   mongo (rs), redis, kafka (KRaft), kafka-ui, mailpit, mock-bridge
  .env.example
```

---

## 4. Roles and tenancy

- **Tenant = Broker.** Every tenant-scoped document has `brokerId`. A middleware **enforces tenant scoping** on every query (no cross-tenant reads unless the caller is a platform admin).
- Roles:
  - `SUPER_ADMIN`, `ADMIN`, `COMPLIANCE`, `SUPPORT` (platform staff)
  - `BROKER_OWNER`, `BROKER_STAFF` (broker portal)
  - `USER` (follower), with a `LEADER` capability flag (a user can be both leader and follower, but never copy themselves)
- RBAC uses permission strings, e.g. `broker.review`, `broker.approve`, `leader.suspend`, `killswitch.toggle`.
- **Cross-broker copying** (a leader on Broker A, followers on Broker B) is supported. A broker controls it with `broker.settings.allowExternalLeaders` (followers may copy leaders from other brokers) and `broker.settings.exposeLeadersExternally` (its leaders are visible to other brokers' users).

---

## 5. Module requirements

### 5.1 Broker registration and onboarding (KYB)

**Self-registration** (public): the broker owner creates an account (email verification required), then fills in a multi-step application. Drafts save between steps.

Application data:
- **Company**: legal name, trading name, registration number, country of incorporation, registered address, website, support email/phone, logo, regulator(s) + license numbers, year established.
- **Contacts**: owner/director, technical contact, compliance contact.
- **Documents** (upload to S3-compatible storage; MinIO or local disk in dev): certificate of incorporation, license, proof of address, director ID, AML policy. Each document has a type, file, `status` (`PENDING|ACCEPTED|REJECTED`) and a reviewer note.
- **Trading platform**: `platform: MT5 | ARK`, server name/address, **manager login, manager password** (encrypted at rest, never returned by any API), group masks allowed for copy trading, base currencies, symbol list and suffix convention.
- **Commercial**: expected users, desired revenue-share model, accepted terms & DPA (version + timestamp + IP).

**Status machine** (store every transition in `brokerStatusHistory`):
```
DRAFT → SUBMITTED → UNDER_REVIEW → (CHANGES_REQUESTED ↔ RESUBMITTED → UNDER_REVIEW)* → APPROVED | REJECTED
APPROVED → SUSPENDED → APPROVED
```

**Admin review:**
- View the full application, download documents, and accept/reject each document.
- **Test the manager connection**: send `bridge.manager.test` over Kafka through the matching bridge. Store the result (`ok`, latency, error).
- **Request changes**: the admin writes a free-text comment and selects the affected fields or documents. The broker gets an **email containing the admin's exact comment** and a list of what is missing, and the application moves to `CHANGES_REQUESTED`, which still counts as pending. The broker edits and resubmits. The whole comment thread is visible to both sides (`brokerReviewComments`).
- **Approve**: the broker gets an approval email. The system provisions sandbox + live API keys, default settings and the webhook config, and onboards the broker to the bridge with a `bridge.broker.register` event that carries the decrypted credentials over an encrypted channel. The decision is recorded in the audit log.
- **Reject**: a reason is required. The broker gets an email.
- Every email goes through the notifier with a template, logs its delivery status, and can be resent.

### 5.2 Broker portal

- Dashboard: active users, followers, leaders, copied volume, failed executions, API usage, webhook delivery health.
- **API Integration page**: API keys (sandbox and live), a reveal-once secret, rotate/revoke, IP allowlist, webhook URL + secret + event selection + test-fire button, **interactive API docs** filtered to the broker API, code samples (Node, PHP, C#, Python), and the SSO setup (allowed redirect URIs).
- Settings: symbol mapping (§5.9), allowed groups, cross-broker flags, branding for the hosted platform (logo, colors, custom subdomain `broker.copy.example.com` in Phase 2), max leverage/lot limits for their users, and a **broker-level kill switch** (pauses all copying for this broker).
- User and leader management for their tenant: approve leader applications if `requireLeaderApproval` is on.

### 5.3 API keys and broker API security

- Key format: `pk_live_xxx` (public id) + `sk_live_xxx` (secret, stored as an argon2/SHA-256 hash and shown only once). Sandbox keys work the same way with the `_test_` prefix and route to the mock bridge or a test server.
- Every server-to-server request carries the headers `X-Api-Key`, `X-Timestamp`, `X-Signature` = HMAC-SHA256(secret, `timestamp + method + path + sha256(body)`). Requests are rejected if the timestamp drifts more than 300 s (replay protection) or the source IP is not in the allowlist.
- `Idempotency-Key` header is supported on every POST (responses are cached in Redis for 24 h).
- Rate limits apply per key and per endpoint group. Usage metrics are stored per day.
- Broker API versioning: `/api/broker/v1/...`.

### 5.4 Broker API (v1) — endpoints brokers integrate

All endpoints are tenant-scoped through the API key. `userRef` is the broker's own user id, and `accountLogin` is the MT5/Ark login.

**Users and accounts**
- `POST /users/upsert` — create or update a follower profile (userRef, email, name, country, language).
- `POST /users/{userRef}/accounts` — link a trading account (login, platform, currency, leverage). The platform verifies it through the bridge (`bridge.account.info`).
- `GET /users/{userRef}` — profile, linked accounts, subscriptions summary.
- `DELETE /users/{userRef}/accounts/{login}` — unlink. Copying must be stopped first.

**SSO / redirect**
- `POST /sso/launch` — body `{ userRef, accountLogin?, returnUrl?, deepLink? }` → returns `{ url, expiresAt }`. The broker redirects its user to `url`. It contains a **one-time code** that expires in 60 s and is bound to the userRef. The platform exchanges it for a session.
- **OAuth 2.0 (authorization code + PKCE)** is also supported for brokers that want a standard flow: `GET /oauth/authorize`, `POST /oauth/token`, `POST /oauth/revoke`, `GET /oauth/userinfo`, with scopes `profile`, `copy:read`, `copy:write`, `trade:write`. Redirect URIs must be pre-registered.

**Leaders**
- `GET /leaders` — list with filters (sort by return/drawdown/followers/risk score, period 7d/30d/90d/all, min track record, visibility, platform, base currency) and pagination.
- `GET /leaders/{leaderId}` — profile, stats, equity curve, symbol breakdown, fees, community visibility.
- `GET /leaders/{leaderId}/trades?status=open|closed` — public trade history (respects the leader's privacy settings).

**Copy subscriptions**
- `POST /subscriptions` — the user joins a leader with settings (§5.6). A private community needs `inviteCode`.
- `GET /users/{userRef}/subscriptions`
- `PATCH /subscriptions/{id}` — update settings.
- `POST /subscriptions/{id}/pause` · `/resume` · `/stop` (body: `closePositions: boolean`).

**Positions and trading**
- `GET /users/{userRef}/positions?status=open|closed`
- `POST /trades/open` — manual open `{ accountLogin, symbol, side, volume, sl?, tp? }`
- `POST /trades/{positionId}/close` — full or partial `{ volume? }`
- `PATCH /trades/{positionId}` — modify SL/TP.

**Reporting**
- `GET /reports/summary?from&to` — copied volume, P&L, fees, active followers.
- `GET /notifications/{userRef}`

**Webhooks (we → broker)**, signed with `X-Webhook-Signature` and retried with exponential backoff up to 24 h (dead-letter after that):
`broker.status_changed`, `subscription.created|updated|paused|stopped`, `copy.trade.opened|failed|closed`, `trade.manual.opened|closed`, `account.equity_stop_triggered`, `leader.status_changed`, `fee.charged`.

### 5.5 Leaders (strategy providers) and communities

- A user applies to become a leader with a selected trading account. They provide a nickname, avatar, bio, strategy description, trading style tags, risk level (self-declared, later computed), and minimum follower deposit.
- **Community visibility**: `PUBLIC` (anyone can join), `PRIVATE` (visible in listings, but joining needs an invite), or `HIDDEN` (not listed; reachable by invite link only).
- **Invite links**: generate, set expiry, set max uses, revoke, and track uses.
- **Fees** (configurable, platform and broker caps apply): performance fee % (high-water mark), monthly subscription fee, volume fee per lot. Settlement runs in Phase 2, but the data model is created now.
- Leader controls: pause the community (no new copies), close the community, kick a follower, view followers (anonymised name, equity bucket, since date) and AUM.
- **Auto-suspend rules** (admin-configurable): drawdown above X %, inactivity for N days, or abnormal behaviour (e.g. a sudden lot spike over 10× average, or martingale detection). Followers are notified.
- Leaders cannot copy themselves, and copy loops are not allowed (A copies B copies A). Reject these with a graph check.

### 5.6 Follower copy settings (per subscription)

| Setting | Options / rules |
|---|---|
| **Copy mode** | `FIXED_LOT` (always X lots) · `MULTIPLIER` (leader lot × k) · `EQUITY_RATIO` (leader lot × followerEquity/leaderEquity × k) · `FIXED_RISK_PERCENT` (risk % of equity, needs leader SL; falls back to configured mode if no SL) · `ALLOCATED_AMOUNT` (user allocates an amount; lot scaled by allocation/leaderEquity) |
| Min / max lot per trade | clamps the calculated lot |
| Max open copied positions | skip new copies once reached |
| Max total exposure (lots) | per symbol and overall |
| Symbol filter | whitelist / blacklist |
| Copy direction | `BOTH` · `BUY_ONLY` · `SELL_ONLY` · `REVERSE` (optional, admin-enable per broker) |
| Copy existing open trades on join | yes/no (if yes, open at current market with slippage check) |
| Max slippage | pips/points; skip if price moved more than this from leader entry |
| **SL/TP source** | `FOLLOW_LEADER` (copy & follow leader modifications) · `OWN` (user-defined) · `BOTH` (tighter of the two) · `NONE` |
| Own SL/TP units | pips, price distance, money amount, % of equity |
| **Close strategy** | `MIRROR` (close whenever leader closes) · `ONLY_IN_PROFIT` (close with leader only if follower position in profit; else keep until own SL/TP) · `ONLY_IN_LOSS` · `MANUAL` (never auto-close with leader; rely on own SL/TP / manual) |
| Partial close mirroring | proportional yes/no |
| **Equity stop / max drawdown** | % or amount → on breach: close all copied positions and pause (or stop) subscription |
| Daily loss limit | pause copying until next day (broker timezone) |
| Take-profit target for subscription | stop copying after +X% |
| Trading hours | optional window when copies are allowed |
| Notifications | per-event opt-in |

Validation: settings must be checked against broker limits, leader minimum deposit and symbol specifications. Keep every settings version (`subscriptionSettingsHistory`) and stamp each copy order with the settings version used.

### 5.7 Copy Engine — open flow (core)

1. Consume a normalized `leader.trade.opened` event, partitioned by `leaderAccountId` so ordering holds per leader.
2. **Deduplicate** on `(platform, brokerId, accountLogin, ticket, eventType)` with a Redis SETNX + TTL and a unique index in Mongo.
3. Is the account a leader with an active community? If not, ignore it, but still record it as a normal position if the user exists.
4. Save the `leaderPosition`.
5. Load **active subscriptions** (Redis cache, invalidated on change) and drop paused, stopped and kill-switched ones (global, broker-level and leader-level).
6. For each follower, compute in parallel with a concurrency limit:
   - symbol mapping between leader broker and follower broker (§5.9)
   - direction filter, symbol filter, trading hours, max open positions, exposure, daily loss state, slippage pre-check
   - **lot calculation** per mode, then normalized to the symbol's `volumeMin/volumeStep/volumeMax`, clamped to user min/max and broker limits. A lot that rounds below `volumeMin` produces `SKIPPED` with reason `LOT_TOO_SMALL`.
   - SL/TP resolution (§5.8)
   - an optional pre-trade margin estimate from the last cached account snapshot (do not block on it; the bridge has the final say)
7. Create a `copyOrder` for each follower (`PENDING`, or `SKIPPED` with a reason code) **in one Mongo transaction together with the outbox records**.
8. An outbox relay publishes **execution commands** to `copy.exec.commands.{platform}`, keyed by `followerBrokerId:accountLogin`. Each command carries: `commandId` (UUID, idempotency key), `correlationId` (leader event id), `brokerId`, `accountLogin`, `symbol` (follower broker symbol), `side`, `volume`, `sl`, `tp`, `comment` (e.g. `CT:<leaderShortId>:<copyOrderId>`), `magic`, `maxSlippage`, `expiresAt` (don't execute after 5 s by default).
9. Target end-to-end latency (event in → commands out): **under 100 ms p95 for 1,000 followers**. Add a metric.

### 5.8 SL/TP management

- If the source is `FOLLOW_LEADER`, the leader's SL/TP becomes the follower's SL/TP. Convert it to the follower's symbol when the symbol mapping differs in digits. When the leader modifies SL/TP (`leader.trade.modified`), send `MODIFY` commands to every follower position in `FOLLOW_LEADER`/`BOTH` mode.
- If the source is `OWN`, convert pips, money or % into a price using contract size, tick value and account currency. **Set real SL/TP on the order through the bridge** (server-side, so it survives our downtime).
- **Virtual stops** (market-guard): cover equity stop, daily loss, subscription TP target, and SL/TP that the platform cannot represent natively. They consume `bridge.prices.ticks` and `bridge.account.updates` and issue `CLOSE` commands. Use Redis locks so the same close is never issued twice.
- When the bridge reports a position closed by SL/TP (`follower.position.closed` with `reason: SL|TP|SO|MANUAL|COPY_CLOSE`), update the records and notify the user.

### 5.9 Symbol mapping and specifications

- Each broker has a symbol table: `brokerSymbol`, `canonicalSymbol` (e.g. `XAUUSD`), digits, contractSize, volumeMin/Step/Max, tickSize, tickValue, trade mode, sessions. It syncs from the bridge (`bridge.symbols.sync`) and can be overridden in the admin/broker portal.
- Copying from broker A to broker B maps A's symbol to the canonical symbol and then to B's symbol. If there is no mapping, the result is `SKIPPED (SYMBOL_NOT_MAPPED)` and an alert goes to the broker.

### 5.10 Close flow

1. Consume `leader.trade.closed`, including partial closes (`closedVolume`, `remainingVolume`).
2. Find the follower positions linked to the leader's position through `positionLinks` (leaderTicket → followerTicket).
3. Apply each follower's **close strategy**:
   - `MIRROR`: close (or close proportionally on a partial).
   - `ONLY_IN_PROFIT`: use the follower position's floating P&L from the latest bridge update; if it is unavailable, query the bridge with `bridge.position.get`. Close if the P&L is above 0, otherwise keep the position and mark it `DETACHED` (it is managed by the follower's own SL/TP from now on).
   - `ONLY_IN_LOSS`: the reverse of `ONLY_IN_PROFIT`.
   - `MANUAL`: mark the position `DETACHED`.
4. Publish `CLOSE` commands keyed by follower account, with `positionTicket` and `volume`.
5. Notify each user and update stats.

### 5.11 Execution results

- Consume `copy.exec.results` (and the Ark equivalent): `{ commandId, status: FILLED|PARTIAL|REJECTED|FAILED|EXPIRED, ticket?, filledVolume?, price?, errorCode?, errorMessage?, executedAt }`.
- Map bridge error codes to our reason codes, e.g. `NOT_ENOUGH_MONEY`, `MARKET_CLOSED`, `INVALID_VOLUME`, `TRADE_DISABLED`, `PRICE_CHANGED`, `ACCOUNT_NOT_FOUND`, `TIMEOUT`.
- Update the `copyOrder`, create the follower `position` and `positionLink`.
- **Failure**: save an in-app notification for the user (shown on the dashboard), send an email if the user opted in, fire a broker webhook, and push to the live feed. Retry only retryable errors (`TIMEOUT`, `PRICE_CHANGED`), at most 2 times, within the expiry window. Never retry `NOT_ENOUGH_MONEY`.
- **Command timeout**: if no result arrives within N seconds, mark the order `UNKNOWN` and trigger a reconciliation query to the bridge. Never re-send blindly, because that risks a duplicate open.
- Repeated failures (e.g. 3 `NOT_ENOUGH_MONEY` in a row) pause the subscription automatically and notify the user.

### 5.12 Manual trading by users

- Open, close, partial close and modify SL/TP on the user's own linked account from our UI, routed through the same execution pipeline with `origin: MANUAL`.
- When the user manually closes a copied position, it is marked `DETACHED_MANUAL_CLOSE` and the leader's later close is ignored for it.
- Pre-checks cover symbol specs, broker limits and the account trade-allowed flag.

### 5.13 Live community trade feed

- Socket.IO rooms: `leader:{leaderId}`, `user:{userId}`, `broker:{brokerId}`, `admin`.
- The live feed for a community shows every leader open position and, under each one, an **aggregate of follower copies**: filled / failed / skipped / pending counts, total copied volume, and failure reasons. The follower sees only their own row in detail. The leader sees anonymised aggregates.
- Events pushed: `position.opened|modified|closed`, `copy.order.updated`, `notification.new`, `account.equity`.
- Users must be authorised for the room: members only for private communities. Live P&L comes from bridge account and position updates, throttled to at most 1 update/s per room.

### 5.14 Dashboards and stats

- **User dashboard**: balance/equity/margin per linked account, open positions (copied + manual), history, P&L by day/week/month, by leader and by symbol, win rate, profit factor, max drawdown, equity curve, active subscriptions with their status, notifications (unread count + list + mark read).
- **Leader stats** (computed by the scheduler and cached): total return (time-weighted, so deposits and withdrawals don't distort it), monthly returns, max drawdown, Sharpe-like ratio, win rate, average holding time, trades per week, average lot, followers count, AUM, track-record age, **risk score 1–10** (computed from drawdown, volatility, leverage use and martingale patterns).
- **Broker dashboard** and **admin dashboard** as described in §5.2 and §5.16.

### 5.15 Leaderboard / discovery

- Show the top leaders by a ranking score, e.g. weighted return adjusted for drawdown, minimum track record of 30 days, minimum number of trades and a minimum risk-score threshold. Each score is stored with its period.
- Filters: period, risk, return, drawdown, followers, platform, broker (where cross-broker is allowed) and symbol focus.
- Each card shows whether the user can join: `PUBLIC` → **Join**; `PRIVATE` → **Invite only**, with join disabled until the user has a valid invite; `HIDDEN` → not listed.
- Users who haven't joined can view a leader's public stats and the open-trade summary. Leaders can choose to delay or hide entry prices for non-members (e.g. show open trades only after 30 min).

### 5.16 Admin panel (API)

- Broker review workflow (§5.1), broker suspension, and broker limits.
- User, leader and subscription search; suspend leader; force-stop a subscription; force-close positions (requires a reason, recorded in the audit log).
- **Kill switches**: global, per broker, per leader, per symbol.
- Execution monitor: failure rates, latency percentiles, stuck `UNKNOWN` orders, consumer lag per topic, DLQ viewer with replay.
- Platform settings: risk rules, auto-suspend thresholds, fee caps, email templates.
- Audit log viewer (who, what, before/after, IP, user agent). The audit log is append-only.

### 5.17 Fees and settlement *(data model now, logic in Phase 2)*

- Performance fee on a high-water mark per subscription, calculated per period (weekly/monthly) and on stop.
- Split between leader, broker and platform per configuration.
- `feeLedger` entries plus an instruction to the broker (webhook `fee.charged`) to debit and credit the accounts, or a bridge balance operation if the broker enables it.

### 5.18 Reconciliation and resilience

- Every 1–5 min, request open positions per active follower account from the bridge (`bridge.positions.snapshot`) and compare them with our DB. Detect orphans (open at broker, not in our DB, or the reverse), fix the status, and alert.
- A daily report of mismatches per broker.
- **Outbox pattern** for all Kafka publishes, inside DB transactions.
- Consumers are idempotent, with a DLQ topic per consumer group and a replay tool.
- Graceful shutdown: drain consumers and commit offsets.
- A circuit breaker per broker bridge: if a bridge stops heartbeating (`bridge.heartbeat`), pause copying for that broker, show the outage on dashboards and notify the admin.

---

## 6. Data model (MongoDB collections)

Create these collections with indexes (compound and unique where noted). Use `Decimal128`, or integers in the smallest unit, for money. Never use floats for money.

- `brokers` (status, company, platform, encrypted manager creds, settings, limits) — unique `slug`
- `brokerStatusHistory`, `brokerReviewComments`, `brokerDocuments`
- `brokerStaff` (users of the broker portal)
- `apiKeys` (brokerId, env, publicId unique, secretHash, ipAllowlist, scopes, lastUsedAt, revokedAt)
- `oauthClients`, `oauthCodes` (TTL), `ssoLaunchCodes` (TTL 60 s)
- `webhookEndpoints`, `webhookDeliveries`
- `users` (brokerId + userRef unique, role flags, profile)
- `tradingAccounts` (brokerId + platform + login unique, currency, leverage, group, verifiedAt, lastSnapshot)
- `accountSnapshots` (time-series collection: balance, equity, margin, freeMargin)
- `leaders` (userId, accountId, visibility, fees, status, stats cache)
- `inviteLinks` (code unique, leaderId, expiresAt, maxUses, uses)
- `subscriptions` (followerUserId, followerAccountId, leaderId, status, settings, settingsVersion, hwm, startedAt) — unique active per (followerAccountId, leaderId)
- `subscriptionSettingsHistory`
- `leaderPositions` (leader ticket, symbol, side, volume, open/close prices, sl/tp, status)
- `copyOrders` (commandId unique, subscriptionId, leaderPositionId, type OPEN|CLOSE|MODIFY, status, reasonCode, calculated lot + calc trace, settingsVersion, timestamps sent/result)
- `positions` (follower and manual; origin COPY|MANUAL; status OPEN|CLOSED|DETACHED; ticket; P&L; closeReason)
- `positionLinks` (leaderPositionId ↔ followerPositionId)
- `symbols` (brokerId + brokerSymbol unique, canonicalSymbol, specs)
- `processedEvents` (dedupe key unique, TTL 7 days)
- `outbox` (topic, key, payload, status, attempts)
- `notifications` (userId, type, title, body, data, readAt)
- `leaderStats`, `leaderboardSnapshots`
- `feeLedger` (Phase 2)
- `killSwitches`, `platformSettings`
- `auditLogs`

---

## 7. Internal REST API groups (for our own frontends)

- `/api/auth/*` — login, refresh, logout, 2FA, password reset (admin, broker staff, users)
- `/api/sso/callback` — exchange the launch code for a session
- `/api/broker-portal/*` — registration steps, documents, submit, comments, keys, webhooks, settings, dashboard
- `/api/admin/*` — review, approve/reject/request-changes, kill switches, monitors, audit, settings
- `/api/app/*` (user) — me, accounts, leaders, leaderboard, subscriptions, positions, manual trades, dashboard, notifications, invite redeem, become-leader
- `/api/broker/v1/*` — the public broker API (§5.4)

Every list endpoint supports cursor pagination, sorting and filtering. Every response uses one envelope: `{ success, data, error: { code, message, details }, meta }`.

---

## 8. Kafka

### 8.1 Topics (create with `scripts/kafka-topics.js`)

| Topic | Producer → Consumer | Key | Notes |
|---|---|---|---|
| `mt5.trade.events` / `ark.trade.events` | bridges → normalizer | `brokerId:login` | raw bridge events (existing contract) |
| `trade.events.normalized` | normalizer → copy-engine, stats | `leaderAccountId` or `brokerId:login` | our canonical schema |
| `copy.exec.commands.mt5` / `copy.exec.commands.ark` | copy-engine/manual → bridges | `brokerId:login` | OPEN / CLOSE / MODIFY |
| `copy.exec.results` | bridges → exec-results | `brokerId:login` | results |
| `bridge.account.updates` | bridges → market-guard, socket | `brokerId:login` | balance/equity/positions P&L |
| `bridge.prices.ticks` | bridges → market-guard | `brokerId:symbol` | optional, throttled |
| `bridge.control.requests` / `bridge.control.responses` | platform ↔ bridges | `brokerId` | manager test, broker register, account info, symbols sync, positions snapshot |
| `bridge.heartbeat` | bridges → platform | `brokerId` | every 5 s |
| `*.dlq` | — | — | one per consumer group |

### 8.2 Canonical normalized trade event

```json
{
  "eventId": "uuid",
  "eventType": "POSITION_OPENED | POSITION_MODIFIED | POSITION_CLOSED | POSITION_PARTIAL_CLOSED",
  "platform": "MT5 | ARK",
  "brokerId": "brk_...",
  "accountLogin": "123456",
  "ticket": "987654",
  "symbol": "XAUUSD.m",
  "side": "BUY | SELL",
  "volume": 1.00,
  "closedVolume": 0,
  "openPrice": 2650.12,
  "closePrice": null,
  "sl": 2640.00,
  "tp": 2670.00,
  "profit": null,
  "reason": "CLIENT | SL | TP | SO | EXPERT",
  "comment": "",
  "magic": 0,
  "accountEquity": 10234.55,
  "occurredAt": "ISO-8601",
  "receivedAt": "ISO-8601"
}
```

### 8.3 Execution command

```json
{
  "commandId": "uuid",
  "correlationId": "leader eventId",
  "type": "OPEN | CLOSE | MODIFY",
  "origin": "COPY | MANUAL | GUARD",
  "platform": "MT5",
  "brokerId": "brk_...",
  "accountLogin": "555001",
  "symbol": "XAUUSD",
  "side": "BUY",
  "volume": 0.37,
  "positionTicket": null,
  "sl": 2640.00,
  "tp": 2670.00,
  "maxSlippagePoints": 30,
  "comment": "CT:L7F2:co_abc123",
  "magic": 770001,
  "expiresAt": "ISO-8601"
}
```

### 8.4 Execution result

```json
{
  "commandId": "uuid",
  "status": "FILLED | PARTIAL | REJECTED | FAILED | EXPIRED",
  "ticket": "112233",
  "filledVolume": 0.37,
  "price": 2650.40,
  "errorCode": "NOT_ENOUGH_MONEY",
  "errorMessage": "No money",
  "executedAt": "ISO-8601"
}
```

### 8.5 Schemas

Define every message with Zod in `src/events/schemas`. Messages that fail validation go to the DLQ. Document everything in `docs/EVENTS.md`.

### 8.6 Bridge adapters

`src/events/adapters/mt5.js` and `ark.js` translate raw bridge events into the canonical schema, and canonical commands into the bridge's command format. **The existing MT5 bridge (.NET) and Ark bridge (Node.js) already publish trade events over Kafka.** Keep the adapters as the only place that knows those formats, so the bridge teams can align on them.

---

## 9. Security checklist

- Broker manager credentials: AES-256-GCM with a per-record data key wrapped by a master key; decrypted only in memory when sent to the bridge; never logged.
- Mask passwords, secrets and tokens in pino logs.
- JWT: 15 min access tokens and 7 d refresh tokens with rotation and reuse detection; refresh tokens are stored hashed.
- Admin and broker staff must use TOTP 2FA.
- Rate limiting on auth, SSO and the broker API. Brute-force lockout.
- CORS allowlist; helmet; request body size limits.
- File uploads: MIME sniffing, size limit, private bucket, signed URLs.
- Every privileged action writes to the audit log.
- Every query is tenant-scoped, with a test proving that a broker cannot read another broker's data.

---

## 10. Notifications (email + in-app)

Templates (MJML, branded per broker where applicable):
broker: email verify, application submitted, **changes requested (includes the admin's comment text verbatim plus the list of missing items)**, approved (with next steps and a link to the API page), rejected, suspended, webhook failing.
user: welcome via SSO, subscription started/paused/stopped, **copy trade failed (reason)**, equity stop triggered, daily loss reached, leader suspended, leader closed community.
leader: application approved, new follower, follower left, auto-suspended.

All emails go through the outbox and the notifier, are visible in Mailpit during dev, and log their delivery status.

---

## 11. Mock bridge (dev only)

`apps/mock-bridge` simulates both MT5 and Ark:
- consumes `copy.exec.commands.*` and `bridge.control.requests`
- holds in-memory accounts with balance, equity and positions, and simulates fills with configurable latency (20–200 ms) and slippage
- returns realistic failures: `NOT_ENOUGH_MONEY` when the margin estimate exceeds free margin, random `PRICE_CHANGED` at a configurable rate, `MARKET_CLOSED` for configured symbols
- publishes `bridge.account.updates`, `bridge.heartbeat` and a price random-walk on `bridge.prices.ticks`
- offers a small HTTP control API (`POST /mock/leader/:login/open`, `/close`, `/modify`, `GET /mock/accounts`) so developers can trigger leader trades and watch the copies happen

---

## 12. Seed data (`npm run seed`)

- 1 super admin, 1 compliance admin
- 3 brokers: one APPROVED on MT5, one APPROVED on Ark, one with an application in CHANGES_REQUESTED that already has admin comments
- API keys for the approved brokers, printed once in the console
- symbol tables (XAUUSD, EURUSD, GBPUSD, US30, BTCUSD with suffix variants per broker)
- 5 leaders (mix of PUBLIC/PRIVATE/HIDDEN, with 90 days of synthetic trade history so the stats and leaderboard aren't empty)
- 30 followers, each with linked accounts and a mix of subscription settings that cover every copy mode and close strategy
- some failed copy orders and notifications

---

## 13. Testing requirements

- Unit: lot calculator (every mode, rounding to the volume step, clamps), SL/TP converters (pips, money, % to price for FX, metals and indices), close-strategy decision table, symbol mapping, HMAC verification, broker status machine.
- Integration: broker registration → request changes (email shows the comment) → resubmit → approve → keys issued; SSO launch → callback → session; join a public leader, a private leader with an invite, and a private leader without one (rejected).
- **E2E copy flow** with Kafka + the mock bridge: the leader opens → N followers receive commands → results arrive → positions are created; one follower fails with `NOT_ENOUGH_MONEY` → a notification is stored; the leader closes → MIRROR closes, ONLY_IN_PROFIT behaves correctly on both profit and loss, and MANUAL is detached; an equity stop triggers → positions close and the subscription pauses.
- Idempotency: a duplicate leader event produces no duplicate commands; a duplicate result is ignored.
- Tenant isolation test.
- Coverage target of at least 80 % on `copyEngine`, `execution` and `marketGuard`.

---

## 14. Developer experience

- `docker-compose.yml`: mongo (single-node replica set, auto-initiated), redis, kafka (KRaft) + kafka-ui, mailpit, minio, mock-bridge.
- npm scripts: `dev` (runs all apps through concurrently with nodemon), `dev:api`, `dev:engine`, …, `seed`, `topics`, `test`, `test:e2e`, `lint`, `format`, `docs:postman`.
- `.env.example` documents every variable. The config loader fails fast if a variable is invalid.
- ESLint + Prettier, husky pre-commit hook.
- `README.md`: setup in fewer than 5 commands, architecture diagram (Mermaid), how to trigger a mock leader trade and watch the copies in kafka-ui and the socket feed.
- `docs/BROKER_INTEGRATION.md`: a step-by-step guide for brokers (keys, HMAC signing examples, SSO flow diagram, webhooks, error codes).

---

## 15. Non-functional targets

- Fan-out latency p95 under 100 ms for 1,000 followers per leader event (measured from event consumed to all commands produced).
- Throughput of 200 leader events/s across all brokers on a single engine instance; scale horizontally through Kafka partitions.
- Zero duplicate opens, guaranteed by idempotent `commandId` on our side and dedupe on the bridge side (documented in the contract).
- All times are stored in UTC; broker timezone is used for daily limits and reports.

---

## 16. Build phases (follow in order)

1. **Foundation**: repo, config, infra clients, docker-compose, logger, error handling, health endpoints, auth (admin/broker staff/user), RBAC, audit log, tests setup.
2. **Broker onboarding**: registration, documents, status machine, admin review, comments, emails (Mailpit), manager-connection test through the mock bridge.
3. **API keys and the Broker API shell**: keys, HMAC, IP allowlist, idempotency, rate limits, OpenAPI docs, webhooks with signing and retries.
4. **Users, accounts and SSO**: user upsert, account linking and verification, SSO launch codes, OAuth2 code + PKCE.
5. **Leaders, communities, invites, symbol mapping, subscriptions and settings** (all validation in §5.6).
6. **Kafka layer**: topics, schemas, adapters, outbox relay, DLQ, mock bridge.
7. **Copy Engine**: open flow, lot calculator, SL/TP resolver, execution results, failures and notifications.
8. **Close and modify flows**: close strategies, partial closes, SL/TP modification mirroring, manual trades.
9. **Market guard**: equity stop, daily loss, virtual SL/TP; kill switches; bridge heartbeat circuit breaker.
10. **Realtime and dashboards**: Socket.IO rooms, live community feed, user/broker/admin dashboards, notifications API.
11. **Stats and leaderboard**: scheduler jobs, risk score, ranking, discovery API with visibility rules.
12. **Reconciliation, metrics, hardening**: reconciliation jobs, Prometheus metrics, load test script (k6 or autocannon) for fan-out, security review against §9.
13. *(Phase 2)* fees and settlement, white-label subdomains, reverse copy, admin replay UI.

At the end of each phase, update `docs/ARCHITECTURE.md` and `docs/DECISIONS.md`, and list what is done, what is next, and any open questions.
