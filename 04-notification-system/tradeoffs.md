# Notification System — Tradeoffs

## Decision Tables

### Message Broker Choice

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Async message broker | SQS/SNS | Kafka | SQS/SNS | SQS/SNS | Notifications don't require log replay or complex consumer groups. SQS handles fan-out, retry (visibility timeout), DLQ, and FIFO ordering. Kafka adds cluster management for no benefit. |
| Fan-out from event | SNS → multiple SQS | Kafka with multiple consumer groups | SNS → multiple SQS | SNS → multiple SQS | SNS fan-out to SQS is a managed service — zero code for routing. Kafka consumer groups require more operational management. |

---

### Priority Queue Design

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Queue topology | 3 separate queues (Critical/Transactional/Marketing) | 1 queue with priority field | 2 queues (Critical/Non-critical) | 3 queues | Single queue = marketing messages block OTPs. SQS has no native priority — 3 queues with dedicated consumers is the standard solution. |
| Critical queue type | SQS FIFO | SQS Standard | SQS Standard | SQS FIFO | FIFO guarantees ordering and exactly-once delivery within 5 minutes. For OTPs, sending in order and avoiding duplicates matters. |
| Marketing consumer rate | Throttled (1K/s) | Unlimited | Throttled | Throttled | Unthrottled marketing sends can cause SMS cost explosion and email provider rate limiting. Control the send rate at the consumer. |

---

### Deduplication Strategy

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Dedup mechanism | DB UNIQUE constraint on idempotency_key | Redis SET NX | DB constraint | DB constraint | Redis is volatile — a restart without persistence loses dedup state, allowing duplicate sends. DB constraint is durable and atomic. |
| Idempotency key composition | event_id + user_id + channel | event_id only | event_id + user_id | event_id + user_id + channel | Same event generates different notifications per channel. Key must include channel to prevent skipping email because push was already sent. |
| Dedup window | 24 hours | Forever | 24 hours | 24 hours | Marketing messages are time-sensitive. A notification from yesterday is irrelevant and should be retriable after 24 hours if something went wrong. |

---

### Delivery Guarantees Per Channel

| Channel | Guarantee | Retry Strategy | Reason |
|---------|-----------|---------------|--------|
| Push (APNs/FCM) | At-most-once | Platform handles (no app-level retry) | Two push notifications for the same event confuse users. Once sent to APNs/FCM, don't retry at app level. |
| Email | At-least-once + dedup | 5 retries, exponential backoff | Email providers occasionally fail temporarily. Retry is safe with idempotency key dedup. |
| SMS | At-least-once + dedup | 3 retries (cost-limited) | SMS is expensive. Limit retries. Fallback to in-app notification after 3 SMS failures. |

---

### Template Management

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Template storage | Config files (in code) | Database with hot reload | Config files | Config files → DB when ops team needs to update without deploy | Config files are simpler. Move to DB when marketing/ops teams need to update templates without engineering involvement. |
| Rendering location | In-process | Separate template service | In-process | In-process | Extra network call per notification at 20K/s = 20K extra calls/s. Template rendering is a pure function — no reason to externalize. |
| Localization | Single locale per template | i18n with per-user locale | Single locale first | Per-user locale | NeoBank is global — notifications should be in the user's preferred language. Add i18n from the start; it's simpler to add during build than retrofit. |

---

### Fan-out at Scale (Marketing Campaigns)

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Campaign fan-out | Page-based (1K users/batch) | Full recipient list in one message | Page-based | Page-based | Publishing 5M SQS messages in one shot saturates the producer. Page-based fan-out at 10K/s is controlled and observable. |
| Campaign timing | Immediate publish | Scheduled publish | Immediate | Scheduled | Marketing campaigns often have a target delivery time. Schedule publishing to begin N minutes before target delivery. |
| Campaign cancellation | Mark campaign as cancelled, consumers skip | Delete queued messages | Mark and skip | Mark and skip | Deleting SQS messages in bulk is complex. Marking the campaign as cancelled and having consumers check status before sending is simpler. |

---

## CAP Theorem Positioning

**Notification System = AP (Availability + Partition Tolerance)**

- Notifications must be deliverable even if one component is partitioned
- Consistency we sacrifice: during partition, a user might receive the same notification twice (at-least-once) or miss one (at-most-once for push)
- This is acceptable: duplicate notifications are confusing but not catastrophic; missing a marketing notification is fine
- Exception: OTP (CRITICAL) — here we trade off some availability (SQS FIFO slightly less available than Standard) for delivery guarantee

