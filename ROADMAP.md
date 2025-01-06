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
| 1 | [What Is System Design?](./00-getting-started/01-what-is-system-design.md), [How to Use This Guide](./00-getting-started/02-how-to-use-this-guide.md), [Prerequisites](./00-getting-started/03-prerequisites.md) |
| 2 | [Computer Fundamentals](./01-foundations/01-computer-fundamentals.md) |
| 3 | [Latency Numbers](./01-foundations/08-latency-numbers.md) — memorize the table |
| 4–5 | [Back-of-the-Envelope Estimation](./01-foundations/09-back-of-envelope-estimation.md) ⭐ |
| 6 | [Estimation Drills](./13-practice/02-estimation-drills.md) — do 15 of them |
| 7 | Review + explain "why is a disk seek 100,000× slower than RAM" out loud |

**BUILD:** Write a script that measures, on your own machine, the time for: 1M in-memory array
reads, 1000 random disk reads, 100 HTTP requests to a public API. Compare to the latency table.

### Week 2 — Networking

| Day | Do |
| --- | --- |
| 1 | [Networking 101](./01-foundations/02-networking-basics.md) |
| 2 | [TCP, UDP, IP](./01-foundations/03-tcp-udp-ip.md) |
| 3 | [DNS](./01-foundations/04-dns.md) |
| 4 | [HTTP, HTTPS, TLS](./01-foundations/05-http-https-tls.md) |
| 5 | [HTTP versions](./01-foundations/06-http-versions.md) |
| 6 | [Realtime: WebSockets, SSE, Polling](./02-building-blocks/20-realtime-communication.md) |
| 7 | Review — trace a request from browser to server and back, every hop, from memory |

**BUILD:** `dig` a domain and follow the resolution chain. Then `curl -v` an HTTPS endpoint and
annotate every line of the TLS handshake output.

### Week 3 — Performance, Scalability, Availability

| Day | Do |
| --- | --- |
| 1 | [Performance Metrics](./01-foundations/10-performance-metrics.md) — p50/p95/p99 |
| 2 | [Scalability](./01-foundations/11-scalability.md) |
| 3 | [Availability & Reliability](./01-foundations/12-availability-reliability.md) |
| 4 | [Consistency Models](./01-foundations/13-consistency-models.md) |
| 5 | [CAP & PACELC](./01-foundations/14-cap-and-pacelc.md) |
| 6–7 | [Scaling Story: 1 → 1 billion users](./10-performance/07-one-to-a-billion.md) ⭐ |

**EXPLAIN:** "Why does adding a server sometimes make a system slower?"

### Week 4 — First Building Blocks

| Day | Do |
| --- | --- |
| 1 | [Load Balancers](./02-building-blocks/01-load-balancers.md) |
| 2 | [Proxies](./02-building-blocks/02-proxies.md), [API Gateway](./02-building-blocks/03-api-gateway.md) |
| 3 | [CDN](./02-building-blocks/04-cdn.md) |
| 4–6 | [Caching — the complete guide](./02-building-blocks/05-caching.md) ⭐ |
| 7 | [Thundering Herd](./10-performance/05-thundering-herd.md), [Hot Keys](./10-performance/04-hot-keys.md) |

**BUILD:** Put Nginx in front of two toy HTTP servers. Round-robin them. Kill one. Watch what
happens. Add health checks. Watch what changes.

**APPLY:** [Design a URL Shortener](./12-case-studies/01-url-shortener.md) — first full case study.

### Week 5 — Databases I

| Day | Do |
| --- | --- |
| 1 | [SQL vs NoSQL](./02-building-blocks/06-databases-overview.md) |
| 2 | [Indexing](./02-building-blocks/07-indexing.md) |
| 3 | [Storage Engines: B-Tree vs LSM](./03-data-and-storage/01-storage-engines.md) |
| 4 | [Transactions & ACID](./03-data-and-storage/02-transactions.md) |
| 5 | [Isolation Levels](./03-data-and-storage/03-isolation-levels.md) |
| 6 | [Relational Modeling](./03-data-and-storage/04-relational-modeling.md) |
| 7 | Review |

