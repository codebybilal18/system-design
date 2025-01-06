# What Is System Design?

> The discipline of deciding how the pieces of software fit together, under constraints you did not
> choose, to serve people you will never meet.

**Prerequisites:** none
**Time to read:** ~12 minutes

---

## Start with something you've already built

You built a to-do app. Maybe in a university project, maybe a tutorial. It had:

- A React or HTML frontend
- An Express / Django / Spring backend
- A PostgreSQL or MongoDB database
- All three running on your laptop

That is a system. You already did system design — you just did it for one user (you), on one
machine, with zero money at stake, and nothing bad happened when it broke.

**System design is what happens when you remove those four gifts.**

| Your to-do app | The real world |
| --- | --- |
| 1 user | 40 million users |
| One machine | 2,000 machines in 5 countries |
| Restart when broken | Breaking costs $50,000/minute |
| Data loss = whatever | Data loss = lawsuit |
| Latency = instant (localhost) | User in Karachi, server in Virginia: 250 ms round trip minimum |
| You own everything | Twelve teams own pieces of it |

Every technique in this repository exists because one of those columns turned into the other.

---

## A concrete example: the moment design starts to matter

Here is your to-do app's "get my tasks" endpoint:

```python
@app.get("/tasks")
def get_tasks(user_id):
    return db.query("SELECT * FROM tasks WHERE user_id = ?", user_id)
```

On your laptop this returns in 3 milliseconds. Ship it. Now watch it die, one step at a time.

**Day 1 — 100 users.** Works perfectly. Nothing to do.

**Day 30 — 10,000 users.** Some queries take 800 ms. Why? The `tasks` table has 2 million rows and
there is no index on `user_id`, so the database scans every row on every request.
→ You need [Indexing](../02-building-blocks/07-indexing.md).

**Day 90 — 200,000 users.** The single server is at 100% CPU. Every request queues behind others.
→ You need [Horizontal Scaling](../01-foundations/11-scalability.md) and a
[Load Balancer](../02-building-blocks/01-load-balancers.md).

