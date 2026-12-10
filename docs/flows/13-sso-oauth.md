# 13 — SSO Launch & OAuth 2.0 (Authorization Code + PKCE)

### Purpose
Document both user authentication integration paths supported for Broker CRMs:
1. **SSO Launch (`POST /sso/launch` → `/api/sso/callback`)** using a 60-second single-use launch code.
2. **OAuth 2.0 Authorization Code + PKCE** (`GET /oauth/authorize`, `POST /oauth/token`, `POST /oauth/revoke`, `GET /oauth/userinfo`).

### Actors
- `Broker CRM` (initiates SSO launch or registers `oauthClients`)
- `Broker User` (end-user browser)
- `Web App` (hosted UI / OAuth consent or redirect landing)
- `API` (`/api/broker/v1/sso/launch`, `/api/sso/callback`, `/oauth/*`)
- `MongoDB` (`ssoLaunchCodes`, `oauthClients`, `oauthCodes`, `users`, `brokers`)
- `Redis` (rate limiting & session/refresh token tracking)

### Diagram A: SSO Launch Flow (`POST /sso/launch`)

```mermaid
sequenceDiagram
    autonumber
    participant BrokerCRM as Broker CRM
    participant BrokerUser as Broker User
    participant WebApp as Web App
    participant API as API
    participant MongoDB as MongoDB
    participant Redis as Redis

    BrokerCRM->>API: POST /api/broker/v1/sso/launch { userRef, accountLogin?, returnUrl?, deepLink? } (HMAC signed)
    API->>Redis: Check SSO rate limit for key/userRef
    API->>MongoDB: Verify user (brokerId + userRef) exists & validate returnUrl allowlist
    alt User missing or invalid returnUrl
        API-->>BrokerCRM: 404 USER_NOT_FOUND or 400 INVALID_REDIRECT_URI
    else Valid request
        API->>MongoDB: Insert ssoLaunchCodes { code (one-time), brokerId, userRef, accountLogin, deepLink, expiresAt: +60s }
        API-->>BrokerCRM: 200 { url: ".../sso?code=...", expiresAt }
    end

    BrokerCRM-->>BrokerUser: HTTP 302 Redirect to url
    BrokerUser->>WebApp: Follow url with ?code=...
    WebApp->>API: POST /api/sso/callback { code }

    API->>MongoDB: Atomically findOneAndDelete/consume ssoLaunchCodes (unused & expiresAt > now)
    alt Code missing, expired (>60s), or already used
        API-->>WebApp: 401 INVALID_OR_EXPIRED_SSO_CODE
    else Valid single-use code
        API->>API: Issue JWT access (15m) + hashed refresh token (7d, rotation)
        API->>MongoDB: Store hashed refresh token + send welcome email if first SSO (outbox)
        API-->>WebApp: 200 Session cookies / tokens + deepLink target
        WebApp-->>BrokerUser: Render deep-linked dashboard / leader page
    end
```

### Diagram B: OAuth 2.0 Authorization Code + PKCE Flow

```mermaid
sequenceDiagram
    autonumber
    participant BrokerCRM as Broker CRM
    participant BrokerUser as Broker User
    participant WebApp as Web App
    participant API as API
    participant MongoDB as MongoDB

    BrokerUser->>BrokerCRM: Click "Connect Copy Trading"
    BrokerCRM-->>BrokerUser: Redirect to GET /oauth/authorize?client_id&redirect_uri&response_type=code&scope&code_challenge&code_challenge_method=S256&state

    API->>MongoDB: Lookup oauthClients by client_id
    API->>API: Validate pre-registered redirect_uri (exact match) & scopes (profile, copy:read, copy:write, trade:write)
    alt Unknown client or unregistered redirect_uri
        API-->>BrokerUser: 400 INVALID_CLIENT_OR_REDIRECT_URI (do NOT redirect)
    else Valid client & redirect_uri
        API-->>WebApp: Render login / consent (or reuse active SSO session)
        BrokerUser->>WebApp: Approve requested scopes
        WebApp->>API: POST /oauth/authorize/confirm
        API->>MongoDB: Insert oauthCodes (single-use, TTL, codeChallenge, scopes, userId, redirectUri)
        API-->>BrokerUser: 302 Redirect to redirect_uri?code=...&state=...
    end

    BrokerCRM->>API: POST /oauth/token { grant_type: authorization_code, code, redirect_uri, client_id, code_verifier }
    API->>MongoDB: Atomically consume oauthCodes (not expired, not used)
    API->>API: Verify redirect_uri match & SHA256(code_verifier) == codeChallenge
    alt Code expired/reused or PKCE verification fails
        API-->>BrokerCRM: 400 invalid_grant
    else PKCE & code valid
        API-->>BrokerCRM: 200 { access_token (15m), refresh_token (7d), scope, token_type }
    end

    opt Fetch Profile or Revoke Token
        BrokerCRM->>API: GET /oauth/userinfo (Bearer access_token)
        API-->>BrokerCRM: 200 { sub, brokerId, userRef, profile }
        BrokerCRM->>API: POST /oauth/revoke { token }
        API->>MongoDB: Invalidate refresh/access token family
        API-->>BrokerCRM: 200 Revoked
    end
```

### Steps
1. **SSO Launch**: `Broker CRM` calls `POST /api/broker/v1/sso/launch`; `API` creates a single-use code in `ssoLaunchCodes` (MongoDB TTL `60 s`) bound to `(brokerId, userRef)` and returns `{ url, expiresAt }`.
2. **SSO Callback**: `Web App` submits the code to `/api/sso/callback`; `API` atomically consumes the single-use code, verifies it has not expired, and issues a 15 min JWT access token + 7 d rotating refresh token.
3. **OAuth Authorize**: `GET /oauth/authorize` strictly checks `client_id` and pre-registered `redirect_uri` in `oauthClients` before any redirect, enforcing PKCE (`S256`) and scopes (`profile`, `copy:read`, `copy:write`, `trade:write`).
4. **OAuth Token & PKCE**: `POST /oauth/token` atomically consumes `oauthCodes`, verifies `redirect_uri` matches and `BASE64URL(SHA256(code_verifier)) === codeChallenge`, and issues tokens.
5. **Userinfo & Revoke**: `GET /oauth/userinfo` returns profile claims; `POST /oauth/revoke` revokes active tokens.

### Failure Handling
- **Code replay**: Atomic consume (`findOneAndUpdate` with `usedAt: null` or `findOneAndDelete`) guarantees single-use; a second attempt returns `401` / `invalid_grant` (and refresh-token reuse triggers family revocation per §9).
- **Unregistered redirect URI**: Rejected immediately with `400` on the authorization server without redirecting to an untrusted URL.
- **Expired code**: MongoDB TTL cleans stale `ssoLaunchCodes` (60 s) and `oauthCodes`; explicit timestamp check protects against TTL background sweep lag.

### Related Files / Modules
- `src/modules/oauth/`, `src/modules/auth/`, `src/modules/brokerApi/`
- Collections: `ssoLaunchCodes`, `oauthClients`, `oauthCodes`, `users`
