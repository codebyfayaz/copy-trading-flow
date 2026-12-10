# 10 — Broker Onboarding (KYB & Multi-Step Application)

### Purpose
Detail how a prospective broker self-registers, verifies email, completes the multi-step KYB draft, uploads documents securely to object storage, encrypts manager credentials, and submits the application.

### Actors
- `Broker CRM` / Broker Owner (`BROKER_OWNER` using `Web App`)
- `API` (`/api/auth/*`, `/api/broker-portal/*`)
- `MongoDB` (`brokers`, `brokerStaff`, `brokerDocuments`, `brokerStatusHistory`, `outbox`)
- `Redis` (rate limiting & email verification tokens)
- `Notifier` (sends verification & application-submitted emails via Mailpit/SMTP)

### Diagram A: Multi-Step Form Flowchart

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef pending fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Start(["Start: Broker Self-Registration"]):::pending --> Reg["Create BROKER_OWNER + DRAFT broker"]
    Reg --> Verify{"Email verified?"}
    Verify -->|"No / Expired"| FailVerify["Block portal steps<br/>Resend verification email"]:::danger
    Verify -->|"Yes"| Step1["Step 1: Company Info<br/>(legal name, reg #, country, regulator, logo)"]
    Step1 --> Save1["Save DRAFT in brokers"]
    Save1 --> Step2["Step 2: Contacts<br/>(owner/director, technical, compliance)"]
    Step2 --> Save2["Save DRAFT in brokers"]
    Save2 --> Step3["Step 3: KYB Documents<br/>(incorporation, license, address, ID, AML)"]
    Step3 --> MimeCheck{"MIME sniff & size OK?"}
    MimeCheck -->|"No"| ErrDoc["400 / 413 Reject upload"]:::danger
    MimeCheck -->|"Yes"| Step4["Step 4: Trading Platform<br/>(MT5/ARK, server, AES-256-GCM manager creds, groups, symbols)"]
    Step4 --> Step5["Step 5: Commercial & DPA<br/>(expected users, rev-share, accept terms + IP + timestamp)"]
    Step5 --> SubmitCheck{"All required steps<br/>& docs present?"}
    SubmitCheck -->|"Missing items"| ErrSubmit["422 Validation error<br/>(Zod field list)"]:::danger
    SubmitCheck -->|"Complete"| Submit["Transition DRAFT -> SUBMITTED<br/>Write brokerStatusHistory + outbox email"]:::happy
```

### Diagram B: Onboarding Sequence (Register, Verify, Draft, Upload, Submit)

```mermaid
sequenceDiagram
    autonumber
    participant BrokerCRM as Broker CRM
    participant WebApp as Web App
    participant API as API
    participant Redis as Redis
    participant MongoDB as MongoDB
    participant Notifier as Notifier

    Note over BrokerCRM,WebApp: Broker Owner uses Web App (or Broker Portal)
    BrokerCRM->>WebApp: Open Broker Registration
    WebApp->>API: POST /api/auth/register (email, password, companyName)
    API->>API: Validate with Zod + hash password (argon2)
    API->>MongoDB: Tx: insert broker (DRAFT), brokerStaff, brokerStatusHistory, outbox (verify email)
    MongoDB-->>API: Committed
    API-->>WebApp: 201 Created (verification required)
    Notifier->>MongoDB: Poll outbox (email verify)
    Notifier-->>BrokerCRM: Send email verification link (Mailpit/SMTP)

    BrokerCRM->>WebApp: Click verification link
    WebApp->>API: POST /api/auth/verify-email (token)
    alt Token invalid or expired
        API-->>WebApp: 400 INVALID_OR_EXPIRED_TOKEN
    else Valid token
        API->>MongoDB: Mark brokerStaff emailVerified=true
        API-->>WebApp: 200 Verified (issue JWT + prompt TOTP 2FA setup)
    end

    loop Multi-step Draft (Company, Contacts, Platform, Commercial)
        WebApp->>API: PATCH /api/broker-portal/application (step payload)
        API->>API: Zod validate + AES-256-GCM wrap managerPassword (if Step 4)
        API->>MongoDB: Update brokers (status=DRAFT, never return managerPassword)
        API-->>WebApp: 200 Draft saved
    end

    WebApp->>API: POST /api/broker-portal/documents (multipart file + type)
    API->>API: Sniff MIME magic bytes + enforce size limit
    alt Invalid MIME or oversized
        API-->>WebApp: 400 / 413 INVALID_DOCUMENT
    else Valid file
        API->>API: Upload to private MinIO/S3 bucket
        API->>MongoDB: Insert brokerDocuments (status=PENDING)
        API-->>WebApp: 201 Document uploaded (signed URL on demand)
    end

    WebApp->>API: POST /api/broker-portal/application/submit
    API->>MongoDB: Verify required fields & docs exist
    alt Incomplete application
        API-->>WebApp: 422 APPLICATION_INCOMPLETE (missing fields/docs)
    else Complete
        API->>MongoDB: Tx: brokers.status=SUBMITTED + brokerStatusHistory + outbox (submitted email)
        API-->>WebApp: 200 Submitted
        Notifier->>MongoDB: Consume outbox -> send application submitted email
    end
```

### Steps
1. **Registration**: `POST /api/auth/register` validates inputs with Zod, hashes password with `argon2`, creates `brokers` (`DRAFT`), `brokerStaff` (`BROKER_OWNER`), `brokerStatusHistory`, and an `outbox` email verification event.
2. **Email verification**: `Notifier` delivers the verification email; clicking the link confirms ownership before KYB steps proceed (TOTP 2FA is enforced for broker staff login).
3. **Draft persistence**: Each step saves incrementally to `brokers`; Step 4 wraps `managerPassword` using AES-256-GCM envelope encryption (master key from `.env` or Doppler/KMS) and never returns it in any API response.
4. **Document upload**: `POST /api/broker-portal/documents` validates MIME bytes and file size, stores the object in a private S3/MinIO bucket, and records `brokerDocuments` with `status: PENDING`.
5. **Submission**: `POST /api/broker-portal/application/submit` verifies completeness, atomically transitions `DRAFT → SUBMITTED`, logs `brokerStatusHistory`, and queues the confirmation email via `outbox`.

### Failure Handling
- **Unverified email**: Portal draft/submit routes return `403 EMAIL_NOT_VERIFIED` until verified; user can request a rate-limited resend.
- **Bad file / spoofed extension**: MIME sniffing rejects non-PDF/image payloads before writing to S3/MinIO.
- **Incomplete submission**: Returns `422` listing every missing company, platform, commercial, or document field.
- **Duplicate slug/email**: MongoDB unique index throws `E11000`, mapped to central error `409 ALREADY_EXISTS`.

### Related Files / Modules
- `src/modules/auth/`, `src/modules/brokers/`, `src/infra/crypto.js`, `src/infra/mailer.js`
- `apps/api/index.js`, `apps/notifier/index.js`
- Collections: `brokers`, `brokerStaff`, `brokerDocuments`, `brokerStatusHistory`, `outbox`
