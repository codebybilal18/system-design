# The System Design Handbook

> A complete, beginner-first path from *"I just graduated and I don't know what a load balancer is"*
> to *"I can confidently design and defend a distributed system in a Google interview."*

This repository is a **course**, not a cheat sheet. Every concept is explained from first
principles, with the *why* before the *what*, worked numbers, diagrams, real-world war stories,
and practice problems with full solutions.

No prior distributed-systems knowledge is assumed. If you can write a for-loop and you have
built (or seen) a CRUD web app, you have enough to start.

> ⚡ **Prepping for an interview and short on time?** You do **not** need to read all 16 parts. Start with
> the **[Interview Crash Course](./INTERVIEW-CRASH-COURSE.md)** — the curated 80/20 path (~30 chapters, ~10
> case studies, a 1–3 week plan) through the material that actually gets tested.

---

## Who this is for

| You are | Start at | Target |
| --- | --- | --- |
| A university student / fresh grad, zero industry experience | [00 — Getting Started](./00-getting-started/) | Junior / Associate SWE, internships |
| 1–3 years experience, comfortable coding, shaky on architecture | [01 — Foundations](./01-foundations/) (skim), then [02 — Building Blocks](./02-building-blocks/) | Mid-level SWE (SDE-2, L4) |
| 4+ years, want to pass senior-level design rounds | [04 — Distributed Systems](./04-distributed-systems/) and [12 — Case Studies](./12-case-studies/) | Senior SWE (L5), Staff |
| Interview is next week | [⚡ Interview Crash Course](./INTERVIEW-CRASH-COURSE.md) | Damage control 🙂 |

**Target companies this guide prepares you for:**

- **Local / regional (Pakistan, South Asia):** Tkxel, Motive, Educative, Systems Ltd, Arbisoft,
  VentureDive, 10Pearls, Careem, Bazaar, Retailo, Devsinc, Netsol.
- **MENA / SEA scale-ups:** Noon, Talabat, Careem, Swvl, Tabby, Tamara, Grab, Gojek, Delivery Hero.
- **Global / Big Tech:** Google, Meta, Amazon, Microsoft, Netflix, Uber, Stripe, Atlassian,
  Datadog, Cloudflare, Shopify.

The bar differs (see [14 — Company Guides](./14-company-guides/)), but the *material* is the same.
What changes is depth, and how much of it you must produce unprompted.

---

## How to use this repo

1. **Read [How to Use This Guide](./00-getting-started/02-how-to-use-this-guide.md) first.** It explains
   the study loop (learn → build → explain → mock) that actually makes this stick.
2. **Follow a track** from [ROADMAP.md](./ROADMAP.md) — there are 4-week, 12-week, and 24-week plans.
3. **Do not skip the numbers.** [Back-of-the-Envelope Estimation](./01-foundations/09-back-of-envelope-estimation.md)
   is the single highest-leverage chapter in this repo.
4. **Explain out loud.** Every chapter ends with *"Explain it to a five-year-old"* prompts and
   *Interview Soundbites*. Say them to a wall. Seriously.

Each folder has its own `README.md` index. Each chapter is self-contained and links to what it depends on.

---

## Table of Contents

### Part 0 — Getting Started
> Orientation. What this field even is, and how to study it.

