# The Interview Crash Course ⚡

> **The honest 80/20.** This repo is a full *course* — 16 parts, ~450k words — built for genuine
> understanding and lifelong reference. But you do **not** need to read all of it to crack an interview.
> This page is the fast path: the minimum set of chapters that actually get tested, in the order to do them,
> with a time-boxed plan. Follow *only* this to prepare efficiently; use the rest of the repo to go deeper
> later.

🚨 **The core truth:** interviews reward **fluency on a small set** — the framework, ~15 building blocks,
~10 case studies, estimation, and trade-off talk, done smoothly *out loud* — not exhaustive knowledge. A
candidate who fluently designs Twitter beats one who has read every chapter but freezes. **Practice the
essentials until automatic; skim or skip the rest.**

---

## What interviews actually test

| They heavily test | They rarely test (skip/skim for interviews) |
| --- | --- |
| The design framework (clarify → estimate → design → deep-dive → trade-offs) | Consensus internals (Paxos/Raft proofs) |
| Estimation (QPS, storage, bandwidth) | CDC, data warehouses/lakes, zero-downtime migration details |
| Core building blocks (cache, DB, queue, LB, shard, CDN…) | Service mesh, BFF, multi-region specifics |
| ~10 flagship case studies and their patterns | Most niche case studies (stock exchange, CI/CD, feature flags) |
| Trade-off reasoning, out loud | Deep security/observability theory |
| Estimation + "why this, not that" | Exhaustive protocol details (TLS handshake steps) |

🚨 The right-column topics are *valuable to understand* and great differentiators — but they're **reference,
not cram material.** Don't let them slow your interview prep.

---

## The minimum-effective-dose reading list

Do these, roughly in order. Everything here already exists in the repo — this is a *curated path through
it*, not new content.

### 1. The framework — master this first (highest ROI of anything)
- [The Framework](./11-interview-framework/01-the-framework.md) ⭐ — the spine of every round
- [Requirements Gathering](./11-interview-framework/02-requirements-gathering.md)
- [Estimation in Interviews](./11-interview-framework/03-estimation-in-interviews.md)
- [Deep Dives](./11-interview-framework/05-deep-dives.md)
- [Trade-off Vocabulary](./11-interview-framework/06-tradeoff-vocabulary.md)
- [Common Mistakes](./11-interview-framework/08-common-mistakes.md)

🚨 **If you do nothing else, internalize the framework.** It's what stops you freezing and hits every
grading dimension.

### 2. The must-know building blocks (the vocabulary of design)
You'll reach for these in almost every design:
- [Load Balancers](./02-building-blocks/01-load-balancers.md)
- [Caching](./02-building-blocks/05-caching.md) ⭐
- [Databases Overview](./02-building-blocks/06-databases-overview.md) + [Choosing a Database (SQL vs NoSQL)](./03-data-and-storage/06-choosing-a-database.md) ⭐
- [Indexing](./02-building-blocks/07-indexing.md)
- [Replication](./02-building-blocks/08-replication.md) + [Sharding](./02-building-blocks/09-sharding.md) ⭐
- [Message Queues](./02-building-blocks/10-message-queues.md) ⭐ (+ [Kafka](./02-building-blocks/11-kafka.md) skim)
- [CDN](./02-building-blocks/04-cdn.md) + [Object Storage](./02-building-blocks/13-object-storage.md)
- [Consistent Hashing](./02-building-blocks/14-consistent-hashing.md)
- [Rate Limiting](./02-building-blocks/15-rate-limiting.md)
- [Unique ID Generation](./02-building-blocks/16-unique-id-generation.md)
- [API Gateway](./02-building-blocks/03-api-gateway.md) (skim)

### 3. The foundations you actually use
- [Latency Numbers](./01-foundations/08-latency-numbers.md) ⭐ (memorize the anchors)
- [Back-of-Envelope Estimation](./01-foundations/09-back-of-envelope-estimation.md) ⭐
- [Consistency Models](./01-foundations/13-consistency-models.md) + [CAP & PACELC](./01-foundations/14-cap-and-pacelc.md) ⭐