**Deduplication restores consistency for email/SMS:**
- At-least-once delivery + idempotency key dedup = effectively-once delivery for email and SMS

---

## What Breaks Under High Load

| Component | Failure Mode | Load Trigger | Mitigation |
|-----------|-------------|-------------|------------|
| Marketing SQS queue | Message backlog (hours to drain) | Large campaign launch | Throttled consumers; alert on queue depth > 100K; pre-schedule campaign drains |
| SMS provider (Twilio) | Rate limit (429) | OTP spike + campaign simultaneously | Separate SMS pools for OTP vs marketing; exponential backoff; alert on 429 rate |
| APNs/FCM | Token invalidation | Many expired device tokens | Feedback loop: detect invalid tokens on send failure, deactivate in DB; reduces waste |
| Notification DB | Write bottleneck at 20K/s inserts | Peak payment spike | Batch inserts; partition table by month; read replicas for history queries |
| Redis preference cache | Eviction under memory pressure | Large user base | Dedicated Redis cluster; generous memory; cache miss = DB fallback (not failure) |
| Email provider | Bounce rate spike | Poor list hygiene | Monitor bounce rate; auto-unsubscribe on hard bounce; suppress known-bad addresses |

---

## Overengineering Callouts

### What would be overengineering here and why:

1. **Kafka instead of SQS/SNS**
   Overengineering because: Notifications don't need log replay. SQS gives you DLQ, visibility timeout, FIFO mode, and fan-out via SNS. Kafka adds an entire streaming infrastructure with no functional benefit for notification delivery.

2. **Separate microservice per notification channel**
   Overengineering because: Push, email, and SMS senders are all thin wrappers around provider API calls. Making each a separate service adds network calls, separate deployment pipelines, and service discovery for no benefit. Keep them as classes/modules within the Notification Service.

3. **Separate template service**
   Overengineering because: Template rendering is a pure CPU-only function with no I/O. Making it a service adds a network round trip for every notification. In-process library is correct.

4. **Event Sourcing for notification state**
   Overengineering because: A simple status column (PENDING → SENT → DELIVERED → FAILED) captures all the state you need. Rebuilding notification state from an event stream is unnecessary complexity.

5. **ML-based optimal send-time prediction**
   Overengineering because: While "best time to notify" ML exists, it's a product optimization, not an infrastructure requirement. Get the system working reliably first. Optimal timing is a future optimization.

6. **WebSocket push to mobile (instead of APNs/FCM)**
   Overengineering because: APNs and FCM are purpose-built, battle-tested push notification platforms that handle device connectivity, battery optimization, and offline delivery. Replacing them with WebSocket requires maintaining persistent connections for 10M devices. Never worth it.

---

## Fintech-Specific Tradeoffs

### OTP Delivery SLA is a Security Constraint
- 30-second OTP SLA is not just UX — it's a security constraint
- A 5-minute OTP window dramatically increases phishing risk (time for attacker to use the OTP)
- Design implication: The CRITICAL queue MUST be isolated. No shared resources with marketing.
- Monitoring: Alert if any OTP notification is not sent within 10 seconds of receipt

### GDPR Opt-Out vs Security Notifications
- GDPR gives users the right to opt out of all marketing communications
- BUT: OTP and fraud alert notifications cannot be opted out of — they are security and regulatory requirements
- Design implication: The preference system must have non-overridable flags for security notification types
- The preferences table must enforce this at the application layer, not just the UI

### SMS OTP Bombing Prevention
- An attacker can trigger OTP requests repeatedly, causing the victim to receive hundreds of SMS (and costing NeoBank real money)
- Mitigation: Rate limit OTP SMS to 5 per 15-minute window per phone number
- Store rate limit counter in Redis: `INCR otp_rate:{phone}`, `EXPIRE` to 900 seconds
- After 5 attempts → block for 15 minutes, require in-app OTP or contact support

### Delivery Receipt and Confirmation
- Push: APNs/FCM provide delivery receipts via feedback service (HTTP/2 APNS, FCM delivery receipts)
- Email: Delivery receipt via SES bounce/complaint notifications
- SMS: Twilio delivery status callbacks
- Storing delivered_at in the notifications table provides an audit trail required for regulatory reporting
