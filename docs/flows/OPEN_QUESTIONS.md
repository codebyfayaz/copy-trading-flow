# Open Questions & Ambiguities in `PROMPT.md`

This file records every ambiguity, naming inconsistency, or unspecified detail discovered while designing the flows from `copy-trading-platform-backend-prompt.md` (`PROMPT.md`). Per Flow Design Rule 2, nothing was silently invented as canonical without flagging it here for engineering confirmation.

---

## 1. Process Boundaries: `Normalizer` & `Outbox Relay`
- **Observation**: `PROMPT.md` §3 lists 7 processes under `apps/`: `api`, `copy-engine`, `exec-results`, `market-guard`, `scheduler`, `notifier`, and `mock-bridge`. However, §8.1 references `normalizer` (`bridges → normalizer` and `normalizer → copy-engine, stats`), and §5.7 step 8 / §5.18 reference an `outbox relay`.
- **Question**: Should `Normalizer` and `Outbox Relay` run inside `apps/copy-engine` (and `apps/notifier` / shared workers), or should they be split into dedicated `apps/normalizer` and `apps/outbox-relay` entry points?
- **Impact**: Affects `02-containers-processes.md`, `03-deployment.md`, and consumer group scaling.

## 2. Development & Production Service Ports
- **Observation**: `PROMPT.md` §14 lists services in `docker-compose.yml` (`mongo`, `redis`, `kafka`, `kafka-ui`, `mailpit`, `minio`, `mock-bridge`), and §2/§3 list Node apps, but no port numbers are specified.
- **Question**: Confirm standard dev port bindings (e.g. `api: 3000`, `mock-bridge: 3100`, `mongo: 27017`, `redis: 6379`, `kafka: 9092`, `kafka-ui: 8080`, `mailpit: 1025/8025`, `minio: 9000/9001`).

## 3. Kafka Partition Counts & `trade.events.normalized` Keying
- **Observation**: `PROMPT.md` §8.1 lists the key for `trade.events.normalized` as `leaderAccountId or brokerId:login`, and §15 targets 200 leader events/s and horizontal scaling through partitions without specifying partition counts or retention.
- **Question**:
  1. Which key should be canonical on `trade.events.normalized` (`brokerId:login` avoids a DB lookup in `Normalizer`, whereas `leaderAccountId` requires `Normalizer` to resolve `tradingAccounts._id`)?
  2. What partition counts and retention windows should `scripts/kafka-topics.js` configure per topic?

## 4. Event Type Naming: §5.7/§5.8/§5.10 vs §8.2
- **Observation**: §5.7, §5.8, and §5.10 refer to `leader.trade.opened`, `leader.trade.modified`, `leader.trade.closed`, and `follower.position.closed`, whereas §8.2 defines `eventType` on `trade.events.normalized` as `POSITION_OPENED | POSITION_MODIFIED | POSITION_CLOSED | POSITION_PARTIAL_CLOSED`.
- **Question**: Is `follower.position.closed` emitted as `POSITION_CLOSED` on `trade.events.normalized` (differentiated in `Copy Engine` / `Exec Results` by whether the account is a leader or has an open copied position), or is it a separate eventType/topic?

## 5. Ark Execution Results Topic Name
- **Observation**: §5.11 says *"Consume `copy.exec.results` (and the Ark equivalent)"*, while §8.1 only defines a single topic `copy.exec.results` shared by both bridges (`bridges → exec-results`).
- **Question**: Should Ark publish to the shared `copy.exec.results` topic (with a `platform` field) or a separate `copy.exec.results.ark` topic?

## 6. HMAC Secret Storage vs Hashing (`apiKeys`)
- **Observation**: §5.3 states `sk_live_xxx` is *"stored as an argon2/SHA-256 hash and shown only once"*, AND also states `X-Signature = HMAC-SHA256(secret, timestamp + method + path + sha256(body))`.
- **Question**: Because verifying an HMAC-SHA256 signature requires the server to know the raw HMAC secret (a one-way `argon2` or `SHA-256` hash cannot be used as the HMAC key unless the client signs with the hash itself), should `sk_live_xxx` be **encrypted at rest** (AES-256-GCM, like broker manager credentials) for HMAC verification, or should a separate `hmacSecretEncrypted` field be stored alongside a hashed Bearer/lookup key?

## 7. Webhook Exponential Backoff Schedule & Dead-Letter Replay
- **Observation**: §5.4 and §5.18 specify retries with exponential backoff up to 24 h, then dead-letter, and a delivery log in the Broker Portal.
- **Question**:
  1. What are the exact retry intervals (e.g., `1m, 5m, 15m, 1h, 3h, 6h, 12h`) and HTTP timeout per delivery?
  2. Should `webhookDeliveries` status enum values be standardized (e.g. `PENDING | DELIVERED | RETRYING | DEAD_LETTERED`) and can broker staff manually replay dead-lettered deliveries from the portal?

