# Part 2 — Building Blocks

> The Lego bricks. Every system you will ever design is these twenty-one components, arranged
> differently.

**Time for this part:** Weeks 4–7 on the Standard track. It's the largest part of the guide, and the
one you'll return to most.

Part 1 established the constraints. This part is the catalogue of techniques for living within them.
By the end you should be able to look at any architecture diagram and know what every box does, what
it costs, and how it fails.

---

## Chapters

### Traffic and the edge

| # | Chapter | Time | The problem it solves |
| --- | --- | --- | --- |
| 1 | [Load Balancers](./01-load-balancers.md) | 22 min | One server isn't enough; and how do requests avoid dead ones? |
| 2 | [Proxies: Forward and Reverse](./02-proxies.md) | 12 min | Putting something useful in the middle |
| 3 | [API Gateway](./03-api-gateway.md) | 14 min | Eight services each reimplementing auth and rate limiting |
| 4 | [CDN](./04-cdn.md) | 18 min | You cannot beat the speed of light, so move the data closer |

### Making things fast

| # | Chapter | Time | The problem it solves |
| --- | --- | --- | --- |
| 5 | [Caching — The Complete Guide](./05-caching.md) ⭐ | 35 min | Recomputing the same answer 50,000 times a second |
| 14 | [Consistent Hashing](./14-consistent-hashing.md) ⭐ | 20 min | Losing one cache node shouldn't invalidate 75% of your keys |
| 17 | [Probabilistic Data Structures](./17-probabilistic-data-structures.md) | 20 min | "Roughly right in 12 KB" beats "exact in 800 GB" |

### Storing data

| # | Chapter | Time | The problem it solves |
| --- | --- | --- | --- |
| 6 | [Databases: SQL vs NoSQL](./06-databases-overview.md) | 25 min | The most consequential choice in any design |
| 7 | [Database Indexing](./07-indexing.md) | 24 min | The cheapest 1000× speedup in computing |
| 8 | [Replication](./08-replication.md) | 25 min | Read scaling, availability, and disaster recovery |
| 9 | [Sharding & Partitioning](./09-sharding.md) | 28 min | Scaling writes past one machine — and what it costs |
| 13 | [Object Storage](./13-object-storage.md) | 18 min | Where the images actually go |
| 12 | [Search Systems](./12-search-systems.md) | 24 min | Why `LIKE '%shoes%'` is a design error |
| 21 | [Geospatial Indexing](./21-geospatial-indexing.md) | 20 min | "Find drivers near me" is a 2D query on a 1D index |

### Asynchrony and coordination

| # | Chapter | Time | The problem it solves |
| --- | --- | --- | --- |
| 10 | [Message Queues & Pub/Sub](./10-message-queues.md) | 26 min | Making the user wait 1.4 s for work they don't care about |
| 11 | [Apache Kafka Deep Dive](./11-kafka.md) | 28 min | N×M pipelines, and the need to replay history |
| 18 | [Coordination Services](./18-coordination-services.md) | 20 min | Who's the leader? Who's alive? Who holds the lock? |
| 19 | [Background Jobs & Schedulers](./19-background-jobs.md) | 20 min | "Run nightly" on 20 servers means 20 runs |
| 20 | [WebSockets, SSE, Long Polling](./20-realtime-communication.md) | 22 min | The server can't call the client |

### Protection and identity

| # | Chapter | Time | The problem it solves |
| --- | --- | --- | --- |
| 15 | [Rate Limiting](./15-rate-limiting.md) | 24 min | One client shouldn't determine everyone's experience |
| 16 | [Unique ID Generation](./16-unique-id-generation.md) | 18 min | `AUTO_INCREMENT` breaks the moment you shard |

---

## The five ideas that recur everywhere

Notice these turning up in chapter after chapter — they're the actual content of this part:

1. **Move work off the critical path.** Queues, background jobs, precomputation, CDNs. If the user
   isn't waiting for it, don't make them wait for it.
2. **Keep hot data close to compute.** Caching, CDNs, page cache, in-process caches. Every one is the
   same response to RAM being 1,000× faster than disk.
3. **Trade exactness for scale.** Bloom filters, HyperLogLog, eventual consistency, approximate
   counters. At scale, bounded error is usually cheaper than perfection.
4. **Partition to scale, replicate to survive.** Sharding splits for write capacity; replication
   copies for reads and availability. They solve different problems and are almost always used
   together.
5. **Idempotency makes distributed systems tractable.** Queues duplicate, retries repeat, locks
   expire, jobs re-run. Design operations that are safe to repeat and most of this becomes
   manageable.

---

## Before moving on

You should be able to answer these without notes:

- [ ] Explain L4 vs L7 load balancing, and when each is right.
- [ ] Describe cache-aside, and say why you delete rather than update on write.
- [ ] Explain a cache stampede and three ways to prevent it.
- [ ] State the leftmost-prefix rule for composite indexes.
- [ ] Explain why replication scales reads and sharding scales writes.
- [ ] Choose a shard key for a given access pattern, and say what you gave up.
- [ ] Explain why `hash(key) % N` breaks, and what virtual nodes fix.
- [ ] Explain why exactly-once delivery is impossible, and what you build instead.
- [ ] Describe the dual-write problem and the transactional outbox.
- [ ] Size a WebSocket fleet for a million concurrent users, and explain the routing problem.

If several of those are shaky, revisit those chapters before starting Part 3 — the case studies in
Part 12 assume all of it.

---

**Next:** [Part 3 — Data & Storage Deep Dive](../03-data-and-storage/) — how databases actually work
underneath, and how to model data for them.
