# Notification System — Interview Tips

## 5 Clarifying Questions to Ask (YOU lead this)

**1. "What notification types are in scope — transactional (payment confirmations), security (OTP, fraud alerts), and/or marketing (promotions)?"**
Why: Determines priority tier design. All three types have radically different SLAs. If only transactional → simpler architecture. If marketing included → fan-out problem is the main challenge.

**2. "What channels do we need — push, email, SMS, or in-app?"**
Why: Each channel has different delivery guarantees, retry strategies, and cost models. SMS is expensive and rate-limited. Push requires device token management. In-app requires real-time connection.

**3. "What's the peak notification volume — triggered by what event? Is there a marketing campaign scenario we need to handle?"**
Why: 2 notifications per payment × 10K payment RPS = 20K notifications/s is manageable. A marketing blast to 10M users simultaneously is the fan-out problem. These need different designs.

**4. "What's the delivery SLA for OTP vs payment confirmations vs marketing?"**
Why: OTP SLA (<30s) drives the need for a dedicated critical queue. Payment confirmation SLA (<5s) drives queue consumer count. Marketing SLA (minutes) allows throttled processing. If all three use the same SLA, you might simplify.

**5. "Is there a user preference system for notifications — can users opt out of specific types or channels?"**
Why: GDPR requires opt-out for marketing. Opt-out adds a preference lookup per notification. Need to decide if this blocks the notification or is best-effort. Also: OTP and fraud alerts must NOT be opt-outable.

---

## User Stories to Map Before Designing

**Story 1: Payment received notification**
> Bob receives £25 from Alice. Within 3 seconds, Bob's phone shows a push notification: "You received £25.00 from Alice Smith." He gets an email confirmation 2 seconds later. Bob can't opt out of payment notifications.

**Story 2: OTP login**
> Carol tries to log in to NeoBank on a new device. She's asked for an OTP sent to her phone. She receives an SMS within 10 seconds with a 6-digit code. If she doesn't enter it within 5 minutes, it expires.

**Story 3: Fraud alert**
> Dave's card is blocked due to suspicious activity. Within 2 seconds, he gets a push notification: "Your NeoBank card has been temporarily blocked. Tap to review." This cannot be disabled in preferences.

**Story 4: Marketing campaign**
> NeoBank launches a cashback campaign and wants to notify all 10M users. A notification admin schedules the campaign for 10:00 AM. The system fans out to all users over ~30 minutes. Users who have opted out of marketing don't receive it.

**Story 5: Duplicate prevention (SQS retry)**
> A payment notification is successfully sent to Eve. The Notification Service crashes before deleting the SQS message. The message reappears and the service tries to process it again. The idempotency key prevents a duplicate notification.

---

## The 3 Most Likely Interviewer Questions

**Q1: "How do you prevent OTP notifications from being delayed by a marketing campaign blast?"**
Strong answer: "This is the head-of-line blocking problem, and it's the most important design decision in a notification system. My solution is separate queues per priority tier: a Critical SQS FIFO queue for OTP and fraud alerts, a Transactional queue for payment notifications, and a Marketing queue for campaigns. Each has dedicated, independently-scaled consumers. When a marketing campaign sends 10M messages to the Marketing queue, those consumers are fully occupied — but the Critical queue consumers are completely unaffected. An OTP request goes into the Critical queue and is picked up by a Critical consumer immediately, regardless of what's happening in the Marketing queue. I'd also throttle Marketing queue consumers to a rate of 1,000 sends/s, preventing them from monopolizing provider rate limits."

**Q2: "How do you prevent sending the same notification twice?"**
Strong answer: "SQS guarantees at-least-once delivery — this means the same message can be delivered multiple times if the consumer crashes before deleting it, or during network partitions. My deduplication strategy: I compose an idempotency key from {event_id}_{user_id}_{channel} — for example, 'pay_01HXYZ_usr_456_PUSH'. Before sending, I do an INSERT INTO notifications with a UNIQUE constraint on this key. If it returns 0 rows affected, the notification was already processed — I skip it. This is atomic and durable (survives service restarts). I also use SQS FIFO for the critical queue, which provides 5-minute dedup by message ID as an additional layer."

