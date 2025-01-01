# Study Roadmap

Pick **one** track and commit to it. Switching tracks mid-way is how people end up six months in
with fifty half-read chapters and no ability to actually run a design round.

Every week has the same shape:

```
LEARN  (read the chapters)
   ↓
BUILD  (small hands-on task — code, config, or a diagram)
   ↓
EXPLAIN (say it out loud, unaided, in 3 minutes)
   ↓
APPLY  (a design problem that uses this week's material)
```

If you cannot do the EXPLAIN step without notes, you have not finished the week. Reading is not
learning. Retrieval is learning.

---

## 🎯 Standard Track — 12 Weeks

**Assumes:** ~8–10 hours/week. Fresh grad or early-career.
**Outcome:** You can confidently run a 45-minute design round for junior and mid-level roles.

### Week 1 — Orientation & the Physics of Computing

| Day | Do |
| --- | --- |
| 1 | [What Is System Design?](./00-getting-started/what-is-system-design.md), [How to Use This Guide](./00-getting-started/how-to-use-this-guide.md), [Prerequisites](./00-getting-started/prerequisites.md) |
| 2 | [Computer Fundamentals](./01-foundations/computer-fundamentals.md) |
| 3 | [Latency Numbers](./01-foundations/latency-numbers.md) — memorize the table |
| 4–5 | [Back-of-the-Envelope Estimation](./01-foundations/back-of-envelope-estimation.md) ⭐ |
| 6 | [Estimation Drills](./13-practice/estimation-drills.md) — do 15 of them |
| 7 | Review + explain "why is a disk seek 100,000× slower than RAM" out loud |

**BUILD:** Write a script that measures, on your own machine, the time for: 1M in-memory array
reads, 1000 random disk reads, 100 HTTP requests to a public API. Compare to the latency table.

### Week 2 — Networking

| Day | Do |
| --- | --- |
| 1 | [Networking 101](./01-foundations/networking-basics.md) |
| 2 | [TCP, UDP, IP](./01-foundations/tcp-udp-ip.md) |
| 3 | [DNS](./01-foundations/dns.md) |
| 4 | [HTTP, HTTPS, TLS](./01-foundations/http-https-tls.md) |
| 5 | [HTTP versions](./01-foundations/http-versions.md) |
| 6 | [Realtime: WebSockets, SSE, Polling](./02-building-blocks/realtime-communication.md) |
| 7 | Review — trace a request from browser to server and back, every hop, from memory |

**BUILD:** `dig` a domain and follow the resolution chain. Then `curl -v` an HTTPS endpoint and
annotate every line of the TLS handshake output.

### Week 3 — Performance, Scalability, Availability

| Day | Do |
| --- | --- |
| 1 | [Performance Metrics](./01-foundations/performance-metrics.md) — p50/p95/p99 |
| 2 | [Scalability](./01-foundations/scalability.md) |
| 3 | [Availability & Reliability](./01-foundations/availability-reliability.md) |
| 4 | [Consistency Models](./01-foundations/consistency-models.md) |
| 5 | [CAP & PACELC](./01-foundations/cap-and-pacelc.md) |
| 6–7 | [Scaling Story: 1 → 1 billion users](./10-performance/one-to-a-billion.md) ⭐ |

**EXPLAIN:** "Why does adding a server sometimes make a system slower?"

### Week 4 — First Building Blocks

| Day | Do |
| --- | --- |
| 1 | [Load Balancers](./02-building-blocks/load-balancers.md) |
| 2 | [Proxies](./02-building-blocks/proxies.md), [API Gateway](./02-building-blocks/api-gateway.md) |
| 3 | [CDN](./02-building-blocks/cdn.md) |
| 4–6 | [Caching — the complete guide](./02-building-blocks/caching.md) ⭐ |
| 7 | [Thundering Herd](./10-performance/thundering-herd.md), [Hot Keys](./10-performance/hot-keys.md) |

**BUILD:** Put Nginx in front of two toy HTTP servers. Round-robin them. Kill one. Watch what
happens. Add health checks. Watch what changes.

**APPLY:** [Design a URL Shortener](./12-case-studies/url-shortener.md) — first full case study.

### Week 5 — Databases I

