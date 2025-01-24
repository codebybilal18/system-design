# Databases: SQL vs NoSQL

> The most consequential choice in any design, and the one most often made by reflex. "NoSQL scales
> better" is not a reason.

**Prerequisites:** [Consistency Models](../01-foundations/13-consistency-models.md), [CAP & PACELC](../01-foundations/14-cap-and-pacelc.md)
**Time to read:** ~25 minutes

---

## The problem

You need to store data. There are hundreds of databases. The internet says relational databases
don't scale and NoSQL does, which is roughly as accurate as saying cars are faster than boats.

The real question is never "SQL or NoSQL." It's: **what are my access patterns, what consistency do
I need, how much data will there be, and what am I willing to give up?**

Answer those and the database chooses itself.

---

## The relational model

Data in tables. Rows and typed columns. Relationships by foreign key. Queried with SQL.

```sql
CREATE TABLE users (
    id         BIGSERIAL PRIMARY KEY,
    email      TEXT UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE orders (
    id       BIGSERIAL PRIMARY KEY,
    user_id  BIGINT NOT NULL REFERENCES users(id),
    total    NUMERIC(10,2) NOT NULL CHECK (total >= 0),
    status   TEXT NOT NULL
);

SELECT u.email, SUM(o.total) AS lifetime_value
FROM users u JOIN orders o ON o.user_id = u.id
WHERE o.status = 'completed'
GROUP BY u.email
HAVING SUM(o.total) > 1000;
```

**What you're actually buying:**

| Property | What it means for you |
| --- | --- |
| **Schema enforcement** | The database rejects bad data. `total` cannot be `"banana"`. Bugs fail at write time, not at read time in production three months later. |
| **Normalization** | Each fact stored once. Change a user's email in one place and every query sees it. |
| **Joins** | Combine data at query time. You don't have to decide your access patterns in advance. |
| **ACID transactions** | Multi-row, multi-table atomicity. Move money between accounts and either both sides happen or neither does. |
| **Ad-hoc queries** | New question? Write a new query. No migration, no rebuild. |
| **Referential integrity** | You cannot have an order pointing at a deleted user. |
| **Maturity** | 40 years of query optimizers, tooling, expertise, and battle-tested behaviour. |

🚨 **The most underrated of these is ad-hoc queryability.** When the business asks "how many users in
Lahore ordered twice last month but not this month?", SQL answers it in ten minutes. In a NoSQL
store modelled around known access patterns, that question can require a new table, a backfill, and
a week.

**Where relational databases genuinely struggle:**

- **Writes past one machine.** Reads scale easily with replicas; writes go to one primary. Once you
  exceed one machine's write throughput you must shard, and sharding costs you joins and
  cross-shard transactions. → [Sharding](./09-sharding.md)
- **Rigid schema at scale.** `ALTER TABLE` on a billion rows needs care and tooling.
  → [Zero-Downtime Migrations](../03-data-and-storage/12-zero-downtime-migrations.md)
