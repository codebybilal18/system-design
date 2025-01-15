# Availability, Reliability, and the Nines

> What "99.99% uptime" actually costs, why more components means less availability, and why
> recovering fast beats failing rarely.

**Prerequisites:** [Scalability](./11-scalability.md)
**Time to read:** ~18 minutes

---

## The problem

"The system should be highly available." Every requirements document says this. It means nothing
until you attach a number, because the difference between 99% and 99.99% is the difference between
a weekend project and a team of engineers with a pager rotation.

And there's a subtlety that surprises people: **adding components to a system usually makes it less
available, not more** — unless you add them in a specific way. Understanding why is most of this
chapter.

---

## The nines

Availability = the fraction of time the system is usable.

```
Availability = uptime / (uptime + downtime)
```

| Nines | Availability | Downtime/year | Downtime/month | Downtime/week |
| --- | --- | --- | --- | --- |
| One nine | 90% | 36.5 days | 3 days | 16.8 hours |
| Two nines | 99% | 3.65 days | 7.2 hours | 1.7 hours |
| **Three nines** | **99.9%** | **8.76 hours** | **43.8 minutes** | **10.1 minutes** |
| **Four nines** | **99.99%** | **52.6 minutes** | **4.4 minutes** | **1 minute** |
| Five nines | 99.999% | 5.26 minutes | 26 seconds | 6 seconds |
| Six nines | 99.9999% | 31.5 seconds | 2.6 seconds | 0.6 seconds |

**Memorize the shape:** each nine is 10× less downtime and roughly 10× more expensive.

📐 **What each tier actually means in practice:**

- **99%** — you can deploy manually during business hours and fix things when you notice. An
  internal tool.
- **99.9%** — you need monitoring, alerting, and someone reachable. A 45-minute outage a month is
  survivable. Most B2B SaaS.
- **99.99%** — 4 minutes a month. **A human cannot respond that fast.** Recovery must be automatic:
  health checks, automatic failover, redundancy at every layer. This is the level where cost jumps
  sharply.
- **99.999%** — 26 seconds a month. Multi-region active-active, no single points of failure
  anywhere, and even *planned* maintenance must be invisible. Telecoms and payment networks. Very
  few systems genuinely need this, and many that claim to don't achieve it.

🚨 **Interview trap:** when someone says "highly available," ask *which nines*, and then push back if
the number is unreasonable. Proposing 99.99% for an internal admin dashboard is over-engineering;
saying *"99.9% seems right here — do we agree a 45-minute monthly outage is acceptable?"* shows
judgment.

---

## Availability vs reliability vs durability

Three different words that get used interchangeably and shouldn't be.

| Term | Question it answers | Failure looks like |
| --- | --- | --- |
| **Availability** | Can I reach it right now? | 503 errors, timeouts |
| **Reliability** | Does it behave correctly over time? | Wrong answers, corrupted data, dropped messages |
| **Durability** | Will my data still be there? | Permanent data loss |

**A system can be available and unreliable:** it responds to every request, quickly, with wrong
answers. Arguably worse than being down, because nobody notices.

**Durability is measured separately and in more nines.** S3 advertises 99.999999999% (eleven nines)
of durability — meaning if you store 10 million objects, you'd expect to lose one every 10,000
years — while offering 99.99% *availability*. The distinction matters: your data is safe, but you
might not be able to read it for a few minutes.

**MTBF and MTTR:**

```
MTBF = Mean Time Between Failures  (how often it breaks)
MTTR = Mean Time To Recovery       (how long to fix it)

Availability = MTBF / (MTBF + MTTR)
```

🚨 **The key insight:** you can improve availability by increasing MTBF *or* by decreasing MTTR —
and **decreasing MTTR is almost always cheaper.**

📐 A system failing once a month and taking 4 hours to fix: 99.4%. The same system, still failing
once a month, but recovering in 2 minutes: **99.995%**. You made it *four and a half nines* without
preventing a single failure.

This is why the industry invests so heavily in automated rollback, health checks, circuit breakers,
feature flags, and good runbooks. Preventing all failures is impossible. Recovering in seconds is
achievable.

🎙️ *"Rather than trying to prevent this failure mode entirely, I'd focus on detecting it in seconds
and failing over automatically — MTTR is the cheaper lever."*