**BUILD:** Take a table with 1M rows. Run a query without an index, `EXPLAIN` it. Add the index.
`EXPLAIN` again. Understand every line of both plans.

### Week 6 — Databases II: Scaling Data

| Day | Do |
| --- | --- |
| 1–2 | [Replication](./02-building-blocks/08-replication.md) |
| 3–4 | [Sharding & Partitioning](./02-building-blocks/09-sharding.md) |
| 5 | [Consistent Hashing](./02-building-blocks/14-consistent-hashing.md) ⭐ |
| 6 | [NoSQL Modeling](./03-data-and-storage/05-nosql-modeling.md), [Choosing a Database](./03-data-and-storage/06-choosing-a-database.md) |
| 7 | Review |

**APPLY:** [Design a Key-Value Store](./12-case-studies/04-key-value-store.md)

### Week 7 — Asynchrony

| Day | Do |
| --- | --- |
| 1–2 | [Message Queues & Pub/Sub](./02-building-blocks/10-message-queues.md) |
| 3–4 | [Kafka Deep Dive](./02-building-blocks/11-kafka.md) |
| 5 | [Background Jobs & Schedulers](./02-building-blocks/19-background-jobs.md) |
| 6 | [Idempotency](./04-distributed-systems/11-idempotency.md) ⭐ |
| 7 | [Retries, Timeouts, Jitter](./04-distributed-systems/14-retries-and-timeouts.md) |

**APPLY:** [Design a Notification System](./12-case-studies/06-notification-system.md)

### Week 8 — Distributed Systems Core

| Day | Do |
| --- | --- |
| 1 | [The 8 Fallacies](./04-distributed-systems/01-fallacies.md), [Failure Modes](./04-distributed-systems/02-failure-modes.md) |
| 2 | [Time & Clocks](./04-distributed-systems/03-time-and-clocks.md) |
| 3 | [Leader Election](./04-distributed-systems/04-leader-election.md), [Consensus](./04-distributed-systems/05-consensus.md) |
| 4 | [Quorums](./04-distributed-systems/06-quorums.md) |
| 5 | [Conflict Resolution](./04-distributed-systems/08-conflict-resolution.md) |
| 6 | [Saga Pattern](./04-distributed-systems/10-saga-pattern.md), [2PC](./04-distributed-systems/09-distributed-transactions.md) |
| 7 | [Resilience Patterns](./04-distributed-systems/13-resilience-patterns.md) |

### Week 9 — Architecture & APIs

| Day | Do |
| --- | --- |
| 1 | [Monolith vs Microservices](./05-architecture-patterns/01-monolith-vs-microservices.md) |
| 2 | [Service Decomposition](./05-architecture-patterns/02-service-decomposition.md) |
| 3 | [Event-Driven Architecture](./05-architecture-patterns/03-event-driven-architecture.md) |
| 4 | [REST](./06-api-design/02-rest.md), [Principles](./06-api-design/01-principles.md) |
| 5 | [gRPC](./06-api-design/04-grpc.md), [GraphQL](./06-api-design/03-graphql.md) |
| 6 | [Pagination](./06-api-design/05-pagination.md), [Versioning](./06-api-design/06-versioning.md) |
| 7 | [Anti-Patterns](./05-architecture-patterns/12-anti-patterns.md) |

### Week 10 — Security, Observability, Deployment

| Day | Do |
| --- | --- |
| 1 | [AuthN vs AuthZ](./07-security/01-authn-vs-authz.md), [Sessions/JWT/OAuth](./07-security/02-sessions-jwt-oauth.md) |
| 2 | [Encryption](./07-security/03-encryption.md), [OWASP Top 10](./07-security/05-owasp-top-10.md) |
| 3 | [Three Pillars of Observability](./08-observability/01-three-pillars.md) |
| 4 | [SLI/SLO/SLA](./08-observability/03-slo-sla-sli.md) |
| 5 | [Containers](./09-deployment-and-infra/01-containers.md), [Kubernetes](./09-deployment-and-infra/02-kubernetes.md) |
| 6 | [Deployment Strategies](./09-deployment-and-infra/04-deployment-strategies.md) |
| 7 | [Multi-Region & DR](./09-deployment-and-infra/08-multi-region-and-dr.md) |

