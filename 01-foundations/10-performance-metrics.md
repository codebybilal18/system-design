# Performance: Latency, Throughput, and Percentiles

> Why the average is a lie, why p99 is what your users actually feel, and why a system at 80%
> utilization is closer to collapse than you think.

**Prerequisites:** [Latency Numbers](./08-latency-numbers.md)
**Time to read:** ~18 minutes

---

## The problem

Your dashboard says: **average response time 45 ms.** Everything looks great. Meanwhile support is
flooded with complaints that the app is unusable.

Both are true. The average is hiding the story:

```
900 requests at 20 ms
 90 requests at 200 ms
 10 requests at 3000 ms
────────────────────────
Average = (900×20 + 90×200 + 10×3000) / 1000 = 66 ms
```

66 ms looks fine. But **10 users out of every 1,000 waited three seconds**, and at 10,000 QPS that's
100 furious users *per second*. The average told you nothing about them.

This chapter is about measuring performance in a way that reflects reality.

---

## Latency vs throughput

Two different things that beginners conflate constantly.

**Latency** = how long *one* operation takes. Measured in ms. What a single user feels.

**Throughput** = how many operations complete per unit time. Measured in QPS/RPS. What determines
how many users you can serve.

🧠 **Mental model:** a highway. Latency is how long *your* car takes to drive from A to B.
Throughput is how many cars pass per hour. Adding lanes increases throughput without making any
individual car faster. Raising the speed limit lowers latency for everyone.

**They're independent, and often in tension:**

| | Low latency | High latency |
| --- | --- | --- |
| **High throughput** | The goal (well-designed system) | Batch systems — a data pipeline processing 10 TB/hour where any single record takes minutes |
| **Low throughput** | A single fast server, underutilized | An overloaded system — the failure state |

📐 **Batching is the classic trade:** processing messages one at a time gives 2 ms latency and 500
msg/s. Batching 100 gives 50 ms latency and 20,000 msg/s. **40× throughput for 25× latency.** Which
is right depends entirely on whether a human is waiting.

🚨 A common interview mistake: "we'll add servers to reduce latency." Adding servers increases
*throughput*. It reduces latency only indirectly, by relieving queueing. If a single request takes
200 ms because it does four sequential database calls, a hundred servers won't change that.

---

## Percentiles: how to actually measure latency

Sort every request by duration. The **p99** is the value at the 99th percentile — 99% of requests
were faster than this.

| Metric | Means | Use it for |
| --- | --- | --- |
| **p50 (median)** | Half of requests are faster | The typical experience |
| **p90** | 9 in 10 faster | Broad health |
| **p95** | 19 in 20 faster | Common SLO target |
| **p99** | 99 in 100 faster | **The one that matters most** |
| **p99.9** | 999 in 1000 faster | Large-scale systems, infrastructure |
| **max** | The worst | Useful for spotting timeouts; too noisy to alert on |

**Why never use the average:**

1. **Outliers distort it.** One 30-second request skews the mean for thousands.
2. **It hides multimodal distributions.** Cache hits at 2 ms and misses at 200 ms average to 22 ms —
   a latency no single request ever experienced.
3. **It's not actionable.** "Average is 45 ms" gives you nothing to fix.

### The tail latency amplification problem

This is the insight that makes p99 matter far more than it first appears.

One user-facing page fans out to many backend services. If each has a p99 of 100 ms, what's the
chance the *page* is slow?

```
1 service:    99% chance all are fast    →  1% of pages are slow
10 services:  0.99¹⁰ = 90%               →  10% of pages are slow
100 services: 0.99¹⁰⁰ = 37%              →  63% of pages are slow!
```

**With 100 backend calls, your p99 becomes the typical experience.** This is why Google, Amazon, and
Netflix obsess over p99 and p99.9 — at their fan-out, the tail *is* the average.

Practical consequences: reduce fan-out, issue requests in parallel rather than sequentially, use
hedged requests (send to two replicas, take the first response), and set tight timeouts with
fallbacks.