- **Deeply nested or highly variable data.** Modelling arbitrary JSON in tables is painful. (Though
  Postgres's `JSONB` handles this well — see below.)
- **Extreme write volume of simple records.** Time series, logs, and telemetry are better served by
  purpose-built stores.

**Systems:** PostgreSQL, MySQL, SQL Server, Oracle. And "NewSQL" — CockroachDB, TiDB, YugabyteDB,
Google Spanner — which offer SQL and ACID across a horizontally-scaled, sharded cluster. These
matter: they weaken the old "SQL can't scale writes" argument considerably.

---

## The NoSQL families

"NoSQL" isn't one thing. It's four unrelated categories that share only the property of not being
relational.

### 1. Key-value stores

`GET key` / `PUT key value`. The value is opaque.

**Strengths:** the simplest possible model, so it's the fastest and easiest to distribute. Partition
by key hash and you scale linearly, forever.

**Weaknesses:** you can only look things up by key. No querying by value, no joins, no aggregation.

**Use for:** caching, sessions, feature flags, user preferences, shopping carts, real-time counters.

**Systems:** Redis, Memcached, DynamoDB (in its simplest form), etcd, Riak.

### 2. Document stores

JSON-ish documents, grouped in collections. Schema-flexible; you can query inside the document.

```json
{
  "_id": "user_42",
  "name": "Bilal",
  "addresses": [
    {"type": "home", "city": "Lahore"},
    {"type": "work", "city": "Karachi"}
  ],
  "preferences": {"theme": "dark", "notifications": true}
}
```

**Strengths:** the document shape matches the object shape in your code. Related data lives together,
so one read fetches everything (no joins). Schema evolution is easy — add a field, done.

**Weaknesses:** the flexible schema means *nothing* validates your data, so your application must.
Denormalized data must be updated in many places. Cross-document joins are weak or absent. Large
documents that grow unboundedly (an array of comments) become a real problem.

**Use for:** content management, product catalogues, user profiles, event logging, anything where an
aggregate is read and written as a whole.

**Systems:** MongoDB, DynamoDB, Couchbase, Firestore.

### 3. Wide-column stores

A row key, then arbitrarily many columns grouped into families. Think "a sorted, distributed,
multi-dimensional map." Optimized for enormous write throughput and range scans over a partition.

```
Partition key: user_42
  ├─ 2026-07-22T10:00Z → {event: "login",    ip: "1.2.3.4"}
  ├─ 2026-07-22T10:05Z → {event: "view",     page: "/home"}
  └─ 2026-07-22T10:09Z → {event: "purchase", amount: 4200}
```

**Strengths:** massive write throughput (LSM-based, sequential writes), linear scaling, efficient
range queries within a partition, tunable consistency.

**Weaknesses:** **you must design the table around the queries you will run.** There is no ad-hoc
querying, no joins, and changing your access pattern usually means a new table and a migration. Hot
partitions are a constant operational concern.

**Use for:** time series, messaging history, IoT/sensor data, event logs, activity feeds — anything
write-heavy with known access patterns.

**Systems:** Cassandra, ScyllaDB, HBase, Google Bigtable.

### 4. Graph databases

Nodes and edges as first-class citizens, with traversal as the primary operation.

**Strengths:** relationship queries that are catastrophic in SQL become natural. "Friends of friends
who like X, within 4 hops" is a single traversal instead of four self-joins.

**Weaknesses:** a niche tool. Poor at bulk aggregation and simple record retrieval. Harder to scale
horizontally (graphs resist partitioning — any cut severs edges). Smaller talent pool.

**Use for:** social graphs, recommendations, fraud rings, knowledge graphs, network topology,
permission hierarchies.

**Systems:** Neo4j, Amazon Neptune, JanusGraph, Dgraph.
→ [Graph Databases](../03-data-and-storage/08-graph-databases.md)

---

## The comparison

| | Relational | Key-value | Document | Wide-column | Graph |
| --- | --- | --- | --- | --- | --- |
| Query flexibility | ⭐⭐⭐⭐⭐ | ⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ (traversals) |
| Write scalability | ⭐⭐ (⭐⭐⭐⭐ NewSQL) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| Schema safety | ⭐⭐⭐⭐⭐ | ✗ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Transactions | ⭐⭐⭐⭐⭐ | Single-key | Single-doc (multi-doc in modern MongoDB) | Single-partition | ⭐⭐⭐⭐ |
| Joins | Native | ✗ | Limited | ✗ | Native (traversal) |
| Operational maturity | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |

---

## The myths

🚨 **"SQL doesn't scale."** Misleading. SQL *reads* scale trivially with replicas. SQL *writes* scale
vertically very far — a well-tuned Postgres on modern hardware handles tens of thousands of writes
per second and terabytes of data. And NewSQL databases scale writes horizontally while keeping SQL
and ACID. The honest statement: *"relational writes on a single primary have a ceiling, and past it
you shard, which costs you joins and cross-shard transactions."*

🚨 **"NoSQL is schemaless."** No — it's **schema-on-read**. The schema still exists; it's just
enforced by your application code instead of the database, in every service, forever. When it drifts,
you find out in production. The flexibility is real, but so is the cost.

🚨 **"NoSQL is faster."** Only for its specific access patterns. A key lookup in DynamoDB is fast; a
key lookup in an indexed Postgres table is also fast. NoSQL wins on *write throughput at scale* and
*horizontal scaling*, not on raw per-operation speed.

🚨 **"NoSQL means no transactions."** Outdated. MongoDB has multi-document transactions, DynamoDB has
transactional writes, Cassandra has lightweight transactions. They're more limited and more
expensive than relational transactions, but they exist.

🚨 **"Postgres can't do JSON."** It can, well. `JSONB` gives you binary-stored JSON with indexing
(GIN), containment operators, and path queries. For many "we need a document store" cases, Postgres
with `JSONB` gives you documents *and* joins *and* transactions in one system.

🎙️ *"I'd start with Postgres. It handles the relational parts properly, and JSONB covers the
semi-structured fields. If we later hit a write ceiling on one table, we can move that specific
workload out rather than adopting a second database on day one."*

---

## How to actually choose

Ask these five questions, in order.

### 1. What are the access patterns?

The single most important question, and it comes *before* choosing a database.

- If you know exactly how data will be queried and it won't change → NoSQL is viable and often
  better.
- If queries will evolve, or the business will ask questions you can't predict → relational.

🚨 **This is the real reason NoSQL migrations fail.** Teams model Cassandra around today's queries,
the product changes, and the new query is impossible without rebuilding the table.

### 2. What's the data volume and write rate?

| Scale | Answer |
| --- | --- |
| < 1 TB, < 10k writes/sec | **One relational database.** No debate. |
| 1–10 TB, moderate writes | Relational + read replicas + caching |
| > 10 TB or > 50k writes/sec | Shard relational, or use NoSQL, or NewSQL |
| Petabytes, write-dominated | Wide-column (Cassandra/Bigtable) |

📐 Do the estimation first ([Back-of-the-Envelope](../01-foundations/09-back-of-envelope-estimation.md)).
Most systems that "need NoSQL for scale" turn out to be at 200 QPS.

### 3. What consistency do you need — per field?

Payments and inventory need strong consistency. View counts don't. You can (and should) use
different stores for different data.
→ [Consistency Models](../01-foundations/13-consistency-models.md)

### 4. What's the shape of the data?

Highly relational with many-to-many relationships → relational. Self-contained aggregates →
document. Time-ordered events per entity → wide-column. Relationships *are* the data → graph.

### 5. What can your team operate?

🚨 The most underweighted factor. A database nobody on the team can debug at 3 a.m. is a liability
regardless of its benchmarks. Managed services (RDS, Aurora, DynamoDB, Atlas) shift much of this
burden, and choosing one is a legitimate, senior answer.

---

## Polyglot persistence

Real systems use several databases, each for what it's good at:

```
E-commerce platform
├── PostgreSQL    → orders, payments, inventory   (ACID matters)
├── Redis         → sessions, cart, hot cache     (speed matters)
├── Elasticsearch → product search                (relevance matters)
├── Cassandra     → user activity events          (write volume matters)
├── S3            → product images                (size matters)
└── Neo4j         → "customers also bought"       (relationships matter)
```

⚖️ **The cost is real, though:** more systems to operate, monitor, back up, and secure; data
synchronization between them (usually via [CDC](../03-data-and-storage/11-change-data-capture.md)
or events); no cross-store transactions; and every engineer must learn several data models.

🎙️ **The balanced answer:** *"I'd start with Postgres for everything and add specialized stores only
when a specific workload demonstrably outgrows it — search first, probably, then the event stream.
Each additional datastore is real operational cost, so it needs to earn its place."*

---

## ⚖️ Trade-offs

| Choice | Gain | Cost |
| --- | --- | --- |
| Relational | Flexible queries, integrity, transactions, maturity | Write ceiling on one primary; schema migrations at scale |
| Key-value | Simplest and fastest; scales linearly | Lookup by key only |
| Document | Matches object shape; no joins needed; easy evolution | No enforced schema; denormalization update problems |
| Wide-column | Enormous write throughput; linear scaling | Must design around queries; no ad-hoc access; hot partitions |
| Graph | Natural traversals | Hard to scale horizontally; niche skills |
| Polyglot | Right tool per job | Operational multiplication; sync complexity |

---

## In the real world

- **Discord** moved message storage MongoDB → Cassandra → ScyllaDB as write volume grew into
  billions of messages. Their writeups are an excellent case study in outgrowing a database and what
  the migration actually costs.
- **Uber** moved *from* a sharded Postgres setup to a custom MySQL-based layer (Schemaless), and
  published detailed reasoning. Notably, this is a migration in the "unexpected" direction, which is
  a useful counterweight to the assumption that everyone ends up on NoSQL.
- **Stack Overflow** ran a massive site on a single SQL Server for years. Their architecture posts
  are the best available argument that vertical scaling plus caching covers far more ground than
  people assume.
- **Amazon DynamoDB** grew out of the Dynamo paper and is the reference for "design the table around
  your access patterns" — single-table design is the dominant DynamoDB modelling technique precisely
  because ad-hoc queries aren't available.
  → [NoSQL Modeling](../03-data-and-storage/05-nosql-modeling.md)

---

## 🚨 Interview traps

- **Choosing NoSQL for "scale" without estimating.** Do the arithmetic first.
- **Not asking about access patterns** before picking a store. This should be your first question.
- **Saying "SQL doesn't scale"** without qualification. It's wrong and it's checkable.
- **Ignoring operational cost** of a polyglot design.
- **Forgetting NewSQL exists** when the requirement is "SQL semantics at horizontal scale."
- **Picking one database for everything** when the data genuinely has different needs — or picking
  six when one would do. Both are failure modes.

---

## 🎙️ Soundbites

- *"Before choosing a store, what are the access patterns? If queries will evolve, I want a
  relational database; if they're fixed and write volume is the constraint, a wide-column store."*
- *"At 3 TB and 5,000 writes per second, this is comfortably one Postgres instance with read
  replicas. I'd revisit at 10× growth rather than shard now."*
- *"Orders and payments go in Postgres for ACID. Activity events go to Cassandra because they're
  append-only, high-volume, and queried by user and time range."*
- *"I'd use Postgres with JSONB for the variable attributes rather than adding MongoDB — that gets
  us document flexibility without a second system to operate."*

---

## 🛠️ Try it

**1. Model the same thing three ways.** Take a blog with posts, authors, comments, and tags. Model it
in: Postgres (normalized), MongoDB (documents), and Cassandra (query-driven tables). Then write
these queries against each:
- "Get a post with its author and comments"
- "Get all posts by an author, newest first"
- "Get all posts with tag X"
- "How many comments did each author receive last month?"

The last one is where the differences become vivid — trivial in SQL, awkward in MongoDB, and
requiring a purpose-built table in Cassandra.

**2. Find the write ceiling.** Run Postgres in Docker. Insert rows as fast as you can with 1, 10,
and 100 concurrent connections. Find where throughput stops improving. Now you have a real number
for "when would we need to shard?" instead of a vibe.

**3. Use JSONB properly.** In Postgres, store a JSONB column, add a GIN index, and query inside it.
Time it against a normalized equivalent. This will change how often you reach for a document store.

---

## Check yourself

<details>
<summary>1. What's the first question to ask before choosing a database?</summary>

"What are the access patterns?" — how will this data be read and written, how often, and will those
patterns change? Everything else follows. Fixed, well-understood patterns with high write volume
point to NoSQL; evolving or unpredictable queries point to relational. Asking about scale first is a
common mistake, because most systems' scale doesn't constrain the choice at all.
</details>

<details>
<summary>2. "NoSQL is schemaless." What's wrong with that statement?</summary>

The schema doesn't disappear — it moves from the database into your application code. Every service
that reads the data must know its shape and handle every historical variation. The database will
happily store `age: "twenty"` next to `age: 20`. So you get flexibility (fast iteration, no
migrations) at the cost of validation, discoverability, and a class of bugs that surfaces in
production rather than at write time. The accurate term is *schema-on-read*.
</details>

<details>
<summary>3. When is a wide-column store like Cassandra genuinely the right choice?</summary>

When you have very high write volume, time-ordered or naturally partitioned data, known and fixed
access patterns, a need for linear horizontal scaling, and tolerance for eventual consistency —
with no requirement for ad-hoc queries or joins. Canonical fits: message history, IoT sensor
readings, activity/event logs, and time-series metrics. The disqualifier is usually "the product team
will want to ask new questions of this data."
</details>

<details>
<summary>4. Your system has 500 GB of data and 2,000 writes per second. Does it need NoSQL?</summary>

No. That's comfortably within one relational database — 500 GB fits on a single machine with room to
spare, and 2,000 writes/second is well under what a tuned Postgres or MySQL handles. Add read
replicas for read scaling and a cache for hot data. Adopting NoSQL here means giving up joins,
transactions, and ad-hoc queries in exchange for scaling headroom you don't need. Revisit if you
approach 10× growth.
</details>

<details>
<summary>5. What are the real costs of polyglot persistence?</summary>

Operational multiplication (each store needs monitoring, backups, upgrades, security review,
capacity planning, and on-call expertise); data synchronization between stores, which is eventually
consistent and a common source of bugs; no cross-store transactions, so you need sagas or
compensating logic; team cognitive load, since every engineer must know several data models; and
duplicated data that can drift. It's often the right answer — but each store must be justified by a
workload the existing ones genuinely can't serve.
</details>

---

## Further reading

- [Database Indexing](./07-indexing.md) — next
- [Choosing a Database: A Decision Guide](../03-data-and-storage/06-choosing-a-database.md)
- [NoSQL Modeling](../03-data-and-storage/05-nosql-modeling.md)
- [Sharding](./09-sharding.md)
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 2
