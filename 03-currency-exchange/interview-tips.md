# Currency Exchange — Interview Tips

## 5 Clarifying Questions to Ask (YOU lead this)

**1. "Is this FX for user-initiated exchanges (in-app), card payments in foreign currencies, or both?"**
Why: In-app exchanges have a two-step flow (quote → confirm). Card payments happen inline during authorization (<300ms). They have different latency constraints and UX flows.

**2. "Do we have existing rate provider contracts, and are they REST APIs or streaming websockets?"**
Why: Determines your ingestion architecture. REST → polling is simpler. Websockets → streaming adds complexity. If contracts don't exist yet, recommend REST providers with polling.

**3. "What currencies and pairs do we need to support — major pairs only (G10) or emerging market currencies too?"**
Why: G10 currencies are liquid — rates are stable, spreads can be tight. EM currencies are volatile — need higher spreads and possibly different providers. Affects provider selection and spread config.

**4. "Is there a weekend or off-hours trading restriction, or do we support 24/7 exchange?"**
Why: FX markets are closed weekends. If you support weekend exchange, you must hold the rate risk — needs a weekend surcharge and different rate sourcing (synthetic rates from last Friday close + volatility adjustment).

**5. "Is historical rate data needed for regulatory reporting or audit, and what's the retention requirement?"**
Why: If yes, you need a `rates_history` table with time-series storage. In most jurisdictions, financial institutions must retain rate data for 5-7 years. This affects storage architecture.

---

## User Stories to Map Before Designing

**Story 1: Simple in-app exchange**
> Alice has £200 in her GBP wallet. She opens the FX screen, sees the GBP/EUR rate, enters £100, sees she'll get €115.23. She confirms. The exchange happens instantly. Her GBP wallet shows £100, her EUR wallet shows €115.23.

**Story 2: Rate lock expiry**
> Bob requests a quote for GBP/USD. He sees the rate but his phone rings and he doesn't confirm for 35 seconds. The rate lock expires. When he taps "Confirm", he sees "Rate expired, please get a new quote." The new quote shows a slightly different rate.

**Story 3: Card payment in foreign currency**
> Carol uses her NeoBank card in Japan. The merchant charges ¥10,000. NeoBank converts at the current GBP/JPY rate (with spread) and debits her GBP account £62.50. She sees both amounts in her transaction notification.

**Story 4: Weekend exchange (off-hours)**
> Dave tries to exchange on Saturday. He sees a slightly higher spread note ("Weekend rate"). He still confirms. NeoBank applies the mid-market rate from Friday close plus a weekend surcharge.

**Story 5: Rate provider outage**
> One of NeoBank's rate providers goes down. The system falls back to the other two providers, aggregates their rates, increases spread slightly to account for uncertainty. Users continue to exchange but at slightly higher spread. Alert is sent to on-call.

---

## The 3 Most Likely Interviewer Questions

**Q1: "How do you handle rate changes between when the user sees the rate and when the exchange executes?"**
Strong answer: "This is the rate-lock problem. When the user requests a quote, I insert a `rate_lock` row in PostgreSQL with the current rate, calculated amounts, and an expiry timestamp (30 seconds from now). The user sees this locked rate on their screen. When they confirm, I verify the lock is still valid (not expired, not already used) and mark it as USED atomically with an UPDATE. If the row isn't updated (0 rows affected), either it expired or was already used. The exchange executes at the locked rate, regardless of what the current market rate is. NeoBank absorbs the rate movement risk within the 30-second window — that's what the spread is for: it covers this risk plus provides margin."

**Q2: "Why not use floating-point types for exchange rates?"**
Strong answer: "Floating-point arithmetic can't exactly represent most decimal fractions. In IEEE 754, 0.1 + 0.2 doesn't equal exactly 0.3 — it equals 0.30000000000000004. For a single transaction, this error is tiny (£0.00001). But at 10 million daily FX transactions, this accumulates to real money — potentially thousands of pounds of P&L discrepancy between what we charged users and what we actually settled. For all monetary calculations, I use BigDecimal in Java (or Decimal in Python) in application code, and NUMERIC(19,8) in PostgreSQL. Never float, never double. This is non-negotiable in fintech."

