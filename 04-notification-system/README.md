# Notification System (Push, Email, SMS at Scale)

## What This Is

A system that reliably delivers notifications to NeoBank users across multiple channels (push, email, SMS) with different priority levels, deduplication, and delivery guarantees appropriate to each channel. The core challenge is fan-out: a single event (payment processed) triggers notifications to multiple users across multiple channels at scale.

## The Core Problems to Solve

### 1. Priority separation — OTP cannot wait in a marketing queue
A one-time password (OTP) for login must arrive within 30 seconds. A promotional email can wait minutes or hours. If they share the same processing queue, a marketing blast can delay critical OTPs. Solution: separate queues per priority tier.

### 2. Fan-out at scale
A single event (e.g., bank announcement) might trigger notifications to 10M users. Processing this sequentially would take hours. Solution: parallel processing with multiple consumer workers, and page-level fan-out (batch recipient resolution).

### 3. Deduplication — don't notify twice
Network retries and at-least-once delivery semantics mean the same event might be processed multiple times. Sending a "your payment was successful" notification twice is confusing. Solution: idempotency key per notification stored in the database.

### 4. Delivery guarantees differ by channel
- **Push notifications:** At-most-once (if the user's device is offline, the notification may be dropped by APNs/FCM without reattempt)
- **SMS:** At-least-once with retry (expensive channel, important for OTP)
- **Email:** At-least-once with deduplication (SMTP servers retry, so deduplication is needed)

### 5. User preferences and opt-outs
GDPR requires users to be able to opt out of marketing communications. Some users may disable push notifications at the OS level. The system must respect preferences without making notification sending a blocking operation.

## Key Numbers (memorize these)

| Metric | Value |
|--------|-------|
| NeoBank DAU | 10M+ |
| Peak notification RPS (triggered by payment spike) | ~10,000 events/s → ~20,000 notifications/s (sender + receiver) |
| OTP delivery SLA | < 30 seconds |
| Transaction notification SLA | < 5 seconds |
| Marketing notification SLA | < 30 minutes |
| SMS cost (typical) | £0.03–£0.10 per SMS |
| Push success rate (typical) | 85–90% (device offline, token expired) |
| Email bounce rate (good list hygiene) | < 2% |

## Sub-processes to Decompose

1. **Event ingestion** — receiving notification triggers from upstream services (payments, fraud, etc.)
2. **Preference check** — does this user want this type of notification on this channel?
3. **Template rendering** — personalize the notification content (name, amount, currency)
4. **Channel routing** — determine which channels to use for this notification type
5. **Delivery** — send via APNs, FCM, SMTP, SMS gateway
6. **Delivery tracking** — record sent/delivered/failed status per channel
7. **Retry handling** — retry failed deliveries with appropriate backoff per channel

## The Simplest Architecture That Works

**SQS/SNS, not Kafka.** Notification fan-out does not require log replay or complex consumer group management. SQS gives you separate queues per priority (critical, transactional, marketing), dead letter queues, and visibility timeout for retry. SNS gives you fan-out to multiple subscribers. This covers 100% of the use case with a fraction of Kafka's operational complexity.

**Three priority tiers:** CRITICAL (OTP, fraud alerts), TRANSACTIONAL (payment confirmations, card transactions), MARKETING (promotions, weekly summaries). Separate queues, separate consumers, separate rate limits.
