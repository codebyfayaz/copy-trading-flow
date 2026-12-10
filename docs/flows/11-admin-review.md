# 11 — Admin Review, Manager Test & Request-Changes Loop

### Purpose
Show the platform admin KYB review workflow: inspecting documents, testing the broker's MT5/Ark manager connection via Kafka (`bridge.control.requests` / `bridge.control.responses`), the iterative **request-changes loop** (`CHANGES_REQUESTED ↔ RESUBMITTED`), final **approval** (API keys + `bridge.broker.register`), and **rejection**.

### Actors
- `Admin` (`ADMIN`, `COMPLIANCE`, `SUPER_ADMIN` with `broker.review` / `broker.approve` permissions and TOTP 2FA)
- `Web App` (Admin panel & Broker portal)
- `API` (`/api/admin/*`, `/api/broker-portal/*`)
- `MongoDB` (`brokers`, `brokerDocuments`, `brokerReviewComments`, `brokerStatusHistory`, `apiKeys`, `webhookEndpoints`, `outbox`, `auditLogs`)
- `Outbox Relay` & `Kafka` (`bridge.control.requests`, `bridge.control.responses`)
- `MT5 Bridge` / `Ark Bridge`
- `Notifier` & `Broker CRM` (Broker owner email)

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Admin
    participant WebApp as Web App
    participant API as API
    participant MongoDB as MongoDB
    participant OutboxRelay as Outbox Relay
    participant Kafka as Kafka
    participant MT5Bridge as MT5 Bridge
    participant Notifier as Notifier
    participant BrokerCRM as Broker CRM

    Admin->>WebApp: Open SUBMITTED application
    WebApp->>API: POST /api/admin/brokers/{id}/claim-review
    API->>MongoDB: Tx: status SUBMITTED -> UNDER_REVIEW + brokerStatusHistory + auditLogs
    API-->>WebApp: Application details + signed doc download URLs

    Admin->>WebApp: Accept/Reject individual brokerDocuments
    WebApp->>API: PATCH /api/admin/brokers/{id}/documents/{docId}
    API->>MongoDB: Update brokerDocuments (ACCEPTED|REJECTED + reviewerNote) + auditLogs

    Admin->>WebApp: Click "Test Manager Connection"
    WebApp->>API: POST /api/admin/brokers/{id}/test-manager
    API->>API: Decrypt manager creds in memory (AES-256-GCM)
    API->>MongoDB: Insert outbox (bridge.control.requests: bridge.manager.test)
    OutboxRelay->>Kafka: Publish bridge.control.requests (key: brokerId)
    Kafka->>MT5Bridge: Deliver bridge.manager.test
    alt Bridge reachable & manager creds valid
        MT5Bridge->>Kafka: Publish bridge.control.responses (ok=true, latency)
        Kafka->>API: Consume response -> store result on application
        API-->>WebApp: 200 Connection OK (latency ms)
    else Timeout or invalid credentials
        MT5Bridge-->>Kafka: Publish bridge.control.responses (ok=false, error)
        API-->>WebApp: 200 / 504 Test failed (error details, no creds logged)
    end

    alt Request Changes Loop
        Admin->>WebApp: Write comment + select missing fields/docs
        WebApp->>API: POST /api/admin/brokers/{id}/request-changes
        API->>MongoDB: Tx: status -> CHANGES_REQUESTED, insert brokerReviewComments, brokerStatusHistory, outbox (verbatim comment email), auditLogs
        Notifier->>MongoDB: Poll outbox -> render MJML template
        Notifier-->>BrokerCRM: Email with Admin's exact comment + missing items list
        BrokerCRM->>WebApp: Broker edits application/docs & clicks Resubmit
        WebApp->>API: POST /api/broker-portal/application/resubmit
        API->>MongoDB: Tx: status -> RESUBMITTED -> UNDER_REVIEW + history + comment thread
    else Reject Application
        Admin->>WebApp: Enter required rejection reason
        WebApp->>API: POST /api/admin/brokers/{id}/reject (reason)
        API->>MongoDB: Tx: status -> REJECTED, brokerStatusHistory, outbox (rejected email), auditLogs
        Notifier-->>BrokerCRM: Send rejection email with reason
    else Approve Application
        Admin->>WebApp: Click Approve
        WebApp->>API: POST /api/admin/brokers/{id}/approve
        API->>API: Generate pk_live/sk_live + pk_test/sk_test (hash secrets)
        API->>API: Decrypt manager creds in memory for bridge registration
        API->>MongoDB: Tx: status -> APPROVED, insert apiKeys, default settings, webhookEndpoints, brokerStatusHistory, auditLogs, outbox (bridge.broker.register + approval email)
        OutboxRelay->>Kafka: Publish bridge.control.requests (bridge.broker.register, key: brokerId)
        Kafka->>MT5Bridge: Onboard broker manager connection
        Notifier-->>BrokerCRM: Send approval email (next steps + API Integration page link)
        API-->>WebApp: 200 Approved (show sandbox/live key creation confirmation)
    end
```

### Steps
1. **Claim for review**: Admin opens a `SUBMITTED` broker; status transitions to `UNDER_REVIEW` and is recorded in `brokerStatusHistory` and `auditLogs`.
2. **Document review**: Each document in `brokerDocuments` is individually marked `ACCEPTED` or `REJECTED` with a `reviewerNote`.
3. **Manager connection test**: `API` decrypts manager credentials in memory (never logged), sends `bridge.manager.test` over `bridge.control.requests` (keyed by `brokerId`) to `MT5 Bridge` or `Ark Bridge`, and records `{ ok, latency, error }` from `bridge.control.responses`.
4. **Request-changes loop**: Admin submits a free-text comment plus affected fields/documents. `brokerReviewComments` stores the thread, status moves to `CHANGES_REQUESTED` (still counted as pending), and `Notifier` emails the broker with the **exact comment text** and missing items. The broker edits and resubmits (`RESUBMITTED → UNDER_REVIEW`), repeating as needed.
5. **Reject**: Requires a reason; transitions to `REJECTED`, writes `auditLogs`, and notifies the broker via `Notifier`.
6. **Approve**: Provisions sandbox (`_test_`) and live (`_live_`) `apiKeys`, default broker settings, and `webhookEndpoints`; sends `bridge.broker.register` with decrypted manager credentials over Kafka to onboard the bridge; logs to `auditLogs`; and sends the approval email.

### Failure Handling
- **Bridge test timeout**: If `bridge.control.responses` does not arrive within the RPC timeout, `API` returns a diagnostic failure without hanging indefinitely; Admin can retry or request changes.
- **Missing rejection reason / empty request-changes comment**: Zod validation returns `400 VALIDATION_ERROR`.
- **Bridge registration failure on approve**: `outbox` retries `bridge.broker.register`; Admin dashboard surfaces bridge onboarding status.

### Related Files / Modules
- `src/modules/admin/`, `src/modules/brokers/`, `src/modules/apiKeys/`, `src/modules/audit/`
- `src/events/schemas/`, `apps/notifier/index.js`
- Collections: `brokers`, `brokerDocuments`, `brokerReviewComments`, `brokerStatusHistory`, `apiKeys`, `webhookEndpoints`, `outbox`, `auditLogs`