### 🚨 The percentile aggregation trap

**You cannot average percentiles.** Server A's p99 is 100 ms, Server B's p99 is 200 ms — the fleet
p99 is *not* 150 ms. Percentiles are not linear.

To get a correct fleet-wide p99 you need the underlying distribution — which is why monitoring
systems use histograms (Prometheus histograms, HDR histograms, t-digest) rather than storing
precomputed percentiles per host.

This trips up real engineers regularly, and knowing it is a nice depth signal.

---

## Utilization and queueing: why 80% is dangerous

Here's the counter-intuitive result that governs capacity planning.

As utilization approaches 100%, **wait time doesn't grow linearly — it explodes.** For a simple
queueing model:

```
Wait time ∝ utilization / (1 − utilization)

50% utilized  →  1× the service time in queue
70%           →  2.3×
80%           →  4×
90%           →  9×
95%           →  19×
99%           →  99×
```

🧠 **Mental model:** a supermarket checkout. With one shopper every few minutes, you walk straight
up. When shoppers arrive at *almost exactly* the rate the cashier serves them, any small variation —
someone with a full trolley, a price check — creates a queue that never fully drains. The queue
isn't caused by the average rate; it's caused by *variance* meeting a lack of slack.

**Design consequences:**

- Target **60–70% utilization** for latency-sensitive services. The remaining headroom absorbs
  variance and traffic spikes.
- A system at 95% CPU isn't "efficiently used." It's one traffic bump away from a latency cliff.
- Batch jobs with no latency requirement *can* run at 95%+ — that's the point of separating them.
- This is why autoscaling triggers fire at 60–70% CPU rather than 90%.

🎙️ *"I'd scale out at around 65% CPU rather than 85% — queueing delay grows non-linearly, so by the
time we're at 85% our p99 has already degraded badly."*

---

## Little's Law

The most useful formula in capacity planning, and it's one line:

```
L = λ × W

L = average number of requests in the system (concurrency)
λ = arrival rate (QPS)
W = average time in the system (latency)
```

**Why it's useful:** it links the three quantities you care about, so knowing any two gives you the
third.

📐 **Example — how big should the connection pool be?**
Your service handles 1,000 QPS with an average latency of 50 ms.
```
L = 1,000 × 0.05 = 50 concurrent requests in flight
```
So you need ~50 database connections (plus headroom). A pool of 10 will queue and add latency; a
pool of 500 wastes database resources and can overwhelm it.

📐 **Example — how many threads?**
Each request holds a thread for 200 ms, and you need 500 QPS.
```
L = 500 × 0.2 = 100 concurrent requests → 100 threads
```
If your server has 50 threads, you cannot reach 500 QPS no matter what — you'll cap at 250.

📐 **Example — the reverse direction.** You have a fixed 200-connection pool and each query takes 20
ms. Your maximum throughput is:
```
λ = L / W = 200 / 0.02 = 10,000 QPS
```
Beyond that, requests queue for the pool and latency climbs. This calculation explains a huge
fraction of real production latency mysteries.

---

## Other metrics that matter

**Error rate.** Percentage of requests returning 5xx. Usually more important than latency — users
tolerate slow more than broken. Track separately from 4xx (client errors).

**Saturation.** How full the constrained resource is: CPU, memory, disk IOPS, connection pool,
queue depth. This is the *leading* indicator — saturation rises before latency does, giving you
warning.

**Apdex.** A single 0–1 score: satisfied (< T), tolerating (< 4T), frustrated. Compresses the
distribution into one number for non-engineers. Loses detail; fine for executive dashboards.