## 8. Standardized `copyOrders.reasonCode` Values for `SKIPPED`
- **Observation**: §5.7 & §5.9 explicitly name `LOT_TOO_SMALL` and `SYMBOL_NOT_MAPPED`, while other filters (direction filter, symbol whitelist/blacklist, trading hours, max open positions, max total exposure, daily loss state, slippage pre-check, kill switch) are described in prose without exact enum strings.
- **Question**: Confirm the exact `reasonCode` enum list used in `copyOrders` and tests (in `30-copy-open-flow.md` we used `KILL_SWITCH_ACTIVE`, `SYMBOL_NOT_MAPPED`, `SYMBOL_FILTERED`, `DIRECTION_FILTERED`, `OUTSIDE_TRADING_HOURS`, `DAILY_LOSS_REACHED`, `MAX_EXPOSURE_OR_POSITIONS`, `SLIPPAGE_EXCEEDED`, `LOT_TOO_SMALL`).

## 9. `FIXED_RISK_PERCENT` Fallback & `minLot` vs `volumeMin` Clamping
- **Observation**: §5.6 says `FIXED_RISK_PERCENT` *"falls back to configured mode if no SL"*, and *"Min / max lot per trade: clamps the calculated lot"*, while §5.7 says *"normalized to the symbol's `volumeMin/volumeStep/volumeMax`, clamped to user min/max and broker limits. A lot that rounds below `volumeMin` produces `SKIPPED` with reason `LOT_TOO_SMALL`"*.
- **Question**:
  1. If the calculated raw lot is `< settings.minLot`, should it always clamp **up** to `settings.minLot`, or should a user-configurable option allow skipping instead of increasing risk?
  2. In `FIXED_RISK_PERCENT`, when a leader modifies a trade later to add an SL, does anything change for already-opened follower trades?

## 10. `ONLY_IN_PROFIT` / `ONLY_IN_LOSS` When `bridge.position.get` Times Out
- **Observation**: §5.10 instructs falling back to `bridge.position.get` if floating P&L is unavailable in the latest update.
- **Question**: If `bridge.position.get` times out, should the close strategy fail open (`DETACHED`), fail closed (keep retrying / mark `UNKNOWN`), or fall back to estimating floating P&L from `bridge.prices.ticks`?

## 11. Partial Close Rounding When Remaining Volume < `volumeMin`
- **Observation**: §5.10 covers proportional partial closes. If a follower holds `0.03` lots and the leader closes `80%`, `0.024` rounds to `0.02`, leaving `0.01`; if the follower holds `0.02` and leader closes `80%` (`0.016` → `0.01`), or holds `0.01` and leader closes `50%` (`0.005` → `0.00`), broker rules prevent holding `< volumeMin`.
- **Question**: Confirm whether a partial close that would leave `< volumeMin` remaining should automatically convert to a full `CLOSE` (shown in `34-modify-and-partial-close.md`), and whether partial closes that round to `0` (`< volumeMin`) should skip until the next partial/full close.

## 12. Command Timeout `N` Seconds & `TIMEOUT` Retry Semantics
- **Observation**: §5.11 states: *"Retry only retryable errors (`TIMEOUT`, `PRICE_CHANGED`), at most 2 times, within the expiry window."* and *"Command timeout: if no result arrives within N seconds, mark the order `UNKNOWN` and trigger a reconciliation query to the bridge. Never re-send blindly, because that risks a duplicate open."*
- **Question**:
  1. What is the value of `N` seconds before `SENT` transitions to `UNKNOWN` (note `expiresAt` defaults to 5 s in §5.7)?
  2. When the bridge explicitly returns `errorCode: TIMEOUT` on `copy.exec.results`, is it guaranteed by the bridge contract that the trade was **not** opened on MT5/Ark (making a retry safe), as opposed to a missing `copy.exec.results` message (`UNKNOWN`)?

## 13. Manual Partial Close of a Copied Position
- **Observation**: §5.12 states: *"When the user manually closes a copied position, it is marked `DETACHED_MANUAL_CLOSE` and the leader's later close is ignored for it."*
- **Question**: If a user **partially** closes a copied position manually, does the remaining open volume stay `OPEN` (still mirroring future leader closes proportionally) or does it become `DETACHED`?

## 14. Bridge Circuit Breaker Recovery Policy
- **Observation**: §5.18 states: *"if a bridge stops heartbeating (`bridge.heartbeat`), pause copying for that broker, show the outage on dashboards and notify the admin."*
- **Question**: When `bridge.heartbeat` resumes, should copying automatically resume after M consecutive healthy heartbeats (and automatic reconciliation), or require explicit Admin manual approval?

## 15. Missing Explicit Enum Values in §6 Data Model
- **Observation**: Several collections list statuses clearly, while a few leave exact enum strings implicit:
  - `webhookDeliveries.status` (used `PENDING | DELIVERED | RETRYING | DEAD_LETTERED` in `14-webhooks.md` and `60-state-machines.md`)
  - `outbox.status` (used `PENDING | SENT | FAILED`)
  - `tradingAccounts` verification state (`verifiedAt` timestamp vs explicit status enum `PENDING | VERIFIED | REJECTED`)
  - `broker.settings.timezone` (referenced in §5.6 & §15, not explicitly named in §5.1/§6)
- **Question**: Confirm exact field names and enum strings for these collections before schema implementation.
