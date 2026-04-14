# Interview Structure & Strategy

This document covers how to run a NeoBank system design interview from first sentence to last — YOU lead, the interviewer follows.

---

## The Golden Rule

**You are the architect presenting to stakeholders — not a student answering questions.**

Start by saying: "Let me make sure I understand the scope, then I'll walk you through my design." Then drive through the 4 phases below. The interviewer will ask questions — answer concisely and keep moving.

---

## Time Allocation (60-minute interview)

```
Phase 1 — Requirements        10–15 min   ████████░░░░░░░░░░░░░░░░
Phase 2 — High Level Design   15–20 min   ████████████░░░░░░░░░░░░
Phase 3 — Low Level Design    10–15 min   ████████░░░░░░░░░░░░░░░░
Phase 4 — Resilience & Ops     8–10 min   ██████░░░░░░░░░░░░░░░░░░
Buffer / Q&A                   5 min      ███░░░░░░░░░░░░░░░░░░░░░
```

**Hard rule:** At the 30-minute mark, you must have a complete HLD on the board — even if rough. Never be in HLD at minute 40.

---

## Phase 1 — Requirements (10–15 min)

### Your opening statement (say this verbatim or close to it)
> "Before I start designing, let me decompose the problem and confirm scope. I'll ask a few questions, then state my assumptions and requirements so we're aligned."

### How to decompose a one-sentence prompt

The interviewer gives you: *"Design how NeoBank clients order a physical card until activation."*

**Step 1 — Identify sub-processes (say these out loud):**
- Card ordering (user initiates request)
- Card manufacturing (vendor integration)
- Shipping / delivery tracking
- Card activation (user action)
- Edge cases: lost card, address change, re-issue

**Step 2 — Ask the RIGHT questions (these show seniority):**

#### Scale questions
- "How many active users do we have? How many card orders per month?"
- "What's the peak rate — are there campaigns that spike volume?"
- "What's the expected latency for critical flows like payment authorization?"

#### User flow questions
- "What does the activation flow look like — PIN entry, app tap, first transaction?"
- "Can the user change their delivery address after the card is dispatched?"
- "What happens if the card doesn't arrive within the expected window?"