### Week 11 — Interview Technique

| Day | Do |
| --- | --- |
| 1 | [The Framework](./11-interview-framework/01-the-framework.md) ⭐ |
| 2 | [Requirements Gathering](./11-interview-framework/02-requirements-gathering.md) |
| 3 | [Drawing Diagrams](./11-interview-framework/04-drawing-diagrams.md), [Deep Dives](./11-interview-framework/05-deep-dives.md) |
| 4 | [Trade-off Vocabulary](./11-interview-framework/06-tradeoff-vocabulary.md), [Rubrics](./11-interview-framework/07-rubrics.md) |
| 5 | [Common Mistakes](./11-interview-framework/08-common-mistakes.md) |
| 6–7 | 2 timed mock interviews using [Mock Scripts](./11-interview-framework/11-mock-interviews.md) |

### Week 12 — Case Study Blitz

One full case study per day, **timed at 45 minutes**, no notes. Then read the writeup and grade
yourself with the [Self-Grading Checklist](./13-practice/05-self-grading-checklist.md).

1. [Twitter](./12-case-studies/08-twitter.md)
2. [Chat System](./12-case-studies/11-chat-system.md)
3. [Video Streaming](./12-case-studies/12-video-streaming.md)
4. [Ride Hailing](./12-case-studies/14-ride-hailing.md)
5. [E-Commerce](./12-case-studies/19-e-commerce.md)
6. [Typeahead](./12-case-studies/16-typeahead.md)
7. Your weakest one, again.

---

## 🔥 Sprint Track — 4 Weeks

For engineers with real experience who need to convert it into interview performance.

- **Week 1:** [Back-of-envelope](./01-foundations/09-back-of-envelope-estimation.md) ⭐,
  [Latency numbers](./01-foundations/08-latency-numbers.md),
  [CAP/PACELC](./01-foundations/14-cap-and-pacelc.md),
  [Caching](./02-building-blocks/05-caching.md) ⭐,
  [Load Balancers](./02-building-blocks/01-load-balancers.md),
  [Sharding](./02-building-blocks/09-sharding.md),
  [Replication](./02-building-blocks/08-replication.md),
  [Consistent Hashing](./02-building-blocks/14-consistent-hashing.md) ⭐
- **Week 2:** [Kafka](./02-building-blocks/11-kafka.md),
  [Idempotency](./04-distributed-systems/11-idempotency.md) ⭐,
  [Saga](./04-distributed-systems/10-saga-pattern.md),
  [Consensus](./04-distributed-systems/05-consensus.md),
  [Resilience Patterns](./04-distributed-systems/13-resilience-patterns.md),
  [Event-Driven](./05-architecture-patterns/03-event-driven-architecture.md)
- **Week 3:** [The Framework](./11-interview-framework/01-the-framework.md) ⭐ +
  [Common Mistakes](./11-interview-framework/08-common-mistakes.md) + Tier-1 and Tier-2 case studies,
  two per day.
- **Week 4:** Timed mocks daily. Tier-3 case studies. Company-specific prep from
  [14 — Company Guides](./14-company-guides/).

---

## 🧱 Deep Track — 24 Weeks

The Standard track at half speed, plus:

- Every chapter in Parts 3, 4, and 5 in full (not just the ones listed above).
- All of [15 — Resources](./15-resources/): read *Designing Data-Intensive Applications* alongside
  Weeks 5–12, one chapter per week.
- The [foundational papers](./15-resources/03-foundational-papers.md): Google File System, MapReduce,
  Bigtable, Dynamo, Spanner, Raft, Kafka. One paper every two weeks.
- All of [Build-It-Yourself Projects](./13-practice/06-build-it-projects.md) — actually build a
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
