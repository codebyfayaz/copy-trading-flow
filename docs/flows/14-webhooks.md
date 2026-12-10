# 14 — Outgoing Broker Webhooks

### Purpose
Show the end-to-end delivery lifecycle for signed outgoing webhooks from platform events (`outbox`) through `Notifier` to `Broker CRM`, including exponential backoff retries over 24 hours, dead-lettering, failure alerts, and the Broker Portal delivery log.

### Actors
- Domain services (`API`, `Exec Results`, `Market Guard`, `Scheduler`) writing `outbox` inside DB transactions
- `MongoDB` (`outbox`, `webhookEndpoints`, `webhookDeliveries`, `notifications`)
- `Notifier` (`apps/notifier`)
- `Broker CRM` (receiver validating `X-Webhook-Signature`)
- `Web App` (Broker Portal delivery log & test-fire UI)

```mermaid
sequenceDiagram
    autonumber
    participant API as API
    participant MongoDB as MongoDB
    participant Notifier as Notifier
    participant BrokerCRM as Broker CRM
    participant WebApp as Web App

    Note over API,MongoDB: Any emitter (API, Exec Results, Market Guard, Scheduler)
    API->>MongoDB: Tx: Domain write + insert outbox (topic: webhook.dispatch, eventType, brokerId, payload)
    Notifier->>MongoDB: Poll / stream outbox (PENDING)
    Notifier->>MongoDB: Lookup active webhookEndpoints for brokerId & subscribed eventType
    alt No active endpoint subscribed
        Notifier->>MongoDB: Mark outbox SENT (no-op)
    else Subscribed endpoint found
        Notifier->>MongoDB: Insert webhookDeliveries (status=PENDING, attempts=0)
        Notifier->>Notifier: Sign payload with X-Webhook-Signature (HMAC-SHA256 using endpoint secret)
        Notifier->>BrokerCRM: POST webhookEndpoints.url (X-Webhook-Signature, X-Webhook-Event, X-Delivery-Id)
        alt HTTP 2xx within timeout
            BrokerCRM-->>Notifier: 200 OK
            Notifier->>MongoDB: Update webhookDeliveries (status=DELIVERED, httpStatus=200) & outbox=SENT
        else 4xx / 5xx / Network Timeout
            BrokerCRM-->>Notifier: 500 / Timeout
            loop Exponential Backoff (up to 24 hours)
                Notifier->>MongoDB: Update webhookDeliveries (attempts++, nextRetryAt = now + backoff)
                Note over Notifier: Wait backoff window -> re-POST signed payload
                Notifier->>BrokerCRM: Retry POST (same X-Delivery-Id)
            end
            alt Still failing after 24h
                Notifier->>MongoDB: Mark webhookDeliveries DEAD_LETTERED
                Notifier->>MongoDB: Insert outbox (email: webhook failing alert to broker)
                Notifier-->>BrokerCRM: Send "webhook failing" alert email
            end
        end
    end

    Note over WebApp,API: Broker Portal Delivery Log & Test-Fire
    WebApp->>API: GET /api/broker-portal/webhooks/deliveries
    API->>MongoDB: Query webhookDeliveries (scoped by brokerId)
    API-->>WebApp: Paginated delivery attempts, HTTP codes, payloads
    WebApp->>API: POST /api/broker-portal/webhooks/test-fire
    API->>MongoDB: Insert outbox test webhook event -> immediate Notifier dispatch
```

### Supported Webhook Event Types (`PROMPT.md` §5.4)
- `broker.status_changed`
- `subscription.created` · `subscription.updated` · `subscription.paused` · `subscription.stopped`
- `copy.trade.opened` · `copy.trade.failed` · `copy.trade.closed`
- `trade.manual.opened` · `trade.manual.closed`
- `account.equity_stop_triggered`
- `leader.status_changed`
- `fee.charged`

### Steps
1. **Transactional enqueue**: Domain processes write webhook events into `outbox` inside the same MongoDB transaction as the state change (`copyOrders`, `positions`, `subscriptions`, `brokers`, `leaders`).
2. **Endpoint resolution**: `Notifier` checks `webhookEndpoints` for `brokerId` where the endpoint is active and subscribed to the event type.
3. **Signing**: `Notifier` computes `X-Webhook-Signature` using the endpoint's webhook secret and records an attempt in `webhookDeliveries`.
4. **Delivery & retry**: On non-2xx or timeout, `Notifier` schedules exponential backoff retries up to 24 hours, reusing the same delivery ID so `Broker CRM` can deduplicate.
5. **Dead-lettering**: After 24 hours of failures, the delivery is marked dead-lettered and `Notifier` dispatches the `webhook failing` email template to the broker.
6. **Portal visibility**: Broker staff inspect `webhookDeliveries` and trigger test events from the Broker Portal API Integration page.

### Failure Handling
- **Slow broker endpoint**: Enforced HTTP client timeout prevents one slow CRM from starving `Notifier` workers.
- **Persistent outage (> 24 h)**: Stops retrying cleanly (dead-lettered), sends `webhook failing` alert email, and preserves payload in `webhookDeliveries` for portal inspection/manual replay (see `OPEN_QUESTIONS.md` #7 regarding exact retry schedule & manual redelivery).
- **Signature mismatch at CRM**: Broker CRM verifies `X-Webhook-Signature` using raw body + endpoint secret shown in portal.

### Related Files / Modules
- `src/modules/webhooks/`, `apps/notifier/index.js`, `src/templates/email/`
- Collections: `webhookEndpoints`, `webhookDeliveries`, `outbox`
- `docs/flows/OPEN_QUESTIONS.md` (#7)