#### Partner/vendor questions
- "Do we use third-party card manufacturers and logistics partners, or do we own that?"
  *(If yes → you don't design card manufacturing or logistics infra — just integration points)*
- "Which card networks do we support — Visa, Mastercard, both?"

#### Edge case questions
- "What if the card is lost or stolen during delivery?"
- "What's the maximum number of re-issues a user can request?"
- "Do we need to support virtual cards alongside physical?"

### What to avoid in Phase 1
- DO NOT ask "What consistency model should I use?" — that's your call to make, not theirs
- DO NOT spend more than 2 minutes on any single question
- DO NOT start designing before you've stated your requirements list

### Output: State your requirements before moving on

> "Based on that, here's what I'll design for. Functional: [list]. Non-functional: [numbers]. Assumptions: [list]. Any corrections before I proceed?"

**Functional requirements template:**
```
- Users can [action]
- System must [behavior]
- [Partner/vendor] integration for [capability]
```

**Non-functional requirements template (always include numbers):**
```
- Scale: X DAU, Y RPS peak
- Latency: P99 < Z ms for [critical path]
- Availability: 99.99% for [payment flow], 99.9% for [non-critical]
- Durability: no financial data loss
- Consistency: strong consistency for [money movement], eventual for [notifications]
```

---

## Phase 2 — High Level Design (15–20 min)

### Your opening statement
> "Let me draw the end-to-end flow first, then I'll call out the key technology decisions."

### The HLD discipline

**Rule: Draw the diagram FIRST, narrate SECOND.**

Start with boxes and arrows on the board. Then walk through them. Never narrate without a visual — the interviewer can't follow pure speech.

**Minimum HLD components to show:**
1. Client (mobile app)
2. API Gateway / Load Balancer
3. Core service(s) — keep count minimal and justified
4. Database(s)
5. External integrations (card networks, vendors)
6. Async communication channel if needed (queue/broker)

### Microservice discipline

**Ask yourself before adding a service:** "Can this responsibility live in an existing service without significant coupling?"

- If yes → don't add a new service
- If no → add it, but justify: "I'm splitting this out because [it has independent scaling needs / different team ownership / different failure isolation requirements]"

**Typical NeoBank-scale service count:**
- Simple topic (e.g., notifications): 2–3 services
- Medium topic (e.g., payments): 3–5 services
- Complex topic (e.g., fraud): 3–4 services + external ML platform

### Technology choice pattern (always do this)

For every major technology decision, offer 2 options, pick one, justify it. Example:

> "For the database, I have two options: PostgreSQL or Cassandra. PostgreSQL gives me strong consistency, ACID transactions, and complex query support — which matters here because I need atomic balance updates. Cassandra gives me higher write throughput and multi-region writes, but I'd lose transactions. At our scale of 10K RPS writes, PostgreSQL handles this comfortably with read replicas. I'll go with PostgreSQL."

**Never say "it depends" without completing the sentence:**
- "It depends on X — and in our case X is Y, so I'll choose Z."

### Key technology defaults for NeoBank interviews

| Decision | Default pick | Upgrade only if |
|----------|-------------|-----------------|
| Database | PostgreSQL | >50K writes/s or multi-region active-active |
| Message queue | SQS/SNS | Need log replay, >10K msg/s, multiple consumer groups |
| Communication | REST | Internal latency-critical calls → gRPC |
| Caching | Redis | Simple cases → in-memory with TTL |
| Storage pattern | CRUD + audit log | Full temporal query need → Event Sourcing |

### Placement of load balancers
- Always show an API Gateway / ALB in front of public-facing services
- Mention: "I'll put a load balancer here for horizontal scaling and health checking"
- Internal services communicate directly (no LB needed for every hop)

---

## Phase 3 — Low Level Design (10–15 min)

### Your opening statement
> "Now let me go deeper on the critical path — the APIs, data schemas, and security."

### APIs (show 2–3 key endpoints, not all of them)

For each endpoint show:
```
POST /v1/payments
Authorization: Bearer {jwt}
Idempotency-Key: {uuid}

Request:
{
  "from_account_id": "acc_123",
  "to_account_id": "acc_456",
  "amount": 10000,        // always in minor units (pence, cents)
  "currency": "GBP",
  "reference": "Dinner split"
}

Response 200:
{
  "payment_id": "pay_789",
  "status": "AUTHORIZED",
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Fintech API rules:**
- Always use minor units (integers) for money — never floats
- Always include Idempotency-Key header
- Always return a stable resource ID for polling/webhook

### Data schemas (show the critical tables)

Show field types, not just field names:
```sql
CREATE TABLE payments (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idempotency_key UUID UNIQUE NOT NULL,
  from_account  UUID NOT NULL REFERENCES accounts(id),
  to_account    UUID NOT NULL REFERENCES accounts(id),
  amount        BIGINT NOT NULL CHECK (amount > 0),  -- minor units
  currency      CHAR(3) NOT NULL,
  status        VARCHAR(20) NOT NULL,  -- PENDING, AUTHORIZED, SETTLED, FAILED
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Fintech schema rules:**
- Money = `BIGINT` (minor units) or `NUMERIC(19,4)` — never `FLOAT` or `DOUBLE`
- IDs = `UUID` (not sequential integers — avoids enumeration attacks)
- Timestamps = `TIMESTAMPTZ` (timezone-aware)
- Status = constrained `VARCHAR` or `ENUM` — never free text

### Security (always cover this — interviewers notice if you skip it)

**Authentication:** "All API calls require a JWT bearer token. The API Gateway validates the token signature before routing."

**Authorization:** "Services check that the authenticated user owns the resource they're acting on. Payment service verifies from_account belongs to the calling user."

**Encryption:**
- "All data encrypted in transit with TLS 1.2+."
- "PII and card data encrypted at rest using AES-256."
- "PAN (card number) stored as a token — raw PAN never hits our database."

**PCI-DSS callout:** "Card data handling is PCI-DSS scoped. Card numbers are tokenized via a dedicated vault service — none of our application services ever see the raw PAN."

---

## Phase 4 — Infrastructure, Monitoring & Resilience (8–10 min)

### Your opening statement
> "Let me cover how this system stays healthy under load and recovers from failures."

### Environments
> "We support three environments: dev, staging, prod. Staging mirrors prod configuration and is used for load testing before releases."

### Monitoring strategy (be specific — avoid "we'd add metrics")

Say: "I'd instrument three layers:"

1. **Business metrics:** payment success rate, P99 authorization latency, failed transaction volume by reason code
2. **Service metrics:** RPS, error rate, P50/P95/P99 latency per endpoint
3. **Infrastructure metrics:** CPU, memory, DB connection pool utilization, queue depth

**Alerting:** "Alert on: payment success rate dropping below 99.9%, P99 latency exceeding 500ms, queue depth growing beyond 1000 messages."

**Dashboards:** "A real-time dashboard showing: transaction volume, success/failure split, top error codes, latency percentiles."

### Failure modes and mitigations (always name specific failure modes)

Structure: "If [component] fails, [what breaks], [how we detect it], [how we recover]."

Examples:
- "If the payment service crashes mid-transaction: the DB transaction rolls back atomically. Idempotency key prevents duplicate processing on retry. We detect via health check failure. Recovery: auto-restart via ECS/K8s."
- "If the database is slow: timeouts cascade to the API. We detect via P99 latency alert. Mitigation: circuit breaker opens, returns 503, clients retry with backoff."
- "If the message queue fills up: downstream consumers are slow. We detect via queue depth alert. Mitigation: scale consumers horizontally."

### Circuit breaker pattern (mention proactively)
> "For calls to external systems like card networks, I'd put a circuit breaker in place. If error rate exceeds 50% in 10 seconds, the circuit opens, we fail fast and queue the request for retry."

### Retries
> "Retries use exponential backoff with jitter. Financial operations are idempotent so retry is safe. Max 3 retries before DLQ."

### Success / failure criteria

**Success:** "Payment authorization P99 < 300ms, success rate > 99.9%, zero double-charges."
**Failure signal:** "Success rate drops below 99%, P99 > 1s, or double-charge detected in reconciliation."

---

## Verbal Communication Guide

### The "finish before you move" rule

Never start a new topic without completing the current one. Use explicit transition phrases:

- "That completes the requirements. Now let me move to the high-level design."
- "I've covered the core flow. Let me now go deeper on the data model."
- "The happy path is clear. Let me walk through the failure scenario."

### Signposting (say where you are)

Every 5 minutes, say something like:
> "I'm now finishing up the HLD. I'll move to APIs and data schemas next, then cover resilience."

This shows you have a plan and manages time expectations.

### Handling "what about X?" questions from the interviewer

Two options depending on context:
1. **If X is important:** "Good point — let me add that now." Handle it, then resume.
2. **If X is a rabbit hole:** "Great question — I'll flag it as a consideration and come back after I finish the core flow." Don't get derailed.

### If you're stuck

Never go silent for more than 10 seconds. Say:
> "Let me think about this for a moment — the key constraint here is [X], so I'm weighing [Y] against [Z]..."

Narrating your thinking process IS the answer. The interviewer wants to see how you reason, not just what conclusion you reach.

### Ending the interview

Don't wait for the interviewer to wrap up. At the 55-minute mark, say:
> "I've covered the end-to-end design, key tradeoffs, and resilience. Is there any specific area you'd like to go deeper on?"

---

## Cheat Sheet: Questions to Ask Per Domain

| If the topic is about... | Ask about... |
|--------------------------|-------------|
| Payments | Card network (Visa/MC)? Real-time or batch settlement? Refunds in scope? |
| Fraud | Synchronous block or async review? False positive tolerance? Manual review team? |
| FX / Rates | Rate providers (Bloomberg, Reuters)? Spread policy? Mid-transaction rate change? |
| Notifications | Channels (push/email/SMS)? Marketing vs transactional? User preferences/opt-out? |
| Wallet/Balance | Multiple currencies? Joint accounts? Interest accrual? |
| Limits | Per-card vs per-account vs global? Spend limits vs velocity limits? Merchant category limits? |

---

## Anti-Patterns to Avoid

| What NOT to do | Why it fails | What to do instead |
|---------------|-------------|-------------------|
| "I'd use Kafka for this" without justification | Signals pattern-matching, not reasoning | "I considered Kafka but SQS suffices here because..." |
| "We could use CQRS" for a basic read/write system | Overengineering flag | CRUD with a read replica |
| Designing 8 microservices for a simple domain | Complexity without benefit | 2–3 services with clear boundaries |
| "It depends" as a final answer | Evasive, shows lack of decision-making | "It depends on X — in our case X is Y, so I choose Z" |
| Skipping the security section | Shows incomplete thinking | Always mention auth, authz, encryption, PCI if relevant |
| Spending 40 min on HLD with no LLD | Poor time management | Enforce phase timers |
| Waiting for the interviewer to prompt "what about resilience?" | Passive, requires guidance | Lead: "Now let me cover failure modes..." |