---

## The arithmetic of composition

This is the part most people get wrong.

### Components in series (dependencies) — availability multiplies

If your request needs the load balancer AND the app server AND the database, all must be up:

```
A_total = A₁ × A₂ × A₃

Three components at 99.9% each:
  0.999³ = 0.997 = 99.7%     ← worse than any individual component!

Ten components at 99.9% each:
  0.999¹⁰ = 0.990 = 99.0%    ← 3.65 days of downtime per year
```

**Every dependency you add makes you less available.** A microservice architecture with 30 services
in a request path, each at 99.9%, gives you 97% — 11 days of downtime a year.

🚨 **This is the single strongest argument against gratuitous microservices**, and bringing it up
unprompted is a real senior signal. It's also why circuit breakers, timeouts, and graceful
degradation exist: they let you survive a dependency being down instead of inheriting its failure.

### Components in parallel (redundancy) — unavailability multiplies

If any *one* of N redundant replicas can serve the request:

```
A_total = 1 − (1 − A)ᴺ

Two servers at 99% each:   1 − 0.01²  = 99.99%
Three servers at 99%:      1 − 0.01³  = 99.9999%
Two servers at 99.9%:      1 − 0.001² = 99.9999%
```

**Redundancy is extraordinarily powerful.** Two mediocre machines beat one excellent one.

### Putting it together

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer<br/>2× redundant<br/>99.99%]
    LB --> A1[App 1]
    LB --> A2[App 2]
    LB --> A3[App 3]
    A1 --> D[(Database<br/>primary + replica<br/>99.95%)]
    A2 --> D
    A3 --> D
```

```
App tier (3 in parallel at 99% each):  1 − 0.01³   = 99.9999%
LB (redundant pair):                                 99.99%
Database (primary + replica failover):               99.95%