| Day | Do |
| --- | --- |
| 1 | [SQL vs NoSQL](./02-building-blocks/databases-overview.md) |
| 2 | [Indexing](./02-building-blocks/indexing.md) |
| 3 | [Storage Engines: B-Tree vs LSM](./03-data-and-storage/storage-engines.md) |
| 4 | [Transactions & ACID](./03-data-and-storage/transactions.md) |
| 5 | [Isolation Levels](./03-data-and-storage/isolation-levels.md) |
| 6 | [Relational Modeling](./03-data-and-storage/relational-modeling.md) |
| 7 | Review |

**BUILD:** Take a table with 1M rows. Run a query without an index, `EXPLAIN` it. Add the index.
`EXPLAIN` again. Understand every line of both plans.

### Week 6 — Databases II: Scaling Data

| Day | Do |
| --- | --- |
| 1–2 | [Replication](./02-building-blocks/replication.md) |
| 3–4 | [Sharding & Partitioning](./02-building-blocks/sharding.md) |
| 5 | [Consistent Hashing](./02-building-blocks/consistent-hashing.md) ⭐ |
| 6 | [NoSQL Modeling](./03-data-and-storage/nosql-modeling.md), [Choosing a Database](./03-data-and-storage/choosing-a-database.md) |
| 7 | Review |

**APPLY:** [Design a Key-Value Store](./12-case-studies/key-value-store.md)

### Week 7 — Asynchrony

| Day | Do |
| --- | --- |
| 1–2 | [Message Queues & Pub/Sub](./02-building-blocks/message-queues.md) |
| 3–4 | [Kafka Deep Dive](./02-building-blocks/kafka.md) |
| 5 | [Background Jobs & Schedulers](./02-building-blocks/background-jobs.md) |
| 6 | [Idempotency](./04-distributed-systems/idempotency.md) ⭐ |
| 7 | [Retries, Timeouts, Jitter](./04-distributed-systems/retries-and-timeouts.md) |

**APPLY:** [Design a Notification System](./12-case-studies/notification-system.md)

### Week 8 — Distributed Systems Core

| Day | Do |
| --- | --- |
| 1 | [The 8 Fallacies](./04-distributed-systems/fallacies.md), [Failure Modes](./04-distributed-systems/failure-modes.md) |
| 2 | [Time & Clocks](./04-distributed-systems/time-and-clocks.md) |
| 3 | [Leader Election](./04-distributed-systems/leader-election.md), [Consensus](./04-distributed-systems/consensus.md) |
| 4 | [Quorums](./04-distributed-systems/quorums.md) |
| 5 | [Conflict Resolution](./04-distributed-systems/conflict-resolution.md) |
| 6 | [Saga Pattern](./04-distributed-systems/saga-pattern.md), [2PC](./04-distributed-systems/distributed-transactions.md) |
| 7 | [Resilience Patterns](./04-distributed-systems/resilience-patterns.md) |

### Week 9 — Architecture & APIs

| Day | Do |
| --- | --- |
| 1 | [Monolith vs Microservices](./05-architecture-patterns/monolith-vs-microservices.md) |
| 2 | [Service Decomposition](./05-architecture-patterns/service-decomposition.md) |
| 3 | [Event-Driven Architecture](./05-architecture-patterns/event-driven-architecture.md) |
| 4 | [REST](./06-api-design/rest.md), [Principles](./06-api-design/principles.md) |
| 5 | [gRPC](./06-api-design/grpc.md), [GraphQL](./06-api-design/graphql.md) |
| 6 | [Pagination](./06-api-design/pagination.md), [Versioning](./06-api-design/versioning.md) |
| 7 | [Anti-Patterns](./05-architecture-patterns/anti-patterns.md) |

### Week 10 — Security, Observability, Deployment

| Day | Do |
| --- | --- |
| 1 | [AuthN vs AuthZ](./07-security/authn-vs-authz.md), [Sessions/JWT/OAuth](./07-security/sessions-jwt-oauth.md) |
| 2 | [Encryption](./07-security/encryption.md), [OWASP Top 10](./07-security/owasp-top-10.md) |
| 3 | [Three Pillars of Observability](./08-observability/three-pillars.md) |
| 4 | [SLI/SLO/SLA](./08-observability/slo-sla-sli.md) |
| 5 | [Containers](./09-deployment-and-infra/containers.md), [Kubernetes](./09-deployment-and-infra/kubernetes.md) |
| 6 | [Deployment Strategies](./09-deployment-and-infra/deployment-strategies.md) |
| 7 | [Multi-Region & DR](./09-deployment-and-infra/multi-region-and-dr.md) |

### Week 11 — Interview Technique

