# Glossary

> Every term used in this repo, defined in one or two sentences, in plain English.
> Bookmark this page. You will come back to it constantly.

Terms are alphabetical. Each links to the chapter where it's explained properly.

**Jump to:** [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) ·
[I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) ·
[R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Z](#z)

---

## A

**ACID** — The four guarantees a traditional database transaction gives you: Atomicity (all or
nothing), Consistency (constraints hold), Isolation (concurrent transactions don't corrupt each
other), Durability (committed data survives a crash).
→ [Transactions](../03-data-and-storage/02-transactions.md)

**Anti-entropy** — Background process where replicas compare data and repair differences, so
divergence doesn't accumulate forever. Merkle trees make the comparison cheap.
→ [Gossip Protocols](../04-distributed-systems/07-gossip-protocols.md)

**API Gateway** — A single entry point in front of many backend services that handles auth, rate
limiting, routing, and request aggregation, so each service doesn't have to.
→ [API Gateway](../02-building-blocks/03-api-gateway.md)

**Availability** — The fraction of time a system is able to serve requests. "Four nines" = 99.99% =
about 52 minutes of downtime per year.
→ [Availability & Reliability](../01-foundations/12-availability-reliability.md)

**Availability Zone (AZ)** — An isolated datacenter within a cloud region, with independent power
and networking. Deploying across AZs protects you from one datacenter failing.
→ [Multi-Region & DR](../09-deployment-and-infra/08-multi-region-and-dr.md)

## B

**Back-of-the-envelope estimation** — Quick arithmetic to size a system: users → QPS → storage →
bandwidth → machines. The most useful single skill in a design interview.
→ [Back-of-the-Envelope](../01-foundations/09-back-of-envelope-estimation.md) ⭐

**Backpressure** — Signalling upstream to slow down when you can't keep up, instead of silently
queueing forever and collapsing. → [Resilience Patterns](../04-distributed-systems/13-resilience-patterns.md)

**Bloom filter** — A tiny probabilistic structure that answers "have I seen this?" with "definitely
no" or "probably yes." Uses a fraction of the memory of a real set, at the cost of false positives.
→ [Probabilistic Data Structures](../02-building-blocks/17-probabilistic-data-structures.md)

**Blue-green deployment** — Run two identical production environments; switch all traffic from the
old (blue) to the new (green) at once. Instant rollback, double the infrastructure cost.
→ [Deployment Strategies](../09-deployment-and-infra/04-deployment-strategies.md)

**Bulkhead** — Isolating resources (thread pools, connection pools) per dependency, so one slow
downstream service can't consume everything and take down unrelated endpoints. Named after ship
compartments. → [Resilience Patterns](../04-distributed-systems/13-resilience-patterns.md)

**B-Tree** — The balanced-tree structure most relational databases use for indexes and storage.
Optimized for reads and in-place updates. Contrast with LSM-tree.
→ [Storage Engines](../03-data-and-storage/01-storage-engines.md)

## C

**Cache** — A fast, small store of data you'd otherwise have to recompute or refetch. Trades
freshness for speed. → [Caching](../02-building-blocks/05-caching.md) ⭐

**Cache-aside (lazy loading)** — The app checks the cache; on a miss it reads the database and
populates the cache. The most common caching pattern.
→ [Caching](../02-building-blocks/05-caching.md)

**Cache stampede / thundering herd** — A popular cache key expires, and thousands of simultaneous
requests all miss and hit the database at once, taking it down.
→ [Thundering Herd](../10-performance/05-thundering-herd.md)

**CAP theorem** — During a network **P**artition you must choose between **C**onsistency and
**A**vailability. Frequently misquoted as "pick 2 of 3."
→ [CAP & PACELC](../01-foundations/14-cap-and-pacelc.md)

**CDN (Content Delivery Network)** — A global network of edge servers that cache your static content
physically near users, cutting latency and origin load. → [CDN](../02-building-blocks/04-cdn.md)

**CDC (Change Data Capture)** — Streaming a database's row-level changes (usually by reading its
replication log) so other systems can react.
→ [Change Data Capture](../03-data-and-storage/11-change-data-capture.md)

