# Flow Design Prompt — Multi-Broker Copy Trading Platform

> Put this file next to `PROMPT.md` in the repo and tell Claude Code: **"Create the flow design for this architecture following FLOW_DESIGN_PROMPT.md."**

---

## 0. Your role and rules

You are a senior solution architect. Read **`PROMPT.md`** (the build prompt for the copy trading backend) fully first. It is the **single source of truth**. Your job is to produce a **complete flow design**: architecture diagrams, sequence diagrams, flowcharts, state machines, the Kafka topology and the data model, so the development team can build from it.

Rules:
1. Draw every diagram in **Mermaid**, so it renders on GitHub and in VS Code. One topic per file, under `docs/flows/`.
2. Use **exactly the same names** as PROMPT.md: process names (`api`, `copy-engine`, `exec-results`, `market-guard`, `scheduler`, `notifier`, `mock-bridge`), Kafka topics, collection names, statuses, reason codes and endpoint paths. Do not invent new names. If something is missing in PROMPT.md, add it to `docs/flows/OPEN_QUESTIONS.md` instead of guessing silently.
3. Every flow shows the **happy path and the failure paths**: validation errors, timeouts, insufficient balance, duplicates, bridge down, kill switch on.
4. Every diagram gets a short text section with **purpose**, **actors**, **steps** (numbered, matching the numbers in the diagram), **failure handling** and **related files/modules**.
5. Keep each diagram readable: about 25 nodes or 30 messages at most. Split big flows into overview + detail diagrams.
6. Use these consistent participant names in every sequence diagram:
   `Broker CRM`, `Broker User`, `Admin`, `Web App`, `API`, `MongoDB`, `Redis`, `Kafka`, `Normalizer`, `Copy Engine`, `Outbox Relay`, `MT5 Bridge`, `Ark Bridge`, `Exec Results`, `Market Guard`, `Notifier`, `Socket Gateway`, `Scheduler`.
7. Check that every Mermaid block renders: `npx -y @mermaid-js/mermaid-cli -i <file> -o /tmp/out.svg` (or extract each block and render it). Fix every syntax error before finishing.

---

## 1. Output structure

```
docs/flows/
  README.md                     index: list of all diagrams with one-line descriptions + reading order
  00-legend.md                  notation, colours, naming, status colour codes
  01-system-context.md
  02-containers-processes.md
  03-deployment.md
  04-kafka-topology.md
  05-data-model-erd.md
  10-broker-onboarding.md
  11-admin-review.md
  12-api-keys-hmac.md
  13-sso-oauth.md
  14-webhooks.md
  20-user-account-linking.md
  21-leader-community-invites.md
  22-join-leader-subscription.md
  30-copy-open-flow.md
  31-lot-calculation.md
  32-sltp-resolution.md
  33-copy-close-flow.md
  34-modify-and-partial-close.md
  35-execution-results-failures.md
  36-manual-trades.md
  40-market-guard.md
  41-kill-switch-circuit-breaker.md
  42-reconciliation.md
  43-outbox-idempotency-dlq.md
  50-realtime-live-feed.md
  51-dashboards-notifications.md
  52-stats-leaderboard.md
  60-state-machines.md
  OPEN_QUESTIONS.md
```

---

## 2. Diagrams to produce (content checklist)

### Architecture
- **01 System context** (`flowchart LR`): brokers' CRMs, broker users, admin, our platform, MT5 bridge, Ark bridge, MT5/Ark servers, email (Mailpit/SMTP), object storage, Doppler.
- **02 Containers / processes**: every app process, MongoDB, Redis, Kafka, Socket.IO, BullMQ, and which process talks to which, over which protocol (REST, Kafka topic, Redis pub/sub, WebSocket).
- **03 Deployment**: dev (docker-compose services and ports) and production (Ubuntu server(s) with Docker, Kafka, the Windows server running the MT5 bridge instances, the Ark bridge, nginx/certbot in front of the API).
- **04 Kafka topology**: every topic from PROMPT.md §8.1 with producer → topic → consumer group, the **message key**, partition strategy and DLQ topic. Add a table with topic, key, producer, consumer group, retention and ordering guarantee.
- **05 ERD** (`erDiagram`): every collection in PROMPT.md §6 with key fields, relations and unique indexes noted.

### Broker side
- **10 Broker onboarding**: sequence diagram for register → verify email → multi-step draft → upload documents → submit. Include the flowchart of form steps.
- **11 Admin review**: sequence diagram covering the review, the manager connection test through `bridge.control.requests`/`responses`, and the **request-changes loop** (admin comment → email with the exact comment text → broker edits → resubmit → review again), then approve (keys issued, `bridge.broker.register`, approval email) and reject.
- **12 API keys + HMAC**: flowchart of the request verification middleware (key lookup → revoked? → IP allowlist → timestamp drift → signature → rate limit → idempotency key → tenant context), with the error returned at each rejection.
- **13 SSO / OAuth**: two sequence diagrams, (a) `POST /sso/launch` → one-time code → redirect → `/api/sso/callback` → session, and (b) OAuth 2.0 authorization code + PKCE. Show expiry, single-use and redirect-URI checks.
- **14 Webhooks**: outbox → notifier → signed POST → retries with exponential backoff → dead-letter after 24 h → broker portal delivery log.