**Q3: "How do you ensure rates from multiple providers are reliable, and what happens if they disagree significantly?"**
Strong answer: "I have two layers of validation. First, anomaly detection on each provider's rate individually: if Provider 2's rate deviates more than 10% from the previous rate for the same pair, I reject it as anomalous (could be an inverted rate, API bug, or provider outage). I emit an alert. Second, I use the median of valid provider rates — the median is robust to a single outlier. If only one provider is available after anomaly rejection, I still use their rate but increase the spread by 50 basis points to account for higher uncertainty. If zero providers are available, I return 503 with 'Rate temporarily unavailable' rather than serve a stale or uncertain rate."

---

## Weak Answer vs Strong Answer

### Topic: Handling floating-point precision

**Weak answer:**
> "I'd store rates as doubles and round to 4 decimal places before displaying."

Why it's weak: Rounding at display time doesn't fix calculation errors. If intermediate calculations use double arithmetic, rounding errors occur before the final display rounding. At scale, these errors compound into real money. Shows lack of fintech awareness.

**Strong answer:**
> "Floating-point arithmetic is a known trap in fintech. I'd use NUMERIC(19,8) in PostgreSQL and BigDecimal in the application layer for all rate and amount calculations. The key operations — multiply rate by amount, apply spread — must all happen in fixed-point arithmetic. I'd also add a validation step: compute to_amount a second way (from the user_rate applied to from_amount) and assert the two values match within an acceptable tolerance. Any discrepancy is a bug to catch in testing. Operationally, I'd run reconciliation reports that compare what we charged users (sum of to_amounts) against what we received from the market (sum of from_amounts at mid_rate) — the difference should equal our spread revenue, within a tight tolerance."

---

### Topic: Rate freshness and caching

**Weak answer:**
> "I'd cache the rates in the database and query them on each request."

Why it's weak: Database queries (5-20ms) for every rate request, at 10K RPS, creates significant DB load. No mention of TTL or staleness handling. No mention of what happens when the provider is down.

**Strong answer:**
> "I'd cache current rates in Redis with a 60-second TTL. The Rate Poller updates Redis every 5-10 seconds, so in the worst case (Redis write happens just as the TTL is about to expire), the rate is 60 seconds stale. For retail FX, this is acceptable — rates don't move so fast that 60 seconds matters for typical exchange amounts. On rate quote requests, I do a Redis GET — sub-millisecond. If the key is missing (TTL expired and no update yet), I return 503 with 'Rate temporarily unavailable.' I alert if the TTL miss rate exceeds 1% in any 60-second window, which would indicate the Rate Poller is struggling. Historical rates go to PostgreSQL for regulatory storage — separate read path, separate write path."

---

## Key Numbers to Memorize

| Metric | Value | Context |
|--------|-------|---------|
| NeoBank FX monthly volume | ~$20B+ | Scale reference |
| Currency pairs supported | 150+ | Affects cache size and provider cost |
| Rate polling interval | Every 5–10 seconds | Determines max rate staleness |
| Redis TTL for rates | 60 seconds | Max staleness before 503 |
| Rate lock duration | 30 seconds | Standard retail FX window |
| Stale rate alert threshold | 2 minutes | After this, return 503 |
| Spread range | 0.4–2% (40–200 bps) | Depends on pair and user plan |
| Weekend extra spread | +0.5–1% (50–100 bps extra) | Volatility risk during market closure |
| Historical rate retention | 7 years | Regulatory requirement |
| Rate precision | 8 decimal places (NUMERIC) | Why we don't use float |

---

## Fintech-Specific Gotchas

**1. Floating-point arithmetic causes real money loss**
Never use float/double for rates or amounts. Always BigDecimal in code, NUMERIC in SQL. This is the first thing a senior fintech engineer checks in a code review.

**2. Rate lock is a risk management tool, not just UX**
The spread exists to cover the rate movement risk during the 30-second lock window. The lock duration is directly tied to the spread size. If you increase the lock to 5 minutes, you must increase the spread to cover higher risk. This is a business model constraint, not just a technical one.

