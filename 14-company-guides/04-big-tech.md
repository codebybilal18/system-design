# Big Tech Guide (Google, Meta, Amazon, Microsoft)

> The big leagues. Big Tech interviews are the most formal, rubric-driven, and demanding — and also the most
> *predictable*, which means the most preparable. This guide covers what Google, Meta, Amazon, and Microsoft
> actually test, how their processes differ, and how to prepare for the bar that this entire repo is
> ultimately calibrated to.

**Prerequisites:** [Company Tiers](./01-company-tiers.md), [The Framework](../11-interview-framework/01-the-framework.md), [Rubrics](../11-interview-framework/07-rubrics.md)
**Time to read:** ~15 minutes

---

## What Big Tech interviews look like

🚨 **A full loop is typically 4–6 rounds:** coding (2–3× DS&A), system design (1–2×, more for senior),
behavioral (1×+), sometimes domain/LLD. System design weight *increases with level* — for a fresh grad it
may be light or absent; for mid/senior it's decisive.

The defining traits:
- **Formal rubrics.** Interviewers score against explicit dimensions (see [rubrics](../11-interview-framework/07-rubrics.md)):
  requirements, scale/estimation, high-level design, deep dives, trade-offs, communication. 🚨 **Hit every
  dimension** — a great design that never estimates or never names a trade-off underscores.
- **Scale is real.** Design for billions of users; know the [scaling journey](../10-performance/07-one-to-a-billion.md)
  and distributed-systems fundamentals cold.
- **Trade-offs are everything.** There's no right answer; they grade your reasoning and justification.
- **Structured process.** Standardized, calibrated, "hire/no-hire" with committee review at some companies.

---

## Company-by-company

### Google
- **System design:** classic, scale-heavy (design a search-adjacent system, a KV store, a crawler, YouTube).
  Deep on distributed systems, data structures, algorithms *within* the design. Values clean reasoning and
  fundamentals.
- **Coding:** strong DS&A, sometimes with a Google-y algorithmic flavor.
- **Behavioral:** "Googleyness" — collaboration, humility, comfort with ambiguity.
- **Process:** phone screen(s) → onsite (coding, design, behavioral) → hiring committee. Notoriously
  thorough; the committee reviews packets.
- **Prep:** the [framework](../11-interview-framework/01-the-framework.md) + flagship
  [case studies](../12-case-studies/README.md) ([search](../12-case-studies/23-google-search.md),
  [crawler](../12-case-studies/05-web-crawler.md), [KV store](../12-case-studies/04-key-value-store.md),
  [YouTube](../12-case-studies/12-video-streaming.md)) + deep [distributed systems](../04-distributed-systems/README.md).

### Meta (Facebook)
- **System design ("Product Architecture"):** often **product-flavored** — design Instagram, a news feed, a
  messaging system, live comments. 🚨 Emphasis on **feeds, social graph, real-time, and scale**. Fast-paced;
  they want you to move quickly and cover a lot.
- **Coding:** high-bar DS&A, fast.
- **Behavioral ("Jedi"):** impact, ownership, conflict, moving fast.
- **Prep:** [Twitter](../12-case-studies/08-twitter.md), [Instagram](../12-case-studies/09-instagram.md),
  [news feed](../12-case-studies/10-news-feed.md), [chat](../12-case-studies/11-chat-system.md),
  [live comments](../13-practice/problems/04-live-comments.md) — the social/real-time cluster.

### Amazon
- **System design:** scale + practical; often tied to Amazon-like problems (e-commerce, ordering,
  inventory). 🚨 **Leadership Principles permeate *every* round** — including design (they'll ask about
  customer obsession, trade-offs, ownership in your design choices).
- **LLD/OOP design:** Amazon frequently includes an **object-oriented design** round — prepare
  [LLD](../11-interview-framework/10-low-level-design.md) deliberately.
- **Behavioral:** the **[16 Leadership Principles](./06-behavioral-round.md)** are central — have STAR
  stories mapped to them. This is often the *hardest* part to prepare and the most decisive.
- **Coding:** solid DS&A.
- **Prep:** [e-commerce](../12-case-studies/19-e-commerce.md), [payment](../12-case-studies/20-payment-system.md),
  [notification](../12-case-studies/06-notification-system.md), LLD problems, and **deep LP prep**.