| Day | Do |
| --- | --- |
| 1 | [The Framework](./11-interview-framework/the-framework.md) ⭐ |
| 2 | [Requirements Gathering](./11-interview-framework/requirements-gathering.md) |
| 3 | [Drawing Diagrams](./11-interview-framework/drawing-diagrams.md), [Deep Dives](./11-interview-framework/deep-dives.md) |
| 4 | [Trade-off Vocabulary](./11-interview-framework/tradeoff-vocabulary.md), [Rubrics](./11-interview-framework/rubrics.md) |
| 5 | [Common Mistakes](./11-interview-framework/common-mistakes.md) |
| 6–7 | 2 timed mock interviews using [Mock Scripts](./11-interview-framework/mock-interviews.md) |

### Week 12 — Case Study Blitz

One full case study per day, **timed at 45 minutes**, no notes. Then read the writeup and grade
yourself with the [Self-Grading Checklist](./13-practice/self-grading-checklist.md).

1. [Twitter](./12-case-studies/twitter.md)
2. [Chat System](./12-case-studies/chat-system.md)
3. [Video Streaming](./12-case-studies/video-streaming.md)
4. [Ride Hailing](./12-case-studies/ride-hailing.md)
5. [E-Commerce](./12-case-studies/e-commerce.md)
6. [Typeahead](./12-case-studies/typeahead.md)
7. Your weakest one, again.

---

## 🔥 Sprint Track — 4 Weeks

For engineers with real experience who need to convert it into interview performance.

- **Week 1:** [Back-of-envelope](./01-foundations/back-of-envelope-estimation.md) ⭐,
  [Latency numbers](./01-foundations/latency-numbers.md),
  [CAP/PACELC](./01-foundations/cap-and-pacelc.md),
  [Caching](./02-building-blocks/caching.md) ⭐,
  [Load Balancers](./02-building-blocks/load-balancers.md),
  [Sharding](./02-building-blocks/sharding.md),
  [Replication](./02-building-blocks/replication.md),
  [Consistent Hashing](./02-building-blocks/consistent-hashing.md) ⭐
- **Week 2:** [Kafka](./02-building-blocks/kafka.md),
  [Idempotency](./04-distributed-systems/idempotency.md) ⭐,
  [Saga](./04-distributed-systems/saga-pattern.md),
  [Consensus](./04-distributed-systems/consensus.md),
  [Resilience Patterns](./04-distributed-systems/resilience-patterns.md),
  [Event-Driven](./05-architecture-patterns/event-driven-architecture.md)
- **Week 3:** [The Framework](./11-interview-framework/the-framework.md) ⭐ +
  [Common Mistakes](./11-interview-framework/common-mistakes.md) + Tier-1 and Tier-2 case studies,
  two per day.
- **Week 4:** Timed mocks daily. Tier-3 case studies. Company-specific prep from
  [14 — Company Guides](./14-company-guides/).

---

## 🧱 Deep Track — 24 Weeks

The Standard track at half speed, plus:

- Every chapter in Parts 3, 4, and 5 in full (not just the ones listed above).
- All of [15 — Resources](./15-resources/): read *Designing Data-Intensive Applications* alongside
  Weeks 5–12, one chapter per week.
- The [foundational papers](./15-resources/foundational-papers.md): Google File System, MapReduce,
  Bigtable, Dynamo, Spanner, Raft, Kafka. One paper every two weeks.
- All of [Build-It-Yourself Projects](./13-practice/build-it-projects.md) — actually build a
  key-value store, a rate limiter, and a mini message queue. Nothing teaches replication like
  writing replication.
- Weeks 21–24: case studies from all three tiers, plus mocks with real humans.

---

## Progress tracker

Copy this into an issue or a local file and tick as you go.

```
Part 0  Getting Started        [ ]
Part 1  Foundations            [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
Part 2  Building Blocks        [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
Part 3  Data & Storage         [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
Part 4  Distributed Systems    [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
Part 5  Architecture Patterns  [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
Part 6  API Design             [ ][ ][ ][ ][ ][ ][ ][ ]
Part 7  Security               [ ][ ][ ][ ][ ][ ][ ]
Part 8  Observability          [ ][ ][ ][ ][ ][ ]
Part 9  Deployment & Infra     [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
Part 10 Performance            [ ][ ][ ][ ][ ][ ][ ]
Part 11 Interview Framework    [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
Part 12 Case Studies           [ ] × 35
Part 13 Practice               [ ][ ][ ][ ][ ][ ][ ]
Part 14 Company Guides         [ ][ ][ ][ ][ ][ ][ ]
```
