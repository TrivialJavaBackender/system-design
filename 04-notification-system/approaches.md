# Notification System — Approaches

## Decision 1: Message Broker Choice

### Option A: SQS/SNS (Recommended)
**How it works:** SNS receives events and fans them out to multiple SQS queues (per priority tier). SQS consumers process notifications. Built-in DLQ, visibility timeout for retry, and FIFO mode for ordering.

**Pros:**
- Fully managed — no cluster to operate
- Built-in DLQ for failed messages
- FIFO mode for CRITICAL queue (ordering guarantee)
- Scales automatically with load
- SNS fan-out to multiple queues with no code
- Per-message delay for scheduled notifications

**Cons:**
- Maximum message size 256KB (sufficient for notifications)
- No log replay (unlike Kafka) — but notifications don't need replay
- Message retention: 4 days max (fine for notifications)

**When to choose:** Always, for a notification system at this scale. SQS is the right tool.

**Real-world examples:** Airbnb, Lyft, Netflix all use SQS/SNS for notification pipelines.

**NeoBank interview recommendation:** THIS is the answer for notifications. If you say "Kafka" without justification, expect to be challenged. Kafka's additional capabilities (replay, log compaction) are irrelevant for notifications.

---

### Option B: Kafka
**How it works:** Payment events published to Kafka topics. Notification consumers subscribe and process messages.

**Pros:** High throughput, log replay, multiple independent consumer groups.
**Cons:** Requires Kafka cluster management (or MSK at extra cost), Kafka schema registry, consumer lag monitoring. Overkill for notifications.

**When to choose:** If you need to replay notification history (e.g., reprocess 1 week of notifications after a bug fix). Even then, SQS with a 14-day retention window might suffice.

**NeoBank interview recommendation:** OVERKILL. Mentioning Kafka without justification signals pattern-matching. Say: "I considered Kafka but SQS/SNS gives us all the fan-out and retry capabilities we need. I'd choose Kafka only if we needed log replay — which notifications don't require."

---

### Option C: RabbitMQ
**How it works:** Message broker with routing via exchanges. Dead letter exchanges for retry.

**Pros:** Flexible routing rules. Good for complex routing logic.
**Cons:** Requires self-management (or CloudAMQP). More operationally complex than SQS. Less standard in cloud-native stacks.

**NeoBank interview recommendation:** Acceptable but SQS is simpler and more cloud-native. Choose SQS.

---

## Decision 2: Priority Queue Design

### Option A: Separate queues per priority tier (Recommended)
**How it works:** Three SQS queues: CRITICAL (OTP, fraud), TRANSACTIONAL (payments), MARKETING (promotions). Each has dedicated consumers with different concurrency and rate limits.

**Pros:**
- OTP processing is never blocked by marketing queue buildup
- Independent scaling per tier (scale MARKETING consumers only during campaigns)
- Different visibility timeouts per tier (CRITICAL: 30s, MARKETING: 5min)
- Different DLQ policies

**Cons:**
- More queues to manage (3 vs 1)
- Message routing logic in the event publisher

**NeoBank interview recommendation:** This is the right design. Separate queues are the key insight for this topic. If you propose a single queue, expect immediate challenge.

---

### Option B: Single queue with priority field
**How it works:** All notifications in one SQS queue. Consumer checks priority field and processes CRITICAL first.

**Pros:** Simpler — fewer queues.
**Cons:** SQS doesn't natively support priority. CRITICAL messages can be blocked behind 1M marketing messages. You'd need to implement priority logic in the consumer, which is complex and still doesn't prevent head-of-line blocking.

**NeoBank interview recommendation:** WRONG. Cannot guarantee OTP SLA if the same queue has marketing messages. Reject this approach explicitly.

---

### Option C: 2 queues (CRITICAL and NON-CRITICAL)
**How it works:** CRITICAL queue for OTP/fraud, NON-CRITICAL for everything else.

**Pros:** Simpler than 3 queues. Still protects critical path.
**Cons:** Transactional and marketing messages share a queue — during a marketing campaign, payment notifications could be delayed.

**NeoBank interview recommendation:** Acceptable MVP. Mention that you'd add a third tier for marketing to isolate the fan-out problem.

---

## Decision 3: Deduplication Strategy

### Option A: Idempotency key in DB (Recommended)
**How it works:** Compose an idempotency key from `{event_id}_{user_id}_{channel}`. Before sending, INSERT INTO notifications with UNIQUE constraint on idempotency_key. If duplicate → skip.

**Pros:** Durable (survives service restarts). Simple to reason about. No external dependency.

**Example:**
```sql
-- On each notification attempt:
INSERT INTO notifications (idempotency_key, user_id, ...)
VALUES ('pay_01HXYZ_usr_456_PUSH', ...)
ON CONFLICT (idempotency_key) DO NOTHING;

-- If 0 rows inserted → already processed → skip sending
```