**Q3: "What are the different delivery guarantees for push, email, and SMS, and how do you handle failures?"**
Strong answer: "Each channel has different semantics. For push: I use at-most-once — once I hand the message to APNs/FCM, I don't retry at the application level. If the device is offline, APNs/FCM queues it internally for up to 4 weeks. Application-level retries would cause duplicate push notifications, which is a worse UX than a missed one. For email: at-least-once with deduplication. SMTP is reliable but sometimes fails transiently. I retry with exponential backoff (5 retries, 1s/2s/4s/8s/16s). The idempotency key prevents the email provider from delivering twice. For SMS: at-least-once, limited to 3 retries. SMS is expensive (~£0.05 per message) so I cap retries. After 3 failures, I escalate to in-app notification and alert on-call. For OTP specifically, I also add a fallback: if SMS fails, prompt the user to use the in-app authenticator."

---

## Weak Answer vs Strong Answer

### Topic: SQS vs Kafka for notifications

**Weak answer:**
> "I'd use Kafka for notifications because it's scalable and provides strong guarantees."

Why it's weak: Doesn't explain why Kafka's specific features (log replay, consumer groups, high throughput) are needed for notifications. Shows pattern-matching ("Kafka = scalable") without reasoning. Will immediately draw the question: "Why not SQS?"

**Strong answer:**
> "I'd use SQS with SNS fan-out. Here's my reasoning: notifications don't need log replay — if we miss a marketing notification during an outage, we don't need to replay it; it's simply not sent. SQS's visibility timeout gives us retry semantics. DLQ handles permanently failing messages. SNS routes events to the appropriate priority queue automatically. Kafka's additional capabilities — log compaction, multiple consumer groups reading the same log offset — don't apply here. Operationally, SQS is fully managed and requires zero cluster administration. I'd only switch to Kafka if we needed multiple independent teams to consume the same notification stream and replay from arbitrary offsets — for example, if an analytics team needed to reprocess all notifications from the last week for attribution modeling."

---

### Topic: Priority queue design

**Weak answer:**
> "I'd add a priority field to the notification table and sort by it."

Why it's weak: "Sort by priority" in a database-backed queue is a full-table scan or requires complex indexing. This doesn't solve the problem — OTPs in PostgreSQL will still wait behind 5M marketing rows. Database queues at 20K notifications/s have serious performance issues.

**Strong answer:**
> "Database-backed queues with priority sorting break down at scale — you'd be doing indexed reads on millions of rows with concurrent deletes, which creates lock contention and hot spots. The right solution is separate SQS queues per priority tier. A CRITICAL queue processes OTP and fraud alerts — I allocate 50 consumers always running. A TRANSACTIONAL queue handles payment notifications — 100 consumers that autoscale. A MARKETING queue processes campaigns — 20 throttled consumers that respect provider rate limits. The separation is physical: a marketing backlog of 10M messages literally cannot interfere with the critical queue. The routing from events to queues is done by SNS subscriptions with filter policies — zero code."

---

## Key Numbers to Memorize

| Metric | Value | Context |
|--------|-------|---------|
| Peak notifications/s | ~20,000 | 10K payment RPS × 2 (sender + receiver) |
| OTP delivery SLA | < 30 seconds | End-to-end including SMS provider |
| OTP alert threshold | > 10 seconds in queue | Internal alarm before SLA breach |
| Push success rate | 85-90% | Device offline, expired tokens |
| SMS cost (Twilio) | ~£0.03–£0.10/message | Drives retry cap (max 3 retries) |
| SMS max retries | 3 | After 3 failures → escalate to in-app |
| Email max retries | 5 | Exponential backoff |
| SQS message retention | 4 days (default), up to 14 days | How long failed messages are retried |
| SQS FIFO dedup window | 5 minutes | Application-level dedup needed beyond this |
| Marketing consumer rate | 1,000/s | Throttled to avoid provider rate limits |

---

## Fintech-Specific Gotchas

**1. OTP SMS bombing is a real attack vector**
Attackers can programmatically trigger OTP requests for a victim's number, causing hundreds of SMS messages. Mitigation: rate limit to 5 OTP SMS per 15 minutes per phone number. Store counter in Redis with 15-minute TTL. After 5 attempts: block further SMS, show in-app message to contact support.