**Circuit breaker** — After N consecutive failures calling a dependency, stop calling it for a while
and fail fast. Prevents cascading failure and gives the dependency room to recover.
→ [Resilience Patterns](../04-distributed-systems/13-resilience-patterns.md)

**Consensus** — Getting a group of machines to agree on a single value despite failures. Raft and
Paxos are the algorithms. → [Consensus](../04-distributed-systems/05-consensus.md)

**Consistent hashing** — A hashing scheme where adding or removing a node only remaps ~K/N keys
instead of nearly all of them. The basis of distributed caches and many NoSQL stores.
→ [Consistent Hashing](../02-building-blocks/14-consistent-hashing.md) ⭐

**CQRS (Command Query Responsibility Segregation)** — Separate the write model from the read model,
so each can be optimized and scaled independently. → [CQRS](../05-architecture-patterns/04-cqrs.md)

**CRDT (Conflict-free Replicated Data Type)** — A data structure designed so concurrent updates from
different replicas always merge to the same result, with no coordination.
→ [Conflict Resolution](../04-distributed-systems/08-conflict-resolution.md)

## D

**Denormalization** — Deliberately duplicating data across tables/documents to avoid joins at read
time. Faster reads, harder writes, risk of inconsistency.
→ [NoSQL Modeling](../03-data-and-storage/05-nosql-modeling.md)

**DNS (Domain Name System)** — The distributed directory that turns `example.com` into an IP address.
→ [DNS](../01-foundations/04-dns.md)

**Durability** — Once the system says "saved," the data survives crashes, power loss, and disk
failure. Usually achieved by writing to a log on multiple machines before acknowledging.
→ [Transactions](../03-data-and-storage/02-transactions.md)

## E

**Edge** — Infrastructure physically close to users (CDN PoPs, edge functions), as opposed to the
"origin" datacenter. → [CDN](../02-building-blocks/04-cdn.md)

**Eventual consistency** — If writes stop, all replicas eventually converge. Until then, different
readers can see different values. → [Consistency Models](../01-foundations/13-consistency-models.md)

**Event sourcing** — Store the immutable sequence of events that happened, and derive current state
by replaying them, instead of storing only current state.
→ [Event Sourcing](../05-architecture-patterns/05-event-sourcing.md)

**Exactly-once delivery** — A guarantee that a message is processed precisely once. Strictly
impossible in a distributed system with failures; what you actually build is at-least-once delivery
plus idempotent processing. → [Idempotency](../04-distributed-systems/11-idempotency.md) ⭐

## F

**Fan-out** — Delivering one write to many places. *Fan-out on write* pushes a new tweet into every
follower's precomputed feed. *Fan-out on read* assembles the feed when the user opens the app.
→ [News Feed](../12-case-studies/10-news-feed.md)

**Fallacies of distributed computing** — Eight false assumptions (network is reliable, latency is
zero, bandwidth is infinite, …) that cause most distributed-systems bugs.
→ [Fallacies](../04-distributed-systems/01-fallacies.md)

## G

**Geohash** — Encoding a latitude/longitude pair into a short string where shared prefixes mean
physical proximity, letting you do proximity search with ordinary string prefix queries.
→ [Geospatial Indexing](../02-building-blocks/21-geospatial-indexing.md)

**Gossip protocol** — Nodes randomly exchange state with a few peers; information spreads
epidemically across the cluster without a central coordinator.
→ [Gossip Protocols](../04-distributed-systems/07-gossip-protocols.md)

**gRPC** — A high-performance RPC framework using HTTP/2 and Protocol Buffers. Common for
service-to-service calls inside a datacenter. → [gRPC](../06-api-design/04-grpc.md)

## H

**Head-of-line blocking** — One slow item at the front of a queue delays everything behind it, even
though those items could have been processed.
→ [HTTP Versions](../01-foundations/06-http-versions.md)