**3. Basis points (bps) are the fintech precision unit for spreads**
Never say "0.66% spread" in an interview — say "66 basis points." 1 bps = 0.01%. Store in integer bps in the DB (no precision issues).

**4. Weekend rates are not the same as weekday rates**
FX markets close from Friday 22:00 UTC to Sunday 22:00 UTC. During this period, rates are synthetic (based on last close + estimated gap risk). NeoBank applies a weekend surcharge. If your system doesn't handle this, Monday open gaps will eat into margin.

**5. PSD2 requires rate disclosure before confirmation**
The regulation requires that the exchange rate and any fees are shown to the user before they confirm. Your quote response must include the user_rate (with spread) AND the mid_rate, so users can see the spread. You cannot charge a different rate at confirmation than was quoted.

**6. Currency precision varies**
Not all currencies have 2 decimal places. Japanese Yen has 0 (¥110, not ¥110.50). Kuwaiti Dinar has 3 (KWD 1.234). Your amount fields must handle this — use minor units correctly per currency ISO 4217 standard.

---

## Common Overengineering Traps

| Trap | Why it's tempting | Why to avoid it |
|------|------------------|-----------------|
| WebSocket streaming from providers | "Lower latency!" | 5-second polling is sufficient for retail. Streaming adds connection management complexity for imperceptible user benefit. |
| Kafka for rate distribution | "Event streaming!" | Redis cache is simpler and sufficient. Kafka adds a whole streaming infrastructure. |
| ML-based rate prediction | "Predict where rates will go!" | This is speculation, not FX serving. NeoBank passes through market rates with spread — it doesn't predict markets. |
| TimescaleDB for history | "Optimized for time series!" | PostgreSQL with partitioning handles FX history. Another DB is another system to operate. |
| Real-time rate locking with Redis | "Faster than Postgres!" | Rate locks are per-user. Contention is low. PostgreSQL UPDATE with WHERE status='LOCKED' is atomic and sufficient. Redis distributed locks add complexity. |
| Separate microservice per currency region | "Independent scaling!" | Rate serving is uniform across currencies. One FX Service with Redis-backed caching handles all 150+ pairs. |

---

## How to Structure Your Verbal Explanation

**Minute 0–2:** Decompose the problem
> "Currency exchange has three sub-problems: rate ingestion (getting rates from the market), rate serving (giving users current rates fast), and exchange execution (actually moving money at the locked rate). Let me confirm scope..."

**Minute 2–12:** Requirements
> "So we support 150+ pairs, <10ms quote latency, 30-second rate lock window, 7-year rate history. I'll use Redis for rate serving — here's why — and PostgreSQL for locks and history. I'll use polling not streaming for provider ingestion — here's why..."

**Minute 12–28:** High-level design
> "Here's the architecture. A Rate Poller runs every 5 seconds, fetches from 3 providers, takes the median (rejects outliers), writes to Redis with 60-second TTL. The FX Service reads from Redis for quotes — sub-millisecond. On quote: applies spread from spread_configs table, inserts rate_lock row with 30-second expiry, returns rate_lock_id to client. On confirmation: validates and atomically marks lock as USED, calls Wallet Service for the debit/credit..."

**Minute 28–38:** Low-level design
> "Key schemas: rate_locks table with status enum and expires_at. Critical: all amounts in integer minor units, all rates in NUMERIC(19,8) — never float. Spread in basis points as integer. The concurrency control on rate lock confirmation: UPDATE rate_locks SET status='USED' WHERE id=$id AND status='LOCKED' — if 0 rows updated, lock was already used..."

**Minute 38–48:** Resilience
> "If one provider is down: use the other two, apply anomaly detection on the remaining rates. If Redis goes down: FX Service cannot serve rates, return 503 — better than serving a stale rate. If the Rate Poller crashes: TTL=60s gives 60 seconds of grace. Alert fires within 30 seconds of Poller failing. Rate lock expiry: a background job cleans up LOCKED rows older than 5 minutes..."
