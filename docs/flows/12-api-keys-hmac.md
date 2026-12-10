# 12 — API Keys & HMAC-SHA256 Request Verification

### Purpose
Define the exact middleware pipeline for authenticating, authorizing, rate-limiting, deduplicating, and tenant-scoping incoming requests to `/api/broker/v1/*`.

### Actors
- `Broker CRM` (caller sending `X-Api-Key`, `X-Timestamp`, `X-Signature`, and optional `Idempotency-Key`)
- `API` (`src/common/middleware/{apiKey,hmac,rateLimit,idempotency,tenant}.js`)
- `MongoDB` (`apiKeys`, `brokers`)
- `Redis` (key cache, rate-limit counters, 24 h `Idempotency-Key` response cache, daily API usage metrics)

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px

    Req(["Incoming /api/broker/v1/* Request"]) --> Headers{"Headers present?<br/>X-Api-Key, X-Timestamp, X-Signature"}
    Headers -->|"Missing"| E401A["401 MISSING_AUTH_HEADERS"]:::danger
    Headers -->|"Present"| Lookup["Lookup publicId (pk_live_* / pk_test_*)<br/>in Redis cache -> MongoDB apiKeys"]

    Lookup --> Found{"Key found &<br/>broker APPROVED?"}
    Found -->|"No"| E401B["401 INVALID_API_KEY"]:::danger
    Found -->|"Yes"| Revoked{"revokedAt == null<br/>& broker != SUSPENDED?"}
    Revoked -->|"Revoked / Suspended"| E403A["403 KEY_REVOKED_OR_SUSPENDED"]:::danger

    Revoked -->|"Active"| IPCheck{"Source IP in<br/>apiKey.ipAllowlist?<br/>(if configured)"}
    IPCheck -->|"Not allowed"| E403B["403 IP_NOT_ALLOWED"]:::danger

    IPCheck -->|"Allowed"| Drift{"|now - X-Timestamp|<br/><= 300 seconds?"}
    Drift -->|"Drift > 300s"| E401C["401 TIMESTAMP_EXPIRED"]:::danger

    Drift -->|"Within 300s"| Sig["Compute expected HMAC-SHA256:<br/>secret, ts + method + path + sha256(rawBody)"]
    Sig --> SigMatch{"Constant-time<br/>signature match?"}
    SigMatch -->|"Mismatch"| E401D["401 INVALID_SIGNATURE"]:::danger

    SigMatch -->|"Match"| Rate["Check Redis rate limit<br/>(per key + endpoint group)"]
    Rate -->|"Exceeded"| E429["429 RATE_LIMIT_EXCEEDED<br/>(Retry-After header)"]:::danger

    Rate -->|"OK"| MethodCheck{"POST with<br/>Idempotency-Key?"}
    MethodCheck -->|"Yes"| IdemHit{"Key in Redis<br/>(24h TTL)?"}
    IdemHit -->|"Cache Hit (same body hash)"| Replay["200/201 Return Cached Response<br/>(Idempotent-Replayed: true)"]:::warn
    IdemHit -->|"Cache Hit (diff body hash)"| E409["409 IDEMPOTENCY_CONFLICT"]:::danger
    IdemHit -->|"Cache Miss"| Tenant["Bind Tenant Context:<br/>brokerId, env (live|test), scopes"]
    MethodCheck -->|"No"| Tenant

    Tenant --> ScopeCheck{"Key scopes permit<br/>endpoint?"}
    ScopeCheck -->|"No"| E403C["403 INSUFFICIENT_SCOPE"]:::danger
    ScopeCheck -->|"Yes"| Handler["Execute Route Handler<br/>(pk_test_ -> mock/test bridge)<br/>Record daily usage + cache POST response"]:::happy
```

### Steps
1. **Header extraction**: Verify `X-Api-Key`, `X-Timestamp`, and `X-Signature` exist on the request.
2. **Key lookup**: Resolve `pk_live_xxx` or `pk_test_xxx` via Redis cache falling back to `apiKeys` in `MongoDB` (secrets stored hashed; see `OPEN_QUESTIONS.md` #6 regarding HMAC secret storage vs argon2/SHA-256 hash).
3. **Revocation & broker status**: Reject if `revokedAt` is set or the owning broker is `SUSPENDED` / not `APPROVED`.
4. **IP allowlist**: If `ipAllowlist` is non-empty, validate client IP (respecting trusted proxy headers).
5. **Timestamp drift (replay protection)**: Reject if `|serverNow - X-Timestamp| > 300` seconds.
6. **Signature verification**: Compute `HMAC-SHA256(secret, timestamp + method + path + sha256(body))` and compare using timing-safe equality (`crypto.timingSafeEqual`).
7. **Rate limiting**: Enforce Redis-backed sliding/fixed window rate limits per API key and endpoint group.
8. **Idempotency key**: On `POST` requests with `Idempotency-Key`, check Redis (`24 h` TTL). Return cached response if present and payload hash matches; return `409` if payload differs.
9. **Tenant & environment binding**: Attach `{ brokerId, env: 'live' | 'test', scopes }` to request context so all DB queries are strictly tenant-scoped and `_test_` keys route to the mock/test bridge. Update `lastUsedAt` and increment daily usage metrics.

### Failure Handling
- Every rejection returns the central envelope: `{ success: false, data: null, error: { code, message, details }, meta: { correlationId } }`.
- Brute-force invalid signatures/keys trigger rate-limit penalties and security audit alerts.
- If Redis is temporarily unavailable for idempotency or rate-limit lookup, log the failure with `correlationId` and apply configured fail-safe policy.

### Related Files / Modules
- `src/common/middleware/{apiKey,hmac,rateLimit,idempotency,tenant}.js`
- `src/modules/apiKeys/`, `src/modules/brokerApi/`
- Collections: `apiKeys`, `brokers`, `auditLogs`
- `docs/flows/OPEN_QUESTIONS.md` (#6)