**Day 120.** Now there are 5 servers, but user sessions were stored in each server's memory, so
users get logged out randomly depending on which server they hit.
→ You need [Stateless Services](../01-foundations/11-scalability.md#stateless-vs-stateful) and a
shared session store.

**Day 180 — 2 million users.** The database is now the bottleneck; 5 app servers all hammer one
PostgreSQL instance. Reads are 95% of traffic.
→ You need [Read Replicas](../02-building-blocks/08-replication.md) and a
[Cache](../02-building-blocks/05-caching.md).

**Day 240.** A celebrity user with 400,000 shared tasks makes one cache key so hot that the Redis
node serving it saturates its network card.
→ You need to understand [Hot Keys](../10-performance/04-hot-keys.md).

**Day 365 — 40 million users.** One database can no longer hold the data.
→ You need [Sharding](../02-building-blocks/09-sharding.md), which forces you to give up cross-user
joins and transactions, which changes your product.

**Day 400.** You expand to Dubai and Singapore. A user in Dubai waits 300 ms for every request
because the database is in Virginia.
→ You need [Multi-Region](../09-deployment-and-infra/08-multi-region-and-dr.md) — and now you must
choose between consistency and latency, which is [CAP/PACELC](../01-foundations/14-cap-and-pacelc.md).

**Day 450.** A network partition between regions means two users edit the same task in two regions
simultaneously. Which write wins?
→ You need [Conflict Resolution](../04-distributed-systems/08-conflict-resolution.md).

Notice what happened. **Nothing about the feature changed.** "Show me my tasks" is the same product
requirement on day 1 and day 450. Everything that changed was scale, geography, money, and
failure — and each of those forced a design decision with a cost attached.

That is the whole field. That's it. You are learning the ordered list of things that break, and
what to do about each one.

---

## The four questions every design answers

Whatever the system, you are always answering the same four questions:

### 1. What does it need to do? (Functional requirements)

"Users can post a tweet. Followers see it in their feed." Concrete behaviours.

Most candidates rush this. Most interviews are lost here — because if you design the wrong system
beautifully, you still designed the wrong system.
→ [Requirements Gathering](../11-interview-framework/02-requirements-gathering.md)

### 2. How well does it need to do it? (Non-functional requirements)

- **Scale:** how many users, how many requests per second, how much data?
- **Latency:** is 200 ms fine, or does it need to be 10 ms?
- **Availability:** can it be down for 5 minutes a month? 5 seconds?
- **Consistency:** if two people see different answers for one second, is that a bug or a shrug?
- **Durability:** if we lose this data, does someone get fired, sued, or neither?

These constraints do more to determine the architecture than the features do. A chat app that
tolerates 2 seconds of delay and a trading system that requires 2 microseconds are the same feature
and completely different systems.

### 3. What are the pieces, and how do they talk?

Servers, databases, caches, queues, load balancers. The boxes-and-arrows diagram. This is what
people *think* system design is. It's about 25% of it.

### 4. What breaks, and what happens when it does?

The disk fills. The network partitions. A deploy goes bad. A downstream service takes 30 seconds
instead of 30 milliseconds. Traffic goes 10× in one minute because of a TV ad.

**Senior engineers are distinguished almost entirely by how much time they spend on question 4.**
Juniors design the happy path. Seniors design the failure path.

---

## 🧠 Mental model: designing a restaurant

You are opening a restaurant. Not writing code — running a kitchen.

| Restaurant | System |
| --- | --- |
| Customers | Users / clients |
| Host at the door seating people at tables | [Load balancer](../02-building-blocks/01-load-balancers.md) |
| Waiters taking orders | [API servers](../01-foundations/07-client-server-model.md) |
| Kitchen cooking food | Backend services / workers |
| The order rail where tickets hang | [Message queue](../02-building-blocks/10-message-queues.md) |
| Pantry and walk-in freezer | [Database](../02-building-blocks/06-databases-overview.md) |
| Pre-made sauces on the line | [Cache](../02-building-blocks/05-caching.md) |
| A second identical kitchen in another city | [Multi-region](../09-deployment-and-infra/08-multi-region-and-dr.md) |
| Menu | [API contract](../06-api-design/01-principles.md) |
| Chef shouting "86 the salmon!" | [Circuit breaker](../04-distributed-systems/13-resilience-patterns.md) |
| A tour bus arrives unannounced | Traffic spike / [thundering herd](../10-performance/05-thundering-herd.md) |
| Health inspector | [Monitoring](../08-observability/02-monitoring-and-alerting.md) |

Now the design questions become obvious, and they're the same ones:

- Should the waiter wait at the kitchen window for the food (**synchronous**) or hang the ticket and
  go serve other tables (**asynchronous**)? The second serves more customers with the same staff.
- Should you pre-chop onions in the morning (**cache warming**) or chop them per order (**compute on
  read**)? Pre-chopping is faster to serve but you throw away what you don't sell.
- If the kitchen is overwhelmed, do you keep seating people (**unbounded queue** → everyone waits
  two hours and leaves angry) or tell people at the door there's a 40-minute wait (**backpressure**
  → some leave immediately, but the ones who stay get served properly)?
- One waiter for 5 tables or 20? (**Connection pooling** and concurrency limits.)

You already have intuitions about restaurants. This entire repo is teaching you the same intuitions
about computers — plus the arithmetic to prove which choice is right.

---

## What system design is *not*

**It is not memorizing architectures.** "Twitter uses fan-out on write" is a fact. Knowing *why*
they chose it, *when* it breaks (celebrities with 100M followers), and *what they do instead*
(hybrid fan-out) is design. Interviewers can tell the difference in about ninety seconds.

**It is not choosing the newest technology.** Reaching for Kubernetes, Kafka, and a microservice
mesh to serve 500 users is a *negative* signal. The correct answer to many problems is "one
Postgres instance and a cache."

**It is not knowing every tool.** You need to know maybe fifteen categories of component and their
trade-offs. Whether the queue is SQS, RabbitMQ, or Kafka matters far less than knowing you need a
queue and what it buys you.

**It is not one right answer.** There is no answer key. There are defensible designs and
indefensible ones. "It depends" is a legitimate opening — as long as the next sentence is "and here
is what it depends on."

---

## Why it's on every interview loop

Companies do not run design interviews to check whether you've read a book. They run them because
the interview is a cheap simulation of the job:

