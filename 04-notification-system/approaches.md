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

### Option D: Apache Pulsar
**How it works:** Unified messaging and streaming platform. Supports both competing-consumer (queue semantics, like SQS) and fan-out (stream semantics, like Kafka) on the same topic. Tiered storage automatically offloads old messages to S3.

**Pros:**
- Priority queue natively: Pulsar supports topic priority levels — CRITICAL topic consumers get higher scheduling priority over MARKETING topic consumers, within the same broker
- Delayed message delivery: schedule a notification at exactly 10:00 AM without a separate scheduler service — `producer.sendAsync(msg, deliverAfter=30min)`
- Unified queue + stream: analytics team and notification team consume the same event stream independently
- Tiered storage: marketing campaigns generate millions of messages — old messages automatically moved to S3 at near-zero cost

**Cons:**
- Complex to operate: brokers + Apache BookKeeper + ZooKeeper — three subsystems
- Less mature than SQS/Kafka ecosystem
- No managed cloud service equivalent to SQS (Astra Streaming by DataStax exists but less common)

**When to choose:** If you need native message scheduling (deliver at time T) and both queue and stream semantics on the same infrastructure. Also compelling if you want to replace both SQS and Kafka with one system.

**NeoBank interview recommendation:** A legitimate alternative. In practice, SQS + delayed message delivery covers the scheduling need. Mention Pulsar if asked "are there alternatives to SQS for this?"

---

### Option E: Redis Streams
**How it works:** Redis data structure providing a persistent log (`XADD`, `XREADGROUP`, `XACK`). Each notification event is added to a stream. Multiple consumer groups (push sender, email sender, SMS sender) read independently. Failed messages (not acknowledged) are redelivered automatically.

**Pros:**
- Already in your stack: Redis is used for preference caching — zero new infrastructure
- Sub-millisecond event delivery
- Consumer groups: push, email, and SMS consumers each have independent offsets
- Persistent within memory limits
- Pending entries list: tracks unacknowledged messages for retry

**Cons:**
- Memory-limited: at 20K notifications/s, each message ~1KB → 20MB/s → 1.7TB/day uncompressed — must trim aggressively (e.g., keep last 1 hour)
- No DLQ: failed messages must be handled manually (move to a separate dead-letter stream)
- Single Redis shard for a stream is a bottleneck at very high throughput

**When to choose:** For lower-volume notification pipelines or intra-service communication within the notification domain. Not suitable as the primary message bus at 20K notifications/s due to memory constraints.

**NeoBank interview recommendation:** Mention as a lightweight alternative within the notification service internal pipeline. Not a replacement for SQS at 20K/s throughput.

---

### Option F: NATS JetStream
**How it works:** NATS with JetStream persistence. Ultra-low latency (<1ms). Single binary. At-least-once delivery with consumer groups and message acknowledgment.

**Pros:**
- Lowest latency of any option: sub-millisecond even at high load
- Simple to operate: single binary, no external dependencies (no ZooKeeper, no BookKeeper)
- Supports both push and pull consumers
- Subject-based routing with wildcards: `notify.critical.>`, `notify.marketing.>`

**Cons:**
- Smaller ecosystem and community than Kafka or SQS
- No managed cloud service
- Less battle-tested at very high scale (millions of messages/s)

**When to choose:** For latency-sensitive notification delivery where sub-millisecond matters — OTP delivery path where every millisecond counts. NATS JetStream can bridge the gap between receiving the OTP event and delivering to the SMS sender faster than SQS.

**NeoBank interview recommendation:** Interesting for the CRITICAL queue path only. Operational simplicity is a genuine advantage. Niche — mention if asked about ultra-low latency messaging alternatives.

---

### Option G: Google Cloud Pub/Sub
**How it works:** Fully managed messaging on GCP. Topics with multiple subscriptions. Scales automatically. At-least-once delivery. Dead-letter topics, message ordering per key.

**Pros:** Fully managed (like SQS but on GCP). Ordering keys (like SQS FIFO). Push subscriptions (Pub/Sub POSTs to your HTTP endpoint).
**Cons:** GCP-only. Higher latency than SQS. Billing by byte volume.

**NeoBank interview recommendation:** Functionally equivalent to SQS/SNS for this use case. Choose based on cloud provider. If on GCP, Pub/Sub is the right answer.

---

### Option H: Azure Service Bus
**How it works:** Microsoft's managed messaging service. Topics with subscriptions (SNS fan-out equivalent). Queues with dead-lettering. Message sessions for ordering. Built-in deduplication (like SQS FIFO) with MessageId.

**Pros:** Fully managed on Azure. Sessions provide strict ordering. 80GB queue size. Built-in deduplication within a configurable window.
**Cons:** Azure-only. Higher cost than SQS at high volume.