**Heartbeat** — A periodic "I'm alive" message. Missing heartbeats is how failure detectors decide a
node is dead (sometimes wrongly). → [Failure Modes](../04-distributed-systems/02-failure-modes.md)

**Hot key / hot partition** — One key or shard receiving disproportionate traffic, saturating a
single node while the rest of the cluster idles. → [Hot Keys](../10-performance/04-hot-keys.md)

**Horizontal scaling (scaling out)** — Adding more machines.
→ [Scalability](../01-foundations/11-scalability.md)

## I

**Idempotency** — An operation you can safely repeat with the same result. Essential because
networks force retries. → [Idempotency](../04-distributed-systems/11-idempotency.md) ⭐

**Index** — An auxiliary data structure that makes lookups fast at the cost of extra storage and
slower writes. → [Indexing](../02-building-blocks/07-indexing.md)

**Inverted index** — A map from each term to the list of documents containing it. The core of every
search engine. → [Search Systems](../02-building-blocks/12-search-systems.md)

**Isolation level** — How much concurrent transactions can interfere: read uncommitted, read
committed, repeatable read, serializable.
→ [Isolation Levels](../03-data-and-storage/03-isolation-levels.md)

## J

**Jitter** — Deliberate randomness added to retry delays so that retrying clients don't all
synchronize and hammer the server at the same instant.
→ [Retries & Timeouts](../04-distributed-systems/14-retries-and-timeouts.md)

**JWT (JSON Web Token)** — A signed, self-contained token carrying claims (user id, expiry, roles).
Verifiable without a database lookup — which is also why revoking one is hard.
→ [Sessions, JWT, OAuth](../07-security/02-sessions-jwt-oauth.md)

## K

**Kafka** — A distributed, durable, partitioned log. Used for event streaming, decoupling services,
and replayable pipelines. → [Kafka](../02-building-blocks/11-kafka.md)

## L

**Latency** — How long one operation takes. Usually reported as percentiles (p50, p95, p99), never
as an average. → [Performance Metrics](../01-foundations/10-performance-metrics.md)

**Leader election** — Choosing one node to coordinate, and reliably choosing a new one when it dies.
→ [Leader Election](../04-distributed-systems/04-leader-election.md)

**Load balancer** — Distributes incoming requests across many servers, checks their health, and
removes dead ones. → [Load Balancers](../02-building-blocks/01-load-balancers.md)

**LSM-tree (Log-Structured Merge tree)** — A storage engine that buffers writes in memory and flushes
sorted files to disk, merging them in the background. Excellent write throughput; used by Cassandra,
RocksDB, LevelDB. → [Storage Engines](../03-data-and-storage/01-storage-engines.md)

## M

**Message queue** — A buffer between producer and consumer that decouples them in time, absorbs
spikes, and enables retries. → [Message Queues](../02-building-blocks/10-message-queues.md)

**Microservices** — Splitting an application into independently deployable services. Solves
*organizational* scaling; costs you network failures, distributed transactions, and operational
overhead. → [Monolith vs Microservices](../05-architecture-patterns/01-monolith-vs-microservices.md)

**MTTR / MTBF** — Mean Time To Recovery / Mean Time Between Failures. Availability improves faster
by reducing MTTR than by chasing MTBF.
→ [Availability & Reliability](../01-foundations/12-availability-reliability.md)

## N

**Non-functional requirement** — *How well* the system must work: scale, latency, availability,
consistency, durability, cost. These drive architecture more than features do.
→ [Requirements Gathering](../11-interview-framework/02-requirements-gathering.md)

**Normalization** — Structuring relational data so each fact is stored exactly once. Clean writes,
more joins on read. → [Relational Modeling](../03-data-and-storage/04-relational-modeling.md)

## O

**Object storage** — Store for large immutable blobs (images, video, backups), addressed by key,
effectively unlimited and cheap. S3, GCS, Azure Blob.
→ [Object Storage](../02-building-blocks/13-object-storage.md)