### 4. The distributed-systems concepts that come up
- [Idempotency](./04-distributed-systems/11-idempotency.md) ⭐ (at-least-once + idempotency = exactly-once effect)
- [Quorums](./04-distributed-systems/06-quorums.md) (R + W > N)
- [Saga Pattern](./04-distributed-systems/10-saga-pattern.md) (multi-service consistency)
- [Resilience Patterns](./04-distributed-systems/13-resilience-patterns.md) (retries, circuit breakers) — skim

### 5. The performance patterns interviewers probe
- [Hot Keys](./10-performance/04-hot-keys.md) (the celebrity problem)
- [Scaling Reads](./10-performance/02-scaling-reads.md) + [Scaling Writes](./10-performance/03-scaling-writes.md)
- [1 User → 1 Billion Users](./10-performance/07-one-to-a-billion.md) ⭐ (the whole scaling journey in order)

### 6. If you target Amazon or local/South-Asia companies — add LLD
- [The Low-Level Design Round](./11-interview-framework/10-low-level-design.md) ⭐ (SOLID + the "now add X" test)

That's it. **~30 focused chapters**, not 207.

---

## The must-know case studies (the ~10 that cover every pattern)

🚨 **Don't do all 36.** These 10–12 cover essentially every reusable pattern; the rest are variations you'll
be able to *derive* once you know these. Do each **cold first** (45-min timer, out loud), then read.

| # | Case study | The pattern it teaches |
| --- | --- | --- |
| 1 | [URL Shortener](./12-case-studies/01-url-shortener.md) ⭐ | The template; read-heavy; cache; ID generation |
| 2 | [Rate Limiter](./12-case-studies/03-rate-limiter.md) | Algorithms; atomic distributed counting |
| 3 | [Twitter](./12-case-studies/08-twitter.md) ⭐ | Fan-out write vs read; the celebrity hybrid |
| 4 | [Chat / WhatsApp](./12-case-studies/11-chat-system.md) ⭐ | WebSockets; delivery guarantees; offline sync |
| 5 | [Instagram](./12-case-studies/09-instagram.md) | Media pipeline; CDN; object storage |
| 6 | [Ride-Hailing / Uber](./12-case-studies/14-ride-hailing.md) ⭐ | Geospatial indexing; matching |
| 7 | [Typeahead](./12-case-studies/16-typeahead.md) | Trie; precompute; batch+stream |
| 8 | [News Feed](./12-case-studies/10-news-feed.md) | Candidate generation → ranking |
| 9 | [Key-Value Store](./12-case-studies/04-key-value-store.md) ⭐ | Distributed-systems synthesis (hashing, quorums, conflicts) |
| 10 | [E-Commerce](./12-case-studies/19-e-commerce.md) | Scoping; inventory; strong-vs-eventual consistency |
| 11 | [Payment System](./12-case-studies/20-payment-system.md) ⭐ | Correctness; idempotency; ledger (do if targeting fintech) |
| 12 | [Web Crawler](./12-case-studies/05-web-crawler.md) | Queues; Bloom filters; producer/consumer |