Total (series): 0.999999 × 0.9999 × 0.9995 = 99.94%
```

**Notice where the availability went.** The app tier is essentially perfect; the database dominates.
That's the general pattern: **your availability is set by your least-redundant stateful component.**
Optimizing anything else is wasted effort.

🎙️ *"The app tier is easy to make redundant. Our availability ceiling is the database, so that's
where the design attention should go — failover time, replica lag, and whether we can serve reads
during a primary failure."*

---

## The caveat: failures are correlated

The arithmetic above assumes **independent** failures. In reality they aren't:

- Both servers in the same rack lose power together.
- Both replicas run the same buggy version you just deployed.
- All instances share one certificate, which expires simultaneously.
- All of them depend on the same DNS provider, the same config service, the same region.
- A traffic spike that kills one kills all of them; then the survivors get more load and die too
  (**cascading failure**).

📐 So "three replicas at 99% gives 99.9999%" is a ceiling, not a promise. Real multi-instance
services land closer to 99.9–99.99%, because correlated failure dominates.

**Design implications:**

- Spread across **availability zones** (independent power/network), then **regions**.
- **Stagger deploys** — canary, then a fraction, then the rest. A bad deploy hits 5%, not 100%.
  → [Deployment Strategies](../09-deployment-and-infra/04-deployment-strategies.md)
- Avoid **shared fate**: separate credentials, staggered certificate expiry, no single config
  service that everything blocks on at startup.
- Add **bulkheads** so one failing dependency can't consume all your resources.
  → [Resilience Patterns](../04-distributed-systems/13-resilience-patterns.md)

---

## Failure modes worth naming

**Single point of failure (SPOF).** Any component whose failure takes everything down. Walk your
architecture diagram and ask of every box: "what if this dies?" Common ones people miss: the load
balancer itself, DNS, the config service, the message broker, the auth service, and the shared
Redis holding all sessions.

**Cascading failure.** One component fails → its load shifts to others → they fail → everything is
down. The classic sequence: one of five servers dies, the other four now get 25% more traffic, they
saturate, and the whole fleet collapses in ninety seconds. **Mitigation:** run with headroom (see
[utilization](./10-performance-metrics.md)), rate limit, shed load, and use circuit breakers.

**Retry storms.** A service gets slow → clients retry → 3× the load → it gets slower → more retries
→ total collapse. Retries turn a degradation into an outage. **Mitigation:** exponential backoff
with jitter, retry budgets (cap retries at ~10% of traffic), and circuit breakers.
→ [Retries & Timeouts](../04-distributed-systems/14-retries-and-timeouts.md)

**Gray failure.** Not down, not up — slow, or wrong for 5% of requests, or working for some users
only. Health checks pass. Monitoring looks fine. These are the hardest and longest outages.
**Mitigation:** health checks that exercise a real code path (not `/ping` returning 200), and
per-endpoint/per-shard metrics rather than fleet aggregates.

**Thundering herd.** Everything retries or refreshes at the same instant. → [Thundering Herd](../10-performance/05-thundering-herd.md)

---

## Techniques for availability

| Technique | Effect |
| --- | --- |
| **Redundancy (N+1, N+2)** | The foundation. Always have more capacity than you need |
| **Health checks + automatic removal** | Cuts MTTR from minutes to seconds |
| **Multi-AZ deployment** | Survives a datacenter failure. Cheap. Do it by default |
| **Multi-region** | Survives a region failure. Expensive and complicated |
| **Graceful degradation** | Serve a reduced experience rather than an error page |
| **Circuit breakers** | Contain a failing dependency instead of inheriting its failure |
| **Load shedding** | Reject some traffic to keep serving the rest |
| **Canary / rolling deploys** | Bad code affects 5% of users, not 100% |
| **Feature flags** | Turn off a broken feature in seconds without a deploy |
| **Chaos engineering** | Find the failure modes before they find you |

**Graceful degradation deserves emphasis** because it's cheap and interviewers love it. Amazon's
product page: if the recommendations service is down, the page still renders and sells the product —
minus a widget. If reviews are down, same. **The core transaction never depends on the periphery.**

🎙️ *"I'd make the recommendation call non-blocking with a 50 ms timeout and an empty fallback. A
degraded page beats a 500, and it means recommendations being down doesn't count as an outage."*

---

## SLA, SLO, SLI — and why the SLA is the least interesting one

- **SLI** (Indicator) — the actual measurement. "99.95% of requests returned 2xx in under 300 ms."
- **SLO** (Objective) — your internal target. "99.9% of requests under 300 ms." What you engineer to.
- **SLA** (Agreement) — the contractual promise with financial penalties. Always *looser* than your
  SLO, so you have margin before you owe anyone money.

**Error budget:** if your SLO is 99.9%, you may be unavailable 0.1% of the time — about 43 minutes a
month. That's not failure, it's *budget*. Spend it on shipping. If you're well under budget, you're
being too conservative and should ship faster; if you've blown it, freeze features and fix
reliability.

This reframes reliability from "never break" into a resource-allocation decision, which is why it
works as an organizational tool.
→ [SLIs, SLOs, SLAs](../08-observability/03-slo-sla-sli.md)

---

## In the real world

- **AWS S3's 2017 outage** was triggered by a typo in a command run during routine debugging, which
  removed more capacity than intended. Restarting the subsystems took hours because they hadn't been
  fully restarted in years. Lesson: your recovery path must be exercised, or you don't know whether
  it works.
- **GitLab's 2017 data loss** — an engineer deleted the wrong directory during an incident, and then
  discovered that **five separate backup mechanisms had all silently failed**. Lesson: an untested
  backup is not a backup. Restore drills, not backup jobs, are what give you durability.
- **Netflix's Chaos Monkey** randomly kills production instances during business hours, deliberately.
  If losing an instance can't be survived, you find out on a Tuesday afternoon with everyone
  available, not at 3 a.m. → [Chaos Engineering](../08-observability/06-chaos-engineering.md)

---

## 🚨 Interview traps

- **Accepting "highly available" without a number.** Ask which nines and what an outage costs.
- **Proposing five nines reflexively.** It's enormously expensive. Justify the target.
- **Forgetting availability multiplies through dependencies.** This is the highest-value point you
  can make about microservice designs.
- **Not identifying SPOFs.** Walk the diagram box by box. Interviewers are specifically checking for
  this.
- **Ignoring correlated failure.** "Three replicas gives six nines" is arithmetic, not reality — say
  "assuming independent failures, which they aren't, so we spread across AZs."
- **No graceful degradation.** Every non-critical dependency should have a timeout and a fallback.

---

## 🎙️ Soundbites

- *"What's our availability target, and what does an hour of downtime actually cost the business?
  That determines how much redundancy is worth buying."*
- *"With eight services in the request path at 99.9% each, our ceiling is about 99.2%. If we need
  better than that, we need fewer dependencies in the critical path or fallbacks for the
  non-essential ones."*
- *"Our availability is bounded by the database, since everything else is horizontally redundant.
  I'd focus on failover time there."*
- *"I'd rather reduce MTTR than chase MTBF — automatic failover taking us from 30 minutes to 30
  seconds buys more availability than any amount of hardening."*

---

## 🛠️ Try it

**1. Find the SPOFs.** Take any architecture you've built or seen. List every component. For each,
write what happens when it dies and how long recovery takes. The ones with no answer are your real
risks.

**2. Do the arithmetic.** For a system with a load balancer (99.99%), three app servers (99% each),
a cache (99.9%), and a database (99.95%), compute total availability. Then compute it again if the
cache is optional (the app works without it, just slower). Notice how much making one dependency
optional buys you.

**3. Kill something.** Run three service instances behind a load balancer with health checks. Kill
one mid-load-test. Measure exactly how many requests failed and how long until traffic rerouted.
That number *is* your MTTR for that failure mode. Then tune the health check interval and measure
again.

---

## Check yourself

<details>
<summary>1. You have five services in a request path, each 99.9% available. What's your ceiling, and what do you do about it?</summary>

0.999⁵ = **99.5%**, about 3.6 hours of downtime per year — worse than any individual service. Fixes,
in order of value: remove services from the critical path; make non-essential ones optional with
timeouts and fallbacks (a failed recommendations call shouldn't fail the request); add redundancy
*within* each service so its individual availability rises; and cache responses so a downstream
outage is survivable for a while.
</details>

<details>
<summary>2. Why is reducing MTTR usually cheaper than increasing MTBF?</summary>

Preventing failures means anticipating every failure mode — an unbounded problem, with diminishing
returns and high engineering cost. Recovering quickly is a bounded, general-purpose problem:
detect (health checks, monitoring), and respond (automatic failover, rollback, feature flags). One
recovery mechanism handles many failure causes. And arithmetically, going from a 4-hour to a 2-minute
recovery on a monthly failure takes you from 99.4% to 99.995% without preventing anything.
</details>

<details>
<summary>3. Your architecture has three replicas, and the math says 99.9999%. Why won't you get that?</summary>

The formula assumes independent failures. In reality: all three run the same code (a bad deploy
kills all three), may share a rack/AZ/region, share a certificate, share a config service, and share
a dependency. And failures correlate through load — when one dies, its traffic goes to the others,
which may then also die. Realistic figures land near 99.9–99.99%. Mitigations: multi-AZ, staggered
canary deploys, no shared fate in credentials/config, and enough headroom to absorb a lost instance.
</details>

<details>
<summary>4. What's an error budget and why is it useful organizationally?</summary>

If your SLO is 99.9%, you're permitted 0.1% unavailability — ~43 minutes a month. That's the error
budget. It converts reliability from an absolute ("never go down," which leads to never shipping)
into a quantity you spend. Budget remaining → ship faster, take risks. Budget exhausted → freeze
features and invest in reliability. It gives product and engineering a shared, non-emotional way to
decide between velocity and stability.
</details>

<details>
<summary>5. What is a gray failure and why is it so damaging?</summary>

A partial or degraded failure: the service is up and health checks pass, but it's slow, or wrong for
a subset of requests, or broken for one shard or one region. It's damaging because none of your
automation triggers — load balancers keep routing to it, no alert fires, no failover happens — so
it persists for hours and is discovered by users. Mitigations: deep health checks that exercise real
dependencies, per-shard and per-endpoint metrics rather than fleet averages, and alerting on
symptoms users feel (error rate, latency) rather than on process liveness.
</details>

---

## Further reading

- [Consistency Models](./13-consistency-models.md) — next
- [Failure Modes](../04-distributed-systems/02-failure-modes.md)
- [Resilience Patterns](../04-distributed-systems/13-resilience-patterns.md)
- [SLIs, SLOs, SLAs](../08-observability/03-slo-sla-sli.md)
- Google's [SRE Book](https://sre.google/books/) — free online, chapters 3–4 especially