**The Four Golden Signals** (from Google's SRE book) — if you instrument nothing else, instrument
these:

| Signal | Question |
| --- | --- |
| **Latency** | How long do requests take? (split successful vs failed!) |
| **Traffic** | How much demand? |
| **Errors** | What fraction fail? |
| **Saturation** | How full is the constrained resource? |

🚨 Split latency by success/failure. A fast-failing service can look *great* on latency while being
completely broken — 5 ms average, because everything is erroring instantly.

→ [Monitoring & Alerting](../08-observability/02-monitoring-and-alerting.md)

---

## Where latency actually comes from

When you need to reduce latency, the causes in rough order of frequency:

1. **Round trips.** N+1 queries, chatty service calls, sequential instead of parallel. Almost always
   the biggest win. → [Latency Numbers](./08-latency-numbers.md)
2. **Queueing.** The system is too utilized. Add capacity or shed load.
3. **Lock contention.** Threads serialize on a shared resource. Often invisible in CPU graphs.
4. **GC pauses.** Java/Go/Node stop-the-world pauses show up as periodic p99 spikes with no
   corresponding traffic change. A classic signature.
5. **Cold caches.** Post-deploy, post-restart, or after an eviction storm.
6. **Slow queries.** Missing index, or a query plan that changed when data volume grew.
7. **Noisy neighbours.** Shared cloud hardware. Real, and hard to prove.
8. **The network itself.** Retransmissions, an overloaded NIC, cross-AZ hops you didn't intend.

🎙️ A good diagnostic sentence: *"Is the latency increase across all requests, or is p50 flat while
p99 grows? Flat p50 with a rising tail points to queueing, GC, or a hot shard — not to the code path
generally being slower."*

---

## ⚖️ Trade-offs

| Choice | Gain | Cost |
| --- | --- | --- |
| Batching | Much higher throughput | Higher per-item latency |
| Higher utilization | Lower cost | Non-linear latency growth; no spike headroom |
| Caching | Lower p50 dramatically | p99 may stay bad (misses); staleness |
| More replicas | Throughput and availability | Cost; replication lag |
| Hedged requests | Cuts tail latency substantially | ~5–10% extra load |
| Tight timeouts | Bounded latency, fail fast | Some requests that would have succeeded are killed |

**Hedged requests** deserve a mention: send the request to two replicas after a short delay
(e.g. if no response by p95), take whichever answers first, cancel the other. Google reported this
cutting p99.9 latency dramatically for only a few percent extra load. It's a great thing to bring up
when an interviewer asks how you'd fix the tail.

---

## In the real world

- **Amazon** famously measured that every 100 ms of added latency cost ~1% of sales. Google found
  that adding 500 ms to search results reduced traffic by ~20%. Latency isn't an engineering
  vanity metric; it's revenue.
- **Google's "The Tail at Scale"** (Dean & Barroso, 2013) is the canonical paper on why p99 matters
  and what to do about it — hedged requests, tied requests, micro-partitioning. Worth reading
  properly. → [Foundational Papers](../15-resources/03-foundational-papers.md)

---

## 🚨 Interview traps

- **Quoting averages.** Say p50/p95/p99. Using percentile language unprompted is an immediate signal
  you've worked on real systems.
- **Confusing latency and throughput,** especially "add servers to reduce latency."
- **Not knowing tail amplification.** If your design fans out to 20 services, p99 matters 20× more,
  and saying so scores well.
- **Designing for 100% utilization.** "We need 10,000 QPS and each server does 1,000, so 10
  servers." No — that's 100% utilized with zero headroom, no room for a failed instance, and
  terrible p99. You need ~15–20.
- **Ignoring queueing entirely.** Little's Law is the fastest way to show you understand it.

---

## 🎙️ Soundbites

- *"I'd target a p99 of 200 ms rather than an average, since averages hide exactly the users who are
  having a bad time."*
- *"This page fans out to 15 services. Even at a 99% success-and-fast rate each, about 14% of page
  loads hit at least one slow call — so I'd parallelize the calls and add hedging on the slowest
  dependency."*
- *"By Little's Law, 2,000 QPS at 40 ms means 80 concurrent requests, so I'd size the connection
  pool around 100 rather than the default 10."*
- *"I'd provision for about 65% utilization at peak. Above that, queueing delay grows non-linearly
  and we lose the headroom to survive an instance failure."*

---

## 🛠️ Try it

**1. See the distribution.** Load-test a local service and look at percentiles, not averages:

```bash
# with k6
k6 run --vus 50 --duration 30s script.js

# or with wrk (note it reports latency distribution)
wrk -t4 -c100 -d30s --latency http://localhost:8080/api/items
```

Look at how p50 and p99 diverge as you increase concurrency (`-c`). Push it until p99 goes vertical
— that's your queueing cliff, and finding it is a genuinely useful exercise.

**2. Verify Little's Law.** Note the throughput and average latency your load test reports.
Multiply. Compare to the concurrency you configured. It'll be close.

**3. Break the average.** Instrument an endpoint that's fast 95% of the time and sleeps 2 seconds
otherwise. Watch how healthy the average looks and how alarming the p99 looks. Then decide which one
you'd want on your dashboard.

---

## Check yourself

<details>
<summary>1. Your p50 is 20 ms and p99 is 4 seconds. What are the likely causes?</summary>

A flat median with a huge tail means *most* requests take the fast path and a few take a
qualitatively different one. Candidates: cache misses hitting a slow backend; GC pauses (look for
periodicity); lock contention or connection-pool waits under bursts; a hot shard or hot key; one
unhealthy instance in the fleet; a retry-with-timeout path firing. Note it is *not* "the code got
slower" — that would move p50 too.
</details>

<details>
<summary>2. Why can't you compute a fleet-wide p99 by averaging each server's p99?</summary>

Percentiles aren't linear — they're order statistics over a distribution, and you can't combine them
arithmetically. Server A's p99 of 100 ms and Server B's p99 of 200 ms tells you nothing about the
combined p99, which depends on each server's full distribution and request volume. You need to
aggregate histograms (Prometheus histogram buckets, HDR histogram, t-digest) and compute the
percentile from the merged distribution.
</details>

<details>
<summary>3. Each of 20 microservices has a p99 of 50 ms. A request calls all 20 in parallel. What's the rough p99 of the overall request?</summary>

The request is as slow as its slowest call. P(all 20 fast) = 0.99²⁰ ≈ 0.82, so ~18% of requests hit
at least one slow dependency — meaning the overall p99 is at least 50 ms, and roughly your *p82*
is now degraded. In practice the overall p99 will be well above 50 ms. Fixes: reduce fan-out, hedge
the slow dependencies, set tight timeouts with degraded fallbacks, and cache what you can.
</details>

<details>
<summary>4. Your service does 5,000 QPS with 100 ms latency. How many concurrent requests are in flight, and what does that tell you?</summary>

Little's Law: L = 5,000 × 0.1 = **500 concurrent requests**. That tells you how many threads,
goroutines, or connection-pool slots you need in flight, and how much memory per-request state will
consume. It also warns you: if your framework is thread-per-request, 500 OS threads is a lot of
context switching — an async model may fit better.
</details>

<details>
<summary>5. Why is a system running at 95% CPU a problem even though nothing is failing yet?</summary>

Queueing delay scales as u/(1−u), so at 95% utilization requests wait roughly 19× the service time —
your latency has already degraded badly even though throughput looks great. Worse, there's no
headroom: a modest traffic increase, a slow dependency, or the loss of one instance pushes you to
100% and latency goes vertical. High utilization is efficient for batch work and dangerous for
anything a user is waiting on.
</details>

---

## Further reading

- [Scalability](./11-scalability.md) — next
- [Finding Bottlenecks](../10-performance/01-finding-bottlenecks.md)
- [SLIs, SLOs, SLAs](../08-observability/03-slo-sla-sli.md)
- Dean & Barroso, ["The Tail at Scale"](https://research.google/pubs/pub40801/) — read this one