**Optimistic concurrency control** — Don't lock; instead check at commit time whether anyone else
changed the row (via a version number), and retry if so.
→ [Transactions](../03-data-and-storage/02-transactions.md)

**Origin** — Your actual servers, behind the CDN. → [CDN](../02-building-blocks/04-cdn.md)

## P

**PACELC** — Extension of CAP: if **P**artitioned, choose **A**vailability or **C**onsistency;
**E**lse (normal operation), choose **L**atency or **C**onsistency. More useful than CAP because
systems are usually *not* partitioned. → [CAP & PACELC](../01-foundations/14-cap-and-pacelc.md)

**Partition (data)** — A subset of your data living on one node. See sharding.
→ [Sharding](../02-building-blocks/09-sharding.md)

**Partition (network)** — A network failure splitting the cluster into groups that can't talk to
each other. → [Failure Modes](../04-distributed-systems/02-failure-modes.md)

**Percentile (p50/p95/p99)** — p99 = 100 ms means 99% of requests finished in under 100 ms. The tail
is what users actually complain about.
→ [Performance Metrics](../01-foundations/10-performance-metrics.md)

**Protocol Buffers (protobuf)** — Compact binary serialization with a schema. Smaller and faster
than JSON, but not human-readable. → [Serialization](../01-foundations/16-serialization.md)

**Pub/Sub** — Publishers emit messages to a topic; any number of independent subscribers receive
them. → [Message Queues](../02-building-blocks/10-message-queues.md)

## Q

**QPS / RPS** — Queries (or Requests) Per Second. The unit of scale in every estimation.
→ [Back-of-the-Envelope](../01-foundations/09-back-of-envelope-estimation.md)

**Quorum** — A minimum number of nodes that must respond for an operation to count. With W + R > N
you guarantee a read sees the latest write. → [Quorums](../04-distributed-systems/06-quorums.md)

## R

**Raft** — A consensus algorithm designed to be understandable, used by etcd, Consul, CockroachDB,
and TiKV. → [Consensus](../04-distributed-systems/05-consensus.md)

**Rate limiting** — Capping how many requests a client may make in a window, to protect the system
and ensure fairness. → [Rate Limiting](../02-building-blocks/15-rate-limiting.md)

**Read replica** — A copy of the database that serves reads only, taking load off the primary. Data
on it is slightly stale (replication lag). → [Replication](../02-building-blocks/08-replication.md)

**Replication lag** — The delay between a write on the primary and its appearance on a replica.
Cause of "I posted a comment and it disappeared" bugs.
→ [Replication](../02-building-blocks/08-replication.md)

**REST** — An architectural style for HTTP APIs: resources as nouns, HTTP verbs for actions,
stateless requests. → [REST](../06-api-design/02-rest.md)

## S

**Saga** — A long-running business transaction split into local transactions, each with a
compensating action to undo it if a later step fails. How you get "transactions" across
microservices. → [Saga Pattern](../04-distributed-systems/10-saga-pattern.md)

**Serializability** — The strongest isolation level: the result is as if transactions ran one at a
time, in some order. → [Isolation Levels](../03-data-and-storage/03-isolation-levels.md)

**Sharding** — Splitting data across multiple databases so no single machine holds it all. Buys you
unlimited data scale; costs you cross-shard joins, transactions, and rebalancing pain.
→ [Sharding](../02-building-blocks/09-sharding.md)

**Sidecar** — A helper container deployed alongside every service instance, handling cross-cutting
concerns like mTLS, retries, and telemetry.
→ [Service Mesh](../05-architecture-patterns/08-service-mesh.md)

**SLI / SLO / SLA** — Indicator (the metric you measure), Objective (your internal target),
Agreement (the contractual promise with penalties). → [SLO/SLA/SLI](../08-observability/03-slo-sla-sli.md)

**Split-brain** — Two nodes both believe they're the leader after a partition, and both accept
writes. Corruption follows. → [Leader Election](../04-distributed-systems/04-leader-election.md)