**Cons:** One extra DB write per notification (before sending). Acceptable overhead.

**NeoBank interview recommendation:** This is the right approach. Simple, durable, correct.

---

### Option B: Redis deduplication with TTL
**How it works:** SET idempotency_key NX EX 86400 (24h). If SET fails → already processed.

**Pros:** Faster than DB write (sub-millisecond).
**Cons:** Redis is volatile — if Redis restarts without persistence, deduplication state is lost and notifications could be sent again. Not suitable as the only dedup mechanism.

**NeoBank interview recommendation:** Use Redis as a fast-path cache for dedup (check Redis first). Fall back to DB if Redis misses. But DB is the authoritative dedup store.

---

### Option C: SQS FIFO message deduplication
**How it works:** SQS FIFO queues support 5-minute message deduplication by message ID.

**Pros:** Zero code. Built-in.
**Cons:** Only 5-minute deduplication window. Network retries hours later won't be deduped. Only works within FIFO queues (not Standard).

**NeoBank interview recommendation:** Use for the CRITICAL queue (FIFO mode). Supplement with DB-based dedup for the full window.

---

## Decision 4: Retry Strategy (Per Channel)

### Push Notifications (At-most-once with limited retry)
**How it works:** Send to APNs/FCM. If device is offline, the platform queues for up to 4 weeks (configurable). Don't retry at the application level — the platform handles delivery.

**Why at-most-once:** Two push notifications for the same payment ("You received £10.50" × 2) is confusing. Once sent to APNs/FCM, trust the platform.

**NeoBank interview recommendation:** Retry at platform level only. Application-level retries = duplicate push notifications.

---

### Email (At-least-once with deduplication)
**How it works:** Send via SES/SendGrid. If provider returns 5xx, retry with exponential backoff (1s, 2s, 4s, max 5 retries). Provider may redeliver — idempotency key prevents duplicate sends.

**Retry schedule:** Retry 1s → 2s → 4s → 8s → 16s → DLQ.

**NeoBank interview recommendation:** Email retry is safe with dedup. Standard exponential backoff.

---

### SMS (At-least-once, expensive — limit retries)
**How it works:** Send via Twilio. If provider fails, retry up to 3 times. Each retry costs money. After 3 failures, escalate to email if available.

**Max retries:** 3 (SMS is expensive, ~£0.05 per message).
**Fallback:** If SMS fails for OTP → notify user in app to use app-based OTP.

**NeoBank interview recommendation:** Limit SMS retries to 3. Add explicit cost tracking. Mention fallback channel.

---

## Decision 5: Fan-out Strategy for Bulk Notifications

### Option A: Event-triggered fan-out (Recommended for transactional)
**How it works:** Payment event → Notification Service determines which users to notify → sends per-user notifications.

**Pros:** Simple. Each payment notification is one event → 2 notifications (sender, receiver).
**When to choose:** Any 1:few notification (1 event → <10 recipients).

---

### Option B: Batch fan-out (For marketing campaigns)
**How it works:** Marketing system creates a campaign targeting 5M users. Fan-out service reads user segments in pages of 1000, publishes one notification per user to Marketing Queue.

**Why batching:** Inserting 5M SQS messages at once saturates the producer. Page-based fan-out at 1K/s takes ~1.4 hours — well within marketing SLA (30 minutes max is achievable with 10K/s).

**Key concern: rate limiting for marketing sends**
- Marketing SQS consumers throttled to 1,000 sends/second per channel
- Prevents SMS cost explosion and email provider throttling

**NeoBank interview recommendation:** For marketing, always use paginated fan-out with throttled consumers. Never publish all messages in a tight loop.

---

## Decision 6: Template Storage and Rendering

### Option A: Templates in code (config files) with in-process rendering (Recommended)
**How it works:** Notification templates are YAML/JSON files in the service repo. Rendering is a pure function: `render(template_id, vars) → string`.

**Pros:** Templates versioned with code. No extra service call. Sub-millisecond rendering.
**Cons:** Updating a template requires a deployment.

**NeoBank interview recommendation:** Start here. Template changes are infrequent. Deployment for template updates is acceptable.

---

### Option B: Templates in database with hot reloading
**How it works:** Templates stored in PostgreSQL. Service loads templates into memory at startup and reloads every 5 minutes.

**Pros:** Business users can update templates without a deployment.
**Cons:** Adds complexity. Cache invalidation. Template syntax errors could cause runtime failures.

**NeoBank interview recommendation:** Worth the complexity if marketing/ops teams update templates frequently without engineering involvement. Otherwise, start with config files.

---

### Option C: Dedicated template service
**How it works:** Separate microservice that handles template storage and rendering. Called per notification.

**Pros:** Independent scaling.
**Cons:** Extra network call per notification. At 20K notifications/s, adds 20K extra service calls/s.

**NeoBank interview recommendation:** OVERENGINEERING. Template rendering is a pure function — no reason to make it a separate service.