| The interview tests | Because on the job you must |
| --- | --- |
| Do you ask what the problem is before solving it? | Product specs are always ambiguous |
| Can you estimate? | Decide if something needs 3 servers or 300, before building it |
| Do you reason about trade-offs or recite? | Every real decision has a cost |
| Do you handle failure? | Everything fails, constantly |
| Can you explain your thinking clearly? | You have to convince a team |
| Do you know when to stop? | Over-engineering wastes months |

That last row surprises people. Proposing a simpler design and *justifying why the complex one
isn't needed yet* often scores higher than the complex design.

---

## 🚨 What beginners get wrong on day one

- **Thinking there's a "correct" architecture to memorize.** There isn't. There's a way of thinking.
- **Learning tools instead of concepts.** Redis will be replaced. "Keep hot data close to compute"
  will not.
- **Skipping the arithmetic.** If you can't say whether your design needs 10 servers or 10,000,
  you're not designing, you're decorating.
- **Believing you need to have worked at scale to learn this.** You don't. You need to understand
  the constraints, and constraints can be taught.

---

## 🎙️ Soundbites

- *"Before I draw anything, I want to pin down scale and latency targets — those two numbers decide
  most of this design."*
- *"The simplest thing that works here is a single Postgres with a read replica. Let me show you the
  numbers, and then where it breaks, so we know when we'd need to shard."*
- *"That's the happy path. Let me walk through what happens when this queue backs up."*

---

## 🛠️ Try it

Take an app you use daily — WhatsApp, Careem, Instagram, your university portal. Spend 15 minutes
writing down, in plain English:

1. Three things it must do.
2. What "too slow" would feel like, in milliseconds.
3. One thing that would be catastrophic if it failed, and one thing that would just be annoying.
4. One place you suspect the data is *not* instantly consistent everywhere. (Hint: like counts.)

Keep this note. Re-read it after Week 6 of the [roadmap](../ROADMAP.md). The difference in what you
notice is the measure of your progress.

---

## Check yourself

<details>
<summary>1. Your app works fine at 1,000 users and falls over at 100,000. Name three completely different things that could be the bottleneck.</summary>

Database CPU (unindexed queries or too many connections), application server CPU/memory (single
instance saturated), and network/bandwidth limits. Also: connection pool exhaustion, a single-threaded
component, disk IOPS, or an external API rate-limiting you. The point is that "it's slow" is never
an answer — you must localize it. See [Finding Bottlenecks](../10-performance/01-finding-bottlenecks.md).
</details>

<details>
<summary>2. Why is "we'll use microservices" a bad opening statement in a design interview?</summary>

Because it's a solution before a problem. Microservices solve *organizational* scaling (many teams
shipping independently) at the cost of operational complexity, network failures between every call,
and distributed transactions. If the interviewer hasn't told you there are 200 engineers, you've
imported a large cost for no stated benefit. See
[Monolith vs Microservices](../05-architecture-patterns/01-monolith-vs-microservices.md).
</details>

<details>
<summary>3. Give an example where showing stale data for 10 seconds is fine, and one where it's a disaster.</summary>

Fine: a YouTube view counter, a Twitter like count, a "trending" list. Disaster: your bank account
balance right before you authorize a transfer, seat availability in a ticket sale, or an inventory
count during a flash sale (you'll oversell). This is why
[consistency models](../01-foundations/13-consistency-models.md) are a per-feature decision, not a
per-system one.
</details>

<details>
<summary>4. What's the difference between a functional and a non-functional requirement?</summary>

Functional = *what it does* ("a user can upload a video"). Non-functional = *how well* ("uploads up
to 4 GB, playback starts within 2 s, available 99.95% of the time, videos never lost"). The
non-functional requirements are what actually drive the architecture.
</details>

<details>
<summary>5. Why do senior engineers spend so much time on failure cases?</summary>

Because at scale, rare events are constant. If a disk fails once per 3 years and you have 10,000
disks, you lose roughly 9 disks a day. Anything that *can* happen *is* happening right now,
somewhere in your fleet. Designs that assume success are designs that assume a fleet of one.
See [Failure Modes](../04-distributed-systems/02-failure-modes.md).
</details>

---

## Further reading

- [How to Use This Guide](./02-how-to-use-this-guide.md) — read this next.
- [Prerequisites & Self-Assessment](./03-prerequisites.md) — check whether you're ready.
- [The Interview Formats You'll Face](./04-interview-formats.md)