### User side
- **20 Account linking**: `users/upsert` + link account → `bridge.account.info` verification → verified / rejected.
- **21 Leader and community**: become-leader application → (optional broker approval) → visibility PUBLIC/PRIVATE/HIDDEN → invite link create/redeem/expire/max-uses → auto-suspend rules.
- **22 Join leader**: flowchart of every check (visibility, invite, self-copy, copy-loop graph check, min deposit, broker limits, cross-broker flags, settings validation), then a sequence diagram from the broker API and from the web app, including "copy existing open trades on join".

### Core copy engine (most important — be extra detailed)
- **30 Copy open flow**: an end-to-end sequence diagram from the leader opening a trade in MT5/Ark → bridge event → `mt5.trade.events` → Normalizer → `trade.events.normalized` → Copy Engine (dedupe in Redis + `processedEvents`, leader check, save `leaderPosition`, load subscriptions from cache, kill-switch check, per-follower calculation) → Mongo transaction (`copyOrders` + `outbox`) → Outbox Relay → `copy.exec.commands.{platform}` → bridge → `copy.exec.results` → Exec Results → `positions` + `positionLinks` → Notifier + Socket Gateway. Also add a flowchart of the per-follower decision pipeline, ending in each `SKIPPED` reason code.
- **31 Lot calculation**: flowchart for each copy mode (FIXED_LOT, MULTIPLIER, EQUITY_RATIO, FIXED_RISK_PERCENT with fallback, ALLOCATED_AMOUNT) → normalize to volumeMin/Step/Max → clamp to user and broker limits → `LOT_TOO_SMALL`. Add a **worked example table** with numbers (leader 1.00 lot on 10,000 equity; followers with different settings).
- **32 SL/TP resolution**: flowchart for FOLLOW_LEADER / OWN / BOTH (pick the tighter) / NONE, the unit conversion (pips, money, %, price), and native SL/TP on the order vs a virtual stop in Market Guard.
- **33 Copy close flow**: sequence diagram + a **decision table** for the close strategies MIRROR / ONLY_IN_PROFIT / ONLY_IN_LOSS / MANUAL, covering where floating P&L comes from (latest account update vs `bridge.position.get`), the `DETACHED` status, and what happens to followers whose position is already closed by SL/TP or manually.
- **34 Modify and partial close**: leader SL/TP modification mirroring, proportional partial close, and rounding of the partial volume to the step.
- **35 Execution results and failures**: flowchart for FILLED / PARTIAL / REJECTED / FAILED / EXPIRED / no response (timeout → `UNKNOWN` → reconciliation query, **never a blind resend**). Show the retryable vs non-retryable error table, the dashboard notification and email, the broker webhook, and auto-pause after repeated failures.
- **36 Manual trades**: user opens, closes, partially closes or modifies a trade from the web app → same pipeline with `origin: MANUAL`; the manual close of a copied position → `DETACHED_MANUAL_CLOSE`.

### Risk and resilience
- **40 Market Guard**: price ticks / account updates → equity stop, daily loss limit, subscription TP target, virtual SL/TP → Redis lock → CLOSE commands → pause or stop the subscription → notify.
- **41 Kill switch and circuit breaker**: the check order (global → broker → leader → symbol), the bridge heartbeat timeout → broker pause → recovery.
- **42 Reconciliation**: scheduler → `bridge.positions.snapshot` → compare → orphan cases (open at broker but missing here / here but missing at broker / volume mismatch) → automatic fix or alert.
- **43 Outbox, idempotency and DLQ**: write-in-transaction → relay → publish → mark sent; consumer dedupe; DLQ + replay tool; the three idempotency layers (event dedupe, `commandId`, bridge-side dedupe).

### Realtime and reporting
- **50 Live feed**: Socket.IO rooms (`leader:`, `user:`, `broker:`, `admin`), room authorisation (private communities), throttling, Redis adapter across API instances, and the aggregate of follower copy statuses per leader position.
- **51 Dashboards and notifications**: which data each dashboard (user / leader / broker / admin) reads, which values are cached and which are live, and the notification lifecycle (created → pushed → read).
- **52 Stats and leaderboard**: scheduler jobs → time-weighted return, drawdown, risk score → ranking → snapshot → discovery API with visibility rules (PUBLIC join / PRIVATE invite-only / HIDDEN not listed, delayed entry prices for non-members).

### State machines (`stateDiagram-v2`) — file 60
Draw one for each of: **broker application**, **subscription** (ACTIVE / PAUSED / STOPPED, including auto-pause reasons), **copyOrder** (PENDING / SENT / FILLED / PARTIAL / REJECTED / FAILED / EXPIRED / UNKNOWN / SKIPPED), **position** (OPEN / CLOSED / DETACHED / DETACHED_MANUAL_CLOSE), **leader** (PENDING / ACTIVE / PAUSED / SUSPENDED / CLOSED), **webhook delivery**. Each transition is labelled with the event or actor that causes it.

---

## 3. Extra deliverable — HTML viewer

Create `docs/flows/viewer.html`, a single self-contained page that loads Mermaid from `https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js` and shows all diagrams with a left sidebar (grouped as above), search, a light/dark toggle, zoom/pan on each diagram, and an export-to-SVG button. The diagrams are embedded in the page (no build step).

---

## 4. Finish

1. Render-check every diagram (rule 7).
2. Cross-check: every Kafka topic, collection, process, status and endpoint in PROMPT.md appears in at least one diagram. Put a coverage table in `docs/flows/README.md` (item → diagram file).
3. List anything unclear or contradictory in `OPEN_QUESTIONS.md`.
4. Commit with the message `docs: add architecture flow design`.