🚨 Then use the [12 recurring patterns](./12-case-studies/README.md#the-recurring-patterns) to see how every
*other* design is a remix of these. That's how you handle a question you didn't study.

---

## Practice — this is where offers are won

Reading the above makes you *understand*; only practice makes you *pass*. Non-negotiable:
- [How to Practice](./13-practice/01-how-to-practice.md) ⭐ — the cold-attempt loop
- [Estimation Drills](./13-practice/02-estimation-drills.md) — until math is instant
- [Trade-off Drills](./13-practice/04-tradeoff-drills.md) — articulate both sides fluently
- [Self-Grading Checklist](./13-practice/05-self-grading-checklist.md) — score your mocks
- [Cheat Sheets](./15-resources/05-cheat-sheets.md) ⭐ — the night-before reload

🚨 **Attempt every case study cold before reading it.** The gap between your attempt and the write-up *is*
your study list. Passive reading builds almost nothing.

---

## The time-boxed plans

### 🔴 1-week sprint (interview is next week)
| Day | Do |
| --- | --- |
| 1 | [Framework](./11-interview-framework/01-the-framework.md) + [requirements](./11-interview-framework/02-requirements-gathering.md) + [estimation](./11-interview-framework/03-estimation-in-interviews.md); [estimation drills](./13-practice/02-estimation-drills.md) |
| 2 | Building blocks §2 (cache, DB, sharding, queue, CDN, consistent hashing) — skim, note *when to use each* |
| 3 | Case studies 1–3 (URL shortener, rate limiter, Twitter) — **cold attempt, then read** |
| 4 | Case studies 4–6 (chat, Instagram, ride-hailing) — cold attempt, then read |
| 5 | Case studies 7–9 (typeahead, feed, KV store); [trade-off drills](./13-practice/04-tradeoff-drills.md) |
| 6 | Two full mocks (out loud, timed); self-grade; add LLD if Amazon/local |
| 7 | [Cheat sheets](./15-resources/05-cheat-sheets.md); redo your weakest mock; **rest** |

### 🟡 2–3 week plan (recommended)
- **Week 1:** framework + all building blocks §2–5 + daily estimation/component drills.
- **Week 2:** the 10–12 case studies (2/day, cold-then-read), redoing earlier ones cold; trade-off drills.
- **Week 3:** full mocks 3×, spaced redos, [company-specific](./14-company-guides/README.md) polish, LLD if needed.

For anything longer, use the full [ROADMAP](./ROADMAP.md).

---

## Tailor to your target (don't over-generalize)

🚨 The essential set shifts a little by company — see [Company Guides](./14-company-guides/01-company-tiers.md):
- **Local / services / Amazon (South Asia):** add [LLD](./11-interview-framework/10-low-level-design.md) — often *more* tested than big-scale HLD.
- **MENA/SEA scale-ups (Careem, Talabat, Noon, Tabby):** go deep on *their domain* — [ride-hailing](./12-case-studies/14-ride-hailing.md), [food delivery](./12-case-studies/15-food-delivery.md), [payments](./12-case-studies/20-payment-system.md).
- **Big Tech:** the full framework + flagship case studies + [behavioral/STAR](./14-company-guides/06-behavioral-round.md) (Amazon LPs are decisive).

---

## What to skip for interview prep (read later for mastery)

Genuinely valuable, but **not** cram material — come back after you have an offer:
- Most of [Part 3](./03-data-and-storage/README.md) beyond DB choice (time-series, graph, CDC, warehouses, migrations)
- Deep [Part 4](./04-distributed-systems/README.md) (consensus proofs, gossip, clocks, distributed locking)
- Most of [Part 5](./05-architecture-patterns/README.md) (event sourcing, CQRS, service mesh, serverless) — know monolith-vs-microservices, skim the rest
- [Part 6 API design](./06-api-design/README.md), [Part 7 security](./07-security/README.md), [Part 8 observability](./08-observability/README.md), [Part 9 deployment](./09-deployment-and-infra/README.md) — skim for awareness; deep-dive only if the role is specialized
- The ~24 non-core [case studies](./12-case-studies/README.md) — do them if you have time or the domain matches your target

🚨 **"Skip for now" ≠ "not important."** These make you a genuinely better engineer and stronger in senior
rounds. But if the interview is soon, focus wins.

---

## The one-paragraph summary

Master the **framework**, memorize the **estimation anchors**, learn **~15 building blocks** well enough to
say *when and why* you'd use each, do **~10 case studies cold-then-read** until you can derive the rest from
the recurring patterns, and **practice out loud until it's automatic** — grading yourself honestly. Add
**LLD** for Amazon/local and **behavioral/STAR** everywhere. That's ~30 chapters and a couple of weeks of
focused work, not the whole repo. The rest is for becoming a great engineer, which you'll want *after* you
get the job.

**Start here:** [The Framework](./11-interview-framework/01-the-framework.md) → then [How to Practice](./13-practice/01-how-to-practice.md).