- [What Is System Design?](./00-getting-started/01-what-is-system-design.md)
- [How to Use This Guide](./00-getting-started/02-how-to-use-this-guide.md)
- [Prerequisites & Self-Assessment](./00-getting-started/03-prerequisites.md)
- [The Interview Formats You'll Face](./00-getting-started/04-interview-formats.md)
- [Glossary — every term in this repo, in one page](./00-getting-started/05-glossary.md)

### Part 1 — Foundations
> The physics of computing. Everything later is a consequence of these constraints.

- [How a Computer Actually Runs Your Server](./01-foundations/01-computer-fundamentals.md)
- [Networking 101: The Journey of a Request](./01-foundations/02-networking-basics.md)
- [IP, TCP, and UDP](./01-foundations/03-tcp-udp-ip.md)
- [DNS: The Internet's Phone Book](./01-foundations/04-dns.md)
- [HTTP, HTTPS, and TLS](./01-foundations/05-http-https-tls.md)
- [HTTP/1.1 vs HTTP/2 vs HTTP/3](./01-foundations/06-http-versions.md)
- [Client–Server, Peer-to-Peer, and Everything Between](./01-foundations/07-client-server-model.md)
- [Latency Numbers Every Engineer Should Know](./01-foundations/08-latency-numbers.md)
- [Back-of-the-Envelope Estimation](./01-foundations/09-back-of-envelope-estimation.md) ⭐
- [Performance: Latency, Throughput, and Percentiles](./01-foundations/10-performance-metrics.md)
- [Scalability: Vertical vs Horizontal](./01-foundations/11-scalability.md)
- [Availability, Reliability, and the Nines](./01-foundations/12-availability-reliability.md)
- [Consistency Models](./01-foundations/13-consistency-models.md)
- [CAP Theorem (and why PACELC is better)](./01-foundations/14-cap-and-pacelc.md)
- [Concurrency, Parallelism, Threads, and Async](./01-foundations/15-concurrency-basics.md)
- [Serialization: JSON, Protobuf, Avro, Thrift](./01-foundations/16-serialization.md)

### Part 2 — Building Blocks
> The Lego bricks. Every system you will ever design is these, arranged differently.

- [Load Balancers](./02-building-blocks/01-load-balancers.md)
- [Proxies: Forward and Reverse](./02-building-blocks/02-proxies.md)
- [API Gateway](./02-building-blocks/03-api-gateway.md)
- [CDN — Content Delivery Networks](./02-building-blocks/04-cdn.md)
- [Caching — The Complete Guide](./02-building-blocks/05-caching.md) ⭐
- [Databases: SQL vs NoSQL](./02-building-blocks/06-databases-overview.md)
- [Database Indexing](./02-building-blocks/07-indexing.md)
- [Replication](./02-building-blocks/08-replication.md)
- [Sharding & Partitioning](./02-building-blocks/09-sharding.md)
- [Message Queues & Pub/Sub](./02-building-blocks/10-message-queues.md)
- [Apache Kafka Deep Dive](./02-building-blocks/11-kafka.md)
- [Search Systems & the Inverted Index](./02-building-blocks/12-search-systems.md)
- [Blob / Object Storage](./02-building-blocks/13-object-storage.md)
- [Consistent Hashing](./02-building-blocks/14-consistent-hashing.md) ⭐
- [Rate Limiting](./02-building-blocks/15-rate-limiting.md)
- [Unique ID Generation at Scale](./02-building-blocks/16-unique-id-generation.md)
- [Bloom Filters & Probabilistic Data Structures](./02-building-blocks/17-probabilistic-data-structures.md)
- [Coordination Services: ZooKeeper, etcd, Consul](./02-building-blocks/18-coordination-services.md)
- [Schedulers, Cron, and Background Jobs](./02-building-blocks/19-background-jobs.md)
- [WebSockets, SSE, and Long Polling](./02-building-blocks/20-realtime-communication.md)
- [Geospatial Indexing: Geohash, Quadtrees, S2](./02-building-blocks/21-geospatial-indexing.md)

### Part 3 — Data & Storage Deep Dive
- [Storage Engines: B-Trees vs LSM-Trees](./03-data-and-storage/01-storage-engines.md)
- [Transactions and ACID](./03-data-and-storage/02-transactions.md)
- [Isolation Levels & Anomalies](./03-data-and-storage/03-isolation-levels.md)
- [Data Modeling: Relational](./03-data-and-storage/04-relational-modeling.md)
- [Data Modeling: NoSQL Access-Pattern-First](./03-data-and-storage/05-nosql-modeling.md)
- [Choosing a Database: A Decision Guide](./03-data-and-storage/06-choosing-a-database.md)
- [Time-Series Databases](./03-data-and-storage/07-time-series-databases.md)
- [Graph Databases](./03-data-and-storage/08-graph-databases.md)
- [Data Warehouses, Lakes, and Lakehouses](./03-data-and-storage/09-analytics-storage.md)
- [Batch vs Stream Processing](./03-data-and-storage/10-batch-vs-stream.md)
- [Change Data Capture](./03-data-and-storage/11-change-data-capture.md)
- [Database Migrations Without Downtime](./03-data-and-storage/12-zero-downtime-migrations.md)

### Part 4 — Distributed Systems
- [Why Distributed Systems Are Hard: The 8 Fallacies](./04-distributed-systems/01-fallacies.md)
- [Failure Modes and Fault Tolerance](./04-distributed-systems/02-failure-modes.md)
- [Time, Clocks, and Ordering](./04-distributed-systems/03-time-and-clocks.md)
- [Leader Election](./04-distributed-systems/04-leader-election.md)
- [Consensus: Paxos, Raft, ZAB](./04-distributed-systems/05-consensus.md)
- [Quorums and Read/Write Tradeoffs](./04-distributed-systems/06-quorums.md)
- [Gossip Protocols & Anti-Entropy](./04-distributed-systems/07-gossip-protocols.md)
- [Conflict Resolution: Vector Clocks, LWW, CRDTs](./04-distributed-systems/08-conflict-resolution.md)
- [Distributed Transactions: 2PC, 3PC](./04-distributed-systems/09-distributed-transactions.md)
- [The Saga Pattern](./04-distributed-systems/10-saga-pattern.md)
- [Idempotency and Exactly-Once Delivery](./04-distributed-systems/11-idempotency.md) ⭐
- [Distributed Locking](./04-distributed-systems/12-distributed-locking.md)
- [Backpressure, Circuit Breakers, and Bulkheads](./04-distributed-systems/13-resilience-patterns.md)
- [Retries, Timeouts, and Jitter](./04-distributed-systems/14-retries-and-timeouts.md)

### Part 5 — Architecture Patterns
- [Monolith vs Microservices](./05-architecture-patterns/01-monolith-vs-microservices.md)
- [Service Decomposition: Where to Draw the Lines](./05-architecture-patterns/02-service-decomposition.md)
- [Event-Driven Architecture](./05-architecture-patterns/03-event-driven-architecture.md)
- [CQRS](./05-architecture-patterns/04-cqrs.md)
- [Event Sourcing](./05-architecture-patterns/05-event-sourcing.md)
- [Layered, Hexagonal, and Clean Architecture](./05-architecture-patterns/06-layered-and-hexagonal.md)
- [Serverless](./05-architecture-patterns/07-serverless.md)
- [Service Mesh & Sidecars](./05-architecture-patterns/08-service-mesh.md)
- [Backend for Frontend (BFF)](./05-architecture-patterns/09-bff.md)
- [The Strangler Fig: Migrating Legacy Systems](./05-architecture-patterns/10-strangler-fig.md)
- [Multi-Tenancy](./05-architecture-patterns/11-multi-tenancy.md)
- [Anti-Patterns: The Hall of Shame](./05-architecture-patterns/12-anti-patterns.md)

### Part 6 — API Design
- [API Design Principles](./06-api-design/01-principles.md)
- [REST Done Properly](./06-api-design/02-rest.md)
- [GraphQL](./06-api-design/03-graphql.md)
- [gRPC and RPC](./06-api-design/04-grpc.md)
- [Pagination, Filtering, and Sorting](./06-api-design/05-pagination.md)
- [Versioning and Backward Compatibility](./06-api-design/06-versioning.md)
- [Webhooks and Callbacks](./06-api-design/07-webhooks.md)
- [Error Handling Contracts](./06-api-design/08-error-handling.md)

### Part 7 — Security
- [Authentication vs Authorization](./07-security/01-authn-vs-authz.md)
- [Sessions, JWTs, and OAuth 2.0 / OIDC](./07-security/02-sessions-jwt-oauth.md)
- [Encryption in Transit and at Rest](./07-security/03-encryption.md)
- [Secrets Management](./07-security/04-secrets-management.md)
- [The OWASP Top 10 for System Designers](./07-security/05-owasp-top-10.md)
- [DDoS Protection and Abuse Prevention](./07-security/06-ddos-protection.md)
- [Privacy, PII, and Compliance (GDPR)](./07-security/07-privacy-and-compliance.md)

### Part 8 — Observability & Operations
- [The Three Pillars: Logs, Metrics, Traces](./08-observability/01-three-pillars.md)
- [Monitoring and Alerting That Doesn't Suck](./08-observability/02-monitoring-and-alerting.md)
- [SLIs, SLOs, SLAs, and Error Budgets](./08-observability/03-slo-sla-sli.md)
- [Distributed Tracing](./08-observability/04-distributed-tracing.md)
- [Incident Response and Blameless Postmortems](./08-observability/05-incident-response.md)
- [Chaos Engineering](./08-observability/06-chaos-engineering.md)

### Part 9 — Deployment & Infrastructure
- [Virtual Machines, Containers, and Docker](./09-deployment-and-infra/01-containers.md)
- [Kubernetes for System Designers](./09-deployment-and-infra/02-kubernetes.md)
- [CI/CD Pipelines](./09-deployment-and-infra/03-ci-cd.md)
- [Deployment Strategies: Blue-Green, Canary, Rolling](./09-deployment-and-infra/04-deployment-strategies.md)
- [Feature Flags and Progressive Delivery](./09-deployment-and-infra/05-feature-flags.md)
- [Infrastructure as Code](./09-deployment-and-infra/06-infrastructure-as-code.md)
- [Cloud Provider Primitives (AWS / GCP / Azure Rosetta Stone)](./09-deployment-and-infra/07-cloud-primitives.md)
- [Multi-Region and Disaster Recovery](./09-deployment-and-infra/08-multi-region-and-dr.md)
- [Capacity Planning and Autoscaling](./09-deployment-and-infra/09-capacity-and-autoscaling.md)
- [Cost Optimization](./09-deployment-and-infra/10-cost-optimization.md)

### Part 10 — Performance & Scaling Playbooks
- [How to Find a Bottleneck](./10-performance/01-finding-bottlenecks.md)
- [Scaling Reads](./10-performance/02-scaling-reads.md)
- [Scaling Writes](./10-performance/03-scaling-writes.md)
- [Hot Keys and Celebrity Problems](./10-performance/04-hot-keys.md)
- [The Thundering Herd and Cache Stampedes](./10-performance/05-thundering-herd.md)
- [Connection Pooling and Resource Limits](./10-performance/06-connection-pooling.md)
- [Scaling Story: 1 user → 1 billion users](./10-performance/07-one-to-a-billion.md) ⭐

### Part 11 — The Interview
- [The Framework: How to Drive a 45-Minute Design Round](./11-interview-framework/01-the-framework.md) ⭐
- [Requirements Gathering: The Questions to Always Ask](./11-interview-framework/02-requirements-gathering.md)
- [Estimation in the Interview](./11-interview-framework/03-estimation-in-interviews.md)
- [Drawing Diagrams That Communicate](./11-interview-framework/04-drawing-diagrams.md)
- [Deep Dives: How to Go Three Levels Down](./11-interview-framework/05-deep-dives.md)
- [Trade-off Vocabulary: Sounding Senior](./11-interview-framework/06-tradeoff-vocabulary.md)
- [What Interviewers Actually Score You On (Rubrics by Level)](./11-interview-framework/07-rubrics.md)
- [The 25 Most Common Mistakes](./11-interview-framework/08-common-mistakes.md)
- [Handling "I Don't Know"](./11-interview-framework/09-handling-uncertainty.md)
- [The Object-Oriented / Low-Level Design Round](./11-interview-framework/10-low-level-design.md)
- [Mock Interview Scripts (with interviewer notes)](./11-interview-framework/11-mock-interviews.md)

### Part 12 — Case Studies
> Full, interview-length designs. Each one: requirements → estimation → API → data model →
> high-level design → deep dives → bottlenecks → follow-up questions.

**Tier 1 — Start here (junior/mid)**
- [Design a URL Shortener (TinyURL)](./12-case-studies/01-url-shortener.md)
- [Design a Pastebin](./12-case-studies/02-pastebin.md)
- [Design a Rate Limiter](./12-case-studies/03-rate-limiter.md)
- [Design a Key-Value Store](./12-case-studies/04-key-value-store.md)
- [Design a Web Crawler](./12-case-studies/05-web-crawler.md)
- [Design a Notification System](./12-case-studies/06-notification-system.md)
- [Design an Online Parking Lot / Ticketing System](./12-case-studies/07-parking-lot.md)

**Tier 2 — Core interview canon (mid/senior)**
- [Design Twitter / X](./12-case-studies/08-twitter.md)
- [Design Instagram](./12-case-studies/09-instagram.md)
- [Design a News Feed](./12-case-studies/10-news-feed.md)
- [Design WhatsApp / Messenger](./12-case-studies/11-chat-system.md)
- [Design YouTube / Netflix](./12-case-studies/12-video-streaming.md)
- [Design Google Drive / Dropbox](./12-case-studies/13-file-storage.md)
- [Design Uber / Careem](./12-case-studies/14-ride-hailing.md)
- [Design a Food Delivery System (Talabat / DoorDash)](./12-case-studies/15-food-delivery.md)
- [Design Search Autocomplete](./12-case-studies/16-typeahead.md)
- [Design a Distributed Cache](./12-case-studies/17-distributed-cache.md)
- [Design a Job Scheduler](./12-case-studies/18-job-scheduler.md)
- [Design an E-Commerce System (Noon / Amazon)](./12-case-studies/19-e-commerce.md)
- [Design a Payment System](./12-case-studies/20-payment-system.md)
- [Design a Ticketing System (Ticketmaster / BookMyShow)](./12-case-studies/21-ticketing-system.md)
- [Design a Hotel Booking System](./12-case-studies/22-hotel-booking.md)

**Tier 3 — Senior and above**
- [Design Google Search](./12-case-studies/23-google-search.md)
- [Design Google Maps](./12-case-studies/24-google-maps.md)
- [Design a Metrics & Monitoring System](./12-case-studies/25-metrics-system.md)
- [Design a Distributed Message Queue](./12-case-studies/26-message-queue-design.md)
- [Design a Log Aggregation System](./12-case-studies/27-log-aggregation.md)
- [Design an Ad Click Aggregator](./12-case-studies/28-ad-click-aggregator.md)
- [Design a Real-Time Leaderboard](./12-case-studies/29-leaderboard.md)
- [Design Collaborative Editing (Google Docs)](./12-case-studies/30-collaborative-editing.md)
- [Design a Stock Exchange / Trading System](./12-case-studies/31-stock-exchange.md)
- [Design a Fraud Detection System](./12-case-studies/32-fraud-detection.md)
- [Design a Recommendation System](./12-case-studies/33-recommendation-system.md)
- [Design a Feature Flag Service](./12-case-studies/34-feature-flag-service.md)
- [Design a CI/CD Platform](./12-case-studies/35-ci-cd-platform.md)
- [Design a Multiplayer Game Backend](./12-case-studies/36-multiplayer-game.md)

### Part 13 — Practice
- [How to Practice (the deliberate-practice loop)](./13-practice/01-how-to-practice.md)
- [Warm-Up Drills: 50 Estimation Questions](./13-practice/02-estimation-drills.md)
- [Component Drills: 40 "What Would You Use?" Questions](./13-practice/03-component-drills.md)
- [Trade-off Drills](./13-practice/04-tradeoff-drills.md)
- [Practice Problems with Full Solutions](./13-practice/problems/)
- [Self-Grading Checklist](./13-practice/05-self-grading-checklist.md)
- [Build-It-Yourself Projects](./13-practice/06-build-it-projects.md)

### Part 14 — Company Guides
- [Interview Bar by Company Tier](./14-company-guides/01-company-tiers.md)
- [Pakistan & South Asia (Tkxel, Motive, Educative, Arbisoft, …)](./14-company-guides/02-pakistan-and-south-asia.md)
- [MENA & SEA (Noon, Talabat, Careem, Tabby, Grab, …)](./14-company-guides/03-mena-and-sea.md)
- [Big Tech (Google, Meta, Amazon, Microsoft, …)](./14-company-guides/04-big-tech.md)
- [Startups vs Enterprises: What They Really Test](./14-company-guides/05-startups-vs-enterprises.md)
- [Behavioral Round: The Other Half of the Loop](./14-company-guides/06-behavioral-round.md)
- [Resume, Portfolio, and Getting the Interview](./14-company-guides/07-getting-the-interview.md)

### Part 15 — Resources
- [Curated Books, Papers, Blogs, and Videos](./15-resources/01-reading-list.md)
- [Engineering Blogs Worth Following](./15-resources/02-engineering-blogs.md)
- [The Papers That Built the Modern Internet](./15-resources/03-foundational-papers.md)
- [Tools & Playgrounds](./15-resources/04-tools.md)
- [Cheat Sheets](./15-resources/05-cheat-sheets.md)

---

## Study tracks

| Track | Time | For |
| --- | --- | --- |
| 🔥 **Sprint** | 4 weeks | Interview soon; you already have 2+ years experience |
| 🎯 **Standard** | 12 weeks | The default. Fresh grad → interview-ready |
| 🧱 **Deep** | 24 weeks | Zero background, or you want genuine mastery, not just interview passing |

Full week-by-week breakdowns: **[ROADMAP.md](./ROADMAP.md)**

---

## Conventions used in this repo

- ⭐ marks a chapter that is disproportionately important. Do not skip these.
- 🧠 **Mental model** — an analogy to lock the idea in.
- 📐 **Numbers** — the arithmetic, done explicitly.
- ⚖️ **Trade-off** — what you give up.
- 🚨 **Interview trap** — a place candidates commonly lose points.
- 🎙️ **Soundbite** — a sentence you can say in an interview, verbatim.
- 🛠️ **Try it** — hands-on exercise.

---

## Contributing

Corrections, additions, and new case studies are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[CC BY 4.0](./LICENSE) for prose, MIT for code samples.