**NeoBank interview recommendation:** The right answer if on Azure. Same pattern as SQS/SNS — Topics (like SNS) fan out to Queues (like SQS).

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

---

## Decision 7: Notification Storage Database

### Option A: PostgreSQL (Recommended)
**How it works:** `notifications` table with idempotency_key UNIQUE constraint, status column, retry_count. Full ACID for deduplication and status updates.

**NeoBank interview recommendation:** Right answer for the primary notification store.

---

### Option B: DynamoDB
**How it works:** Store each notification as a DynamoDB item. Partition key = `user_id`, sort key = `created_at` (for history queries). Global Secondary Index on `idempotency_key` for deduplication.

**Pros:**
- Scales horizontally automatically — at 20K writes/s, DynamoDB scales without configuration
- TTL attribute: automatically deletes notifications older than 90 days (GDPR data retention)
- No schema migration: add new notification types without ALTER TABLE
- Per-user notification history queries are efficient (partition key = user_id)

**Cons:**
- GSI on idempotency_key is eventually consistent by default — deduplication window has a lag
- Transactions: checking idempotency_key (GSI) and writing the notification in one atomic operation requires a TransactWriteItem — limited to 25 items
- Complex queries (e.g., "all PENDING notifications older than 5 minutes") require a scan or additional GSI

**When to choose:** If you expect notification volume to exceed 50K writes/s and don't want to shard PostgreSQL. DynamoDB auto-scaling handles this without configuration.

**NeoBank interview recommendation:** Valid at very high scale. The GSI consistency caveat for deduplication is a real concern — supplement with a PostgreSQL dedup table if using DynamoDB as the primary store.

---

### Option C: MongoDB
**How it works:** Each notification as a document. Flexible structure per notification type (OTP has different fields than marketing). Atlas MongoDB includes Time To Live indexes for automatic expiry.

**Pros:**
- Flexible schema: marketing notifications have campaign_id, A/B test variant; payment notifications have amount, counterparty — no NULL columns
- TTL index: `db.notifications.createIndex({ "created_at": 1 }, { expireAfterSeconds: 7776000 })`
- Rich update operators: `$push` to append delivery attempts without a separate table

**Cons:**
- Multi-document transactions needed for atomic deduplication — adds overhead
- Less familiar to most backend teams than PostgreSQL
- No native UNIQUE constraint enforcement across replica sets without a unique index + multi-document transaction

**When to choose:** If notification types vary greatly in structure and schema flexibility is valued over relational querying.

**NeoBank interview recommendation:** PostgreSQL with JSONB for notification metadata covers the schema flexibility need. No reason to introduce MongoDB unless the team is already running it.

---

## Decision 8: Preference Cache Strategy

### Option A: Redis with TTL (Recommended — already covered in architecture)
**NeoBank interview recommendation:** Standard choice. TTL=5min. DB fallback on miss.

---

### Option B: Memcached for preference cache
**How it works:** Simple key-value cache for user preferences. Key = `pref:{user_id}:{type}:{channel}`. Value = `enabled` or `disabled`. Set with TTL.

**Pros:**
- Simpler than Redis: no data structures needed for preference cache (just get/set)
- Multi-threaded: can use all CPU cores (Redis is single-threaded per shard)
- Lower memory overhead per entry than Redis

**Cons:**
- No persistence — cache is lost on restart (acceptable since DB is the source of truth)
- No data structures — cannot store complex preference objects without serialization
- No replication built-in

**When to choose:** If you already run Memcached for other use cases and don't need Redis for anything else. In practice, if you're using Redis for the preference TTL + deduplication, there's no reason to add Memcached.

**NeoBank interview recommendation:** Redis is already in the stack. No reason to operate both. Mention Memcached as a simpler alternative if Redis weren't present.

---

### Option C: Local L1/L2 cache hierarchy (Caffeine + Redis)
**How it works:** In-process Caffeine cache (L1) with 30-second TTL per JVM instance. On L1 miss: read from Redis (L2). On L2 miss: read from PostgreSQL. Write-through to both L1 and L2 on preference update.

**Pros:**
- L1 eliminates Redis round trips for hot preferences (users making many transactions quickly)
- At 20K notifications/s, 10 Notification Service instances → each instance serves 2K/s → many repeated user lookups → high L1 hit rate
- Reduces Redis load by ~80% (estimated based on request locality)

**Cons:**
- Up to 30-second stale window at L1 — if user opts out, they might receive 1-2 more notifications before L1 expires
- More complex invalidation: must clear both L1 (local) and L2 (Redis) on preference change

**When to choose:** At high notification volume where Redis becomes a hot spot. A Caffeine L1 cache is a JVM library — zero infrastructure cost.

**NeoBank interview recommendation:** Worth mentioning as a scaling optimization. The 30-second stale window is acceptable for preferences (opt-out takes effect within 30s). OTP notifications bypass the preference cache entirely.