**Stateless service** — A server that keeps no client-specific data between requests, so any
instance can serve any request. Prerequisite for horizontal scaling.
→ [Scalability](../01-foundations/11-scalability.md)

**Sticky session (session affinity)** — Routing a given user always to the same server. Simple, but
it defeats even load distribution and breaks when that server dies.
→ [Load Balancers](../02-building-blocks/01-load-balancers.md)

**Strong consistency** — Every read sees the most recent write. Requires coordination, which costs
latency and availability. → [Consistency Models](../01-foundations/13-consistency-models.md)

## T

**Tail latency** — The slow end of the distribution (p99, p99.9). At scale, one user request may
touch 100 services, so the p99 of each becomes the *typical* experience of a page.
→ [Performance Metrics](../01-foundations/10-performance-metrics.md)

**Throughput** — Operations completed per unit time. Distinct from latency: a system can have high
throughput and terrible latency. → [Performance Metrics](../01-foundations/10-performance-metrics.md)

**Timeout** — The maximum time you'll wait for a response. Every network call must have one. A
missing timeout is the most common cause of cascading outages.
→ [Retries & Timeouts](../04-distributed-systems/14-retries-and-timeouts.md)

**Two-phase commit (2PC)** — A protocol for atomic commit across multiple databases: prepare, then
commit. Blocks if the coordinator dies.
→ [Distributed Transactions](../04-distributed-systems/09-distributed-transactions.md)

## U

**Upsert** — Insert if absent, update if present. A single atomic operation, and a common building
block for idempotent writes. → [Idempotency](../04-distributed-systems/11-idempotency.md)

## V

**Vector clock** — A per-node counter set that lets you tell whether two versions of data are
causally ordered or genuinely concurrent (a real conflict).
→ [Conflict Resolution](../04-distributed-systems/08-conflict-resolution.md)

**Vertical scaling (scaling up)** — Making one machine bigger. Simplest option, and correct far more
often than beginners assume. → [Scalability](../01-foundations/11-scalability.md)

**Virtual node (vnode)** — Placing each physical node at many points on the consistent-hashing ring,
so load spreads evenly. → [Consistent Hashing](../02-building-blocks/14-consistent-hashing.md)

## W

**WAL (Write-Ahead Log)** — Append changes to a durable log *before* applying them. The mechanism
behind crash recovery, replication, and CDC.
→ [Storage Engines](../03-data-and-storage/01-storage-engines.md)

**Warm-up / cache warming** — Pre-populating a cache before traffic arrives, so the first users
don't all pay for cache misses. → [Caching](../02-building-blocks/05-caching.md)

**WebSocket** — A persistent, bidirectional connection over a single TCP connection. Used for chat,
live updates, and multiplayer. → [Realtime Communication](../02-building-blocks/20-realtime-communication.md)

**Write amplification** — One logical write causing several physical writes (index updates, LSM
compaction, replication). → [Storage Engines](../03-data-and-storage/01-storage-engines.md)

## Z

**ZooKeeper** — A coordination service providing distributed locks, leader election, configuration,
and service discovery, built on a consensus protocol (ZAB).
→ [Coordination Services](../02-building-blocks/18-coordination-services.md)

---

## Units and numbers you should recognize instantly

| Symbol | Means | Scale example |
| --- | --- | --- |
| ms | millisecond, 10⁻³ s | A datacenter round trip is ~0.5 ms; a cross-continent one is ~150 ms |
| µs | microsecond, 10⁻⁶ s | An SSD read is ~100 µs |
| ns | nanosecond, 10⁻⁹ s | An L1 cache reference is ~1 ns |
| KB / MB / GB / TB / PB | 10³ / 10⁶ / 10⁹ / 10¹² / 10¹⁵ bytes | A tweet ~300 B; a photo ~2 MB; a 1080p movie ~4 GB |
| K / M / B | thousand / million / billion | 1 M requests/day ≈ 12 QPS average |

Memorize the latency table in [Latency Numbers](../01-foundations/08-latency-numbers.md). It comes up
constantly.