### Microsoft
- **System design:** solid, scale-aware, often practical and product/team-specific. Generally a bit less
  brutal than Google/Meta but still rigorous, varying by team.
- **Coding:** strong DS&A.
- **Behavioral:** growth mindset, collaboration.
- **Prep:** the framework + core case studies; the specifics depend heavily on the team.

🚨 **Netflix, Apple, Uber, Stripe, etc.** each have their own flavor (Netflix: senior-heavy, freedom &
responsibility; Stripe: payments/API depth; Uber: their domain). Research the specific one.

---

## How to prepare for Big Tech

1. **Master the [framework](../11-interview-framework/01-the-framework.md).** Non-negotiable — it's how you
   hit every rubric dimension consistently.
2. **Estimation must be fluent.** Scale is real; drill [estimation](../13-practice/02-estimation-drills.md).
3. **Deep distributed-systems knowledge.** [Part 4](../04-distributed-systems/README.md) — consistency,
   CAP, replication, consensus, sharding. Big Tech probes these.
4. **Know the flagship case studies cold**, weighted to your target (social for Meta, scale/search for
   Google, commerce/LP for Amazon).
5. **Trade-off fluency.** Narrate trade-offs constantly in [trade-off vocabulary](../11-interview-framework/06-tradeoff-vocabulary.md).
6. **Behavioral is not optional.** Especially Amazon LPs. Prepare STAR stories.
7. **Coding in parallel.** Design won't save a failed DS&A round; keep LeetCode sharp.
8. **Mock relentlessly.** The formality rewards polished, structured performance — [practice](../13-practice/01-how-to-practice.md)
   with mocks until the process is automatic.

---

## The bar, honestly

🚨 **Big Tech is preparable, not magic.** The questions are largely known (the [36 case studies](../12-case-studies/README.md)
cover the vast majority), the rubric is explicit, and the process is standardized. What separates offers
from rejections is *fluency* — clarifying, estimating, designing, and reasoning about trade-offs smoothly
under pressure, having done it 30+ times in practice. Talent helps; deliberate, structured preparation
decides.

For fresh grads: Big Tech new-grad roles lean more on coding + fundamentals than deep design (design ramps
with level). Get the fundamentals and coding strong; design depth grows with your career. Many engineers
reach Big Tech via a few years at a [scale-up](./03-mena-and-sea.md) or [local company](./02-pakistan-and-south-asia.md)
first — a completely valid, common path.

---

## 🚨 Common Big Tech pitfalls

- **Missing a rubric dimension** — a brilliant design that skips estimation or trade-offs underscores.
- **Under-preparing behavioral** — especially Amazon LPs; it's often the deciding round.
- **Generic prep across companies** — Meta wants feeds, Amazon wants LP-infused commerce/LLD; target it.
- **Neglecting coding** — the algorithms rounds still gate the loop.
- **Not mocking enough** — the formal process rewards rehearsed fluency; winging it shows.
- **Freezing on scale** — practice the [1→1B journey](../10-performance/07-one-to-a-billion.md) until it's second nature.

---

## 🛠️ Try it

**1. Target one company and mirror its loop.** Pick Google/Meta/Amazon/MS, list its exact rounds, and build
a prep plan matching its emphasis (Meta → social case studies; Amazon → LP stories + LLD).

**2. Do a full rubric-graded mock.** A 45-minute design with a partner who scores every [rubric](../11-interview-framework/07-rubrics.md)
dimension. Fix your lowest dimension, repeat.

**3. Write your STAR / LP stories.** Draft 6–8 concrete behavioral stories mapped to leadership principles /
values. For Amazon, map to the 16 LPs specifically. See [behavioral](./06-behavioral-round.md).

---

## Further reading

- [The Framework](../11-interview-framework/01-the-framework.md) · [Rubrics](../11-interview-framework/07-rubrics.md) — the bar this repo targets
- [Behavioral Round](./06-behavioral-round.md) — STAR and Amazon LPs
- [Case Studies](../12-case-studies/README.md) — the flagship designs, weighted per company above