**2. Opt-out != unsubscribe from everything**
GDPR opt-out applies to marketing communications. OTP, fraud alerts, and security notifications are NOT optional — they're required for the service to function and for regulatory compliance. The preference system must enforce this distinction at the application layer.

**3. Expired device tokens cause silent failures**
When a user uninstalls the app or the OS rotates the push token, old tokens become invalid. APNs/FCM return specific error codes (UNREGISTERED, InvalidRegistration) that you must handle by deactivating the token in the DB. Otherwise, you're sending millions of pushes to dead tokens, wasting resources.

**4. Email bounce rate affects deliverability**
If your bounce rate exceeds ~2%, email providers (SES, SendGrid) flag your domain as a spam source, and future emails go to spam. Implement bounce handling: on hard bounce → immediately suppress that address. On complaint → suppress immediately. Track bounce rate as a key metric.

**5. Notification content is financial data**
Payment notification content ("You received £1,000 from John Smith") is sensitive. Store it encrypted at rest. Apply data retention policies — delete notification content after 90 days (retain metadata for audit). GDPR right to erasure applies.

**6. Timezone-aware scheduling for marketing**
"Send at 10 AM" means different things for users in London, New York, and Tokyo. Marketing campaigns must respect user timezones. Store user preferred timezone in preferences. Scheduling logic must fan out with per-user send timestamps.

---

## Common Overengineering Traps

| Trap | Why it's tempting | Why to avoid it |
|------|------------------|-----------------|
| Kafka for notification events | "High throughput!" | SQS/SNS handles the load. Kafka adds cluster management for no benefit. |
| Separate service per channel | "Independent scaling!" | Push/email/SMS senders are thin wrappers. Keep them in-process modules. |
| Custom WebSocket push instead of APNs/FCM | "More control!" | APNs/FCM handle billions of devices. Replacing them means managing persistent connections for 10M devices. |
| ML optimal-send-time prediction | "Better engagement!" | Product optimization, not infrastructure. Delivers notifications correctly first. |
| Event Sourcing for notification state | "Full audit trail!" | Simple status column covers the use case. Notification history table provides the audit trail. |
| Priority field in single queue | "Simpler!" | SQS has no native priority. Single queue = marketing blocks OTPs. Separate queues are the correct solution. |

---

## How to Structure Your Verbal Explanation

**Minute 0–2:** Decompose the problem
> "A notification system has three core challenges: priority separation (OTP can't wait behind marketing), scale fan-out (10M users for a campaign), and deduplication (don't notify twice). Let me ask a few questions to confirm scope..."

**Minute 2–12:** Requirements
> "OTP SLA <30s, payment notifications <5s, marketing <30min. Channels: push, email, SMS. Peak 20K notifications/s during payment spikes. GDPR opt-out for marketing, non-opt-outable for OTP and fraud."

**Minute 12–28:** High-level design
> "The critical insight is separate queues per priority. Let me draw this. An SNS topic receives all payment/fraud events and routes to the appropriate SQS queue. The Critical queue is FIFO — dedicated 50 consumers, always available for OTP and fraud alerts. The Transactional queue has 100 consumers. The Marketing queue has 20 throttled consumers. Why SQS not Kafka? Notifications don't need replay. SQS gives me DLQ, visibility timeout for retry, FIFO mode for ordering, and SNS fan-out. That's everything I need..."

**Minute 28–38:** Low-level design
> "Dedup strategy: idempotency key = event_id + user_id + channel, UNIQUE constraint in the notifications table. Retry strategy: push = platform handles it; email = 5 retries with exponential backoff; SMS = 3 retries (cost limit). Preference service uses Redis cache with 5-minute TTL — avoids DB hit on every notification..."

**Minute 38–48:** Resilience
> "If the SMS provider is down: Critical queue messages retry up to 3 times, then DLQ. Alert fires. Fallback: in-app OTP. If marketing queue backs up: alert on queue depth > 100K. Scale consumers up. Marketing SLA is 30 minutes — we have time. If dedup key collision: notification already sent — skip without error..."
