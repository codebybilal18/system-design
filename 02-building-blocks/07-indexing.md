# Database Indexing

> The cheapest 1000× performance improvement available anywhere in computing — and the thing most
> slow systems are missing.

**Prerequisites:** [Computer Fundamentals](../01-foundations/01-computer-fundamentals.md), [Databases Overview](./06-databases-overview.md)
**Time to read:** ~24 minutes

---

## The problem

A table with 10 million users. You run:

```sql
SELECT * FROM users WHERE email = 'bilal@example.com';
```

Without an index, the database reads **every row** — a *full table scan* — comparing each email
until it finds a match (or reaches the end).

📐 10 million rows × ~200 bytes = 2 GB to read. From SSD at ~1 GB/s that's **2 seconds**. And that's
per query. At 100 QPS you need 200 seconds of disk time per second. It's not slow; it's impossible.

With an index: ~4 disk reads, **under 1 millisecond**. A 2,000× improvement from one line of DDL.

---

## 🧠 Mental model: the book index

A 900-page textbook. You want everything about "quicksort."

**Without an index:** start at page 1, read every page. Ten hours.

**With the index at the back:** flip to Q, find "quicksort … 412, 587," turn to those pages. Thirty
seconds.

The index is a **separate, sorted structure** that maps values to locations. It costs extra pages
(storage), and it must be updated whenever the book changes (write cost). That's the entire trade-off,
and it's exactly the database's trade-off too.

---

## How a B-tree index works

Almost every relational index is a **B+ tree**: a balanced tree where all values live in the leaves,
and leaves are linked together in sorted order.

```
                     [ 50 | 100 ]                     ← root (in memory)
                    /      |      \
            [10|30]     [60|80]     [150|200]         ← internal nodes
           /   |   \    /   |  \    /    |   \
        [..] [..] [..] ...              [..] [..]     ← leaves: value → row pointer
         ↕     ↕    ↕                          ↕
        (leaves are linked, so range scans walk sideways)
```

**Why it's fast:** each node holds hundreds of keys (a node is one disk page, ~8 KB), so the tree is
extremely wide and therefore shallow.

📐 With a fanout of ~500, a 3-level tree indexes 500³ = **125 million rows**. A 4-level tree indexes
62 billion. So *any* lookup in a realistic table is 3–4 page reads — and the top levels are almost
always cached in RAM, so it's typically **one actual disk read**.

**What B-trees give you beyond equality:**

| Query type | Works? |
| --- | --- |
| `WHERE email = 'x'` | ✅ Equality |
| `WHERE age > 30` | ✅ Range — find the start, walk the linked leaves |
| `WHERE name LIKE 'Bil%'` | ✅ Prefix — it's a range |
| `WHERE name LIKE '%lal'` | ❌ **Suffix — no.** Can't find a starting point |
| `ORDER BY created_at` | ✅ Leaves are already sorted; no sort step needed |
| `WHERE LOWER(email) = 'x'` | ❌ **Function on the column kills the index** (unless you index the expression) |

🚨 That last row is one of the most common real-world index failures. `WHERE DATE(created_at) =
'2026-07-22'` cannot use an index on `created_at`. Rewrite as a range:
`WHERE created_at >= '2026-07-22' AND created_at < '2026-07-23'`.

---

## Clustered vs secondary indexes

**Clustered index** — the index *is* the table. Rows are physically stored in the leaves, in index
order. You get one per table (data can only be sorted one way).

- InnoDB (MySQL) clusters on the primary key, always.
- SQL Server clusters on the primary key by default.
- **PostgreSQL has no clustered indexes** — it stores rows in a heap and all indexes are secondary.

**Secondary index** — a separate structure whose leaves hold a *pointer* to the row.

🚨 **The consequence in InnoDB:** a secondary index lookup requires **two** traversals — walk the
secondary index to find the primary key, then walk the clustered index to find the row. This is why
a large primary key (a UUID string) makes every secondary index bigger and slower, and it's part of
the argument for small, sequential primary keys.
→ [Unique ID Generation](./16-unique-id-generation.md)

---

## Composite indexes and the leftmost-prefix rule

An index on multiple columns:

```sql
CREATE INDEX idx_user_status_date ON orders (user_id, status, created_at);
```

The index is sorted by `user_id`, then `status`, then `created_at` — like sorting a phone book by
last name, then first name, then middle name.

**This one index serves these queries:**

```sql
WHERE user_id = 42                                        ✅ leftmost column
WHERE user_id = 42 AND status = 'shipped'                 ✅ leftmost two
WHERE user_id = 42 AND status = 'shipped'
      AND created_at > '2026-01-01'                       ✅ all three
WHERE user_id = 42 ORDER BY status, created_at            ✅ order matches
```

**And cannot serve these:**

```sql
WHERE status = 'shipped'                                  ❌ skips user_id
WHERE created_at > '2026-01-01'                           ❌ skips the first two
WHERE status = 'shipped' AND created_at > '2026-01-01'    ❌ skips user_id
```

🚨 **This is the leftmost-prefix rule, and it's the most commonly tested indexing concept in
interviews.** You can use a contiguous prefix starting from the left. You cannot skip a column.

**Column order rules:**
1. **Equality columns first**, range columns last. Once you use a range, columns after it can't be
   used for filtering — only for ordering. `(user_id, created_at)` works for
   `user_id = 42 AND created_at > X`; `(created_at, user_id)` does not.
2. **Highest selectivity first** among equality columns (roughly — fewer matching rows sooner means
   less to scan).
3. **Match your `ORDER BY`** so the database skips the sort entirely.

**Covering indexes** are the payoff of composites. If the index contains every column the query
needs, the database never touches the table at all:

```sql
CREATE INDEX idx_covering ON orders (user_id, status) INCLUDE (total);
SELECT status, total FROM orders WHERE user_id = 42;   -- index-only scan
```

📐 An index-only scan can be several times faster than an index scan plus table lookups, because it
skips the random I/O of fetching rows. Look for "Index Only Scan" in `EXPLAIN`.

---

## Other index types

| Type | What it's for | Notes |
| --- | --- | --- |
| **B-tree** | Everything by default | Equality, ranges, prefixes, sorting |
| **Hash** | Exact equality only | Slightly faster for `=`, but no ranges, no sorting. Rarely worth it |
| **GIN (inverted)** | Arrays, JSONB, full-text | The index that makes Postgres JSONB and text search viable |
| **GiST / SP-GiST** | Geometric, geospatial, ranges | "Find points within this box" → [Geospatial](./21-geospatial-indexing.md) |
| **BRIN** | Huge tables with naturally ordered data | Stores min/max per block. Tiny — megabytes for a billion rows. Perfect for time-series appended in time order |
| **Bitmap** | Low-cardinality columns in analytics | Common in data warehouses |
| **Full-text / inverted** | Search by words | → [Search Systems](./12-search-systems.md) |

**Partial indexes** are underused and excellent:

```sql
CREATE INDEX idx_pending ON orders (created_at) WHERE status = 'pending';
```

If 99% of orders are completed and you only ever query pending ones, this index is 1% of the size,
stays in memory, and is far faster to maintain. Very common in job-queue tables.

---

## What indexes cost

Indexes are not free, and the cost lands on writes.

**1. Storage.** An index on a column typically costs 10–30% of the table size. Ten indexes can make
your indexes larger than your data.

**2. Write amplification.** Every `INSERT`, `UPDATE` (of an indexed column), and `DELETE` must update
**every** affected index.

📐 A table with 8 indexes: one insert becomes 9 writes (the row plus 8 index updates), each
potentially causing a B-tree page split. This is why bulk-loading advice is always "drop the indexes,
load, rebuild."

**3. Memory pressure.** Indexes compete with data for the buffer pool. Too many indexes means less
room for hot data, and your cache hit rate drops.

**4. Optimizer confusion.** With many overlapping indexes, the planner may choose badly.

⚖️ **The trade in one line: indexes make reads fast and writes slow.** A read-heavy table wants many
indexes. A write-heavy one wants few.

🎙️ *"This table is write-heavy — 20,000 inserts per second — so I'd keep indexes to the minimum the
queries actually require. Each additional index is another B-tree to maintain on every write."*

---

## Reading a query plan

The skill that separates people who guess from people who know.

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 42 AND status = 'shipped';
```

**What to look for:**

| You see | Means |
| --- | --- |
| `Seq Scan` on a large table | ❌ No usable index. The main thing you're hunting for. |
| `Index Scan` | ✅ Using an index, then fetching rows |
| `Index Only Scan` | ✅✅ Covering index — never touched the table |
| `Bitmap Heap Scan` | Combining multiple indexes, or fetching many rows |
| `rows=1000` vs `actual rows=500000` | 🚨 **Bad statistics.** The planner's estimate is wildly wrong, so its plan choice is too. Run `ANALYZE`. |
| `Nested Loop` with a big outer side | Often a missing index on the join column |
| `Sort` with high cost | An index matching your `ORDER BY` would eliminate it |

🚨 **The estimate-vs-actual mismatch is the single most valuable thing to check.** The planner makes
decisions from statistics; if the statistics are stale, it picks a plan that made sense for last
month's data. This is the classic cause of "the query was fast yesterday and is slow today with no
code change."

---

## Finding missing indexes

```sql
-- PostgreSQL: which queries are slowest overall?
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;

-- Which tables are getting sequential scans?
SELECT relname, seq_scan, seq_tup_read, idx_scan
FROM pg_stat_user_tables WHERE seq_scan > 0 ORDER BY seq_tup_read DESC;

-- Which indexes are never used? (drop these — they're pure write cost)
SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes WHERE idx_scan = 0;
```

🚨 Sort by **total** time, not mean. A query taking 5 ms called a million times costs far more than a
2-second query called twice — and it's the one worth fixing.

That last query is worth running on any real system. Unused indexes are common, and every one is
pure write overhead with zero benefit.

---

## Indexes in NoSQL

The concept doesn't disappear.

- **DynamoDB:** the partition key + sort key *is* the primary index. **Global Secondary Indexes**
  (different partition key) and **Local Secondary Indexes** (same partition, different sort key) let
  you query other ways — but GSIs are eventually consistent, cost extra write capacity, and are
  effectively separate tables maintained for you.
- **MongoDB:** B-tree indexes much like relational ones, including compound indexes with the same
  leftmost-prefix rule.
- **Cassandra:** the partition key determines placement and the clustering key determines order
  within it. Secondary indexes exist but are widely discouraged — they query every node. The
  Cassandra way is to create a *new table* per access pattern.

🚨 **The Cassandra point is a good interview detail:** in wide-column stores you don't add an index,
you denormalize into another table. That's the trade-off of "design around access patterns."

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Add an index | Orders of magnitude faster reads | Slower writes, more storage, more memory pressure |
| Composite index | Serves several query shapes; enables covering | Only works left-to-right; column order matters a lot |
| Covering index | Index-only scans, no table access | Larger index; more write cost |
| Partial index | Tiny and fast for a filtered subset | Only helps queries with the matching predicate |
| Many indexes | Every query is fast | Writes slow down proportionally; buffer pool thrashes |
| No indexes | Fastest writes | Reads become table scans |

---

## In the real world

- **The "add an index" fix** is genuinely the most common resolution to production performance
  incidents. Before scaling hardware or adding caches, check `pg_stat_statements` and the query
  plans. A missing index on a foreign key is close to a universal experience.
- **Index-only scans** are why analytics teams build narrow covering indexes for hot dashboards —
  a dashboard query that never touches the heap can be 10× faster.
- **Uber's Schemaless** and similar systems deliberately limit indexing options, because at their
  write volume the maintenance cost of arbitrary secondary indexes was prohibitive. Knowing that
  indexing is *a write-throughput decision*, not just a read optimization, is the senior framing.

---

## 🚨 Interview traps

- **Not mentioning indexes at all** when discussing query performance. It should be your first
  answer, before caching or replicas.
- **"We'll index everything."** Then writes collapse. State the write cost.
- **Not knowing the leftmost-prefix rule.** Very commonly asked.
- **Wrapping the indexed column in a function** in an example query.
- **Forgetting that indexes need maintenance** — statistics, bloat, rebuilds.
- **Ignoring the read/write ratio.** The right number of indexes depends entirely on it.

---

## 🎙️ Soundbites

- *"Before adding a cache, I'd check the query plan — a missing index is a 1000× win that costs us
  one line of DDL, and it's cheaper than any infrastructure."*
- *"I'd use a composite index on (user_id, created_at) in that order — equality first, range last —
  which also lets us skip the sort for the ORDER BY."*
- *"This is a write-heavy table, so I'd keep indexes minimal. Every index is another B-tree we
  maintain on all 20,000 writes per second."*
- *"A partial index on just the pending rows would be a fraction of the size and stay entirely in
  memory, since 99% of rows are completed and we never query those."*

---

## 🛠️ Try it

**1. See the difference.** Load a million rows into Postgres and measure:

```sql
CREATE TABLE users (id BIGSERIAL PRIMARY KEY, email TEXT, city TEXT, created_at TIMESTAMPTZ);
INSERT INTO users (email, city, created_at)
SELECT 'user' || i || '@example.com',
       (ARRAY['Lahore','Karachi','Dubai','Berlin'])[1 + i % 4],
       now() - (i || ' minutes')::interval
FROM generate_series(1, 1000000) i;

EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'user500000@example.com';
-- Seq Scan, ~200 ms

CREATE INDEX idx_email ON users (email);
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'user500000@example.com';
-- Index Scan, ~0.1 ms
```

**2. Prove the leftmost-prefix rule.**
```sql
CREATE INDEX idx_city_created ON users (city, created_at);
EXPLAIN SELECT * FROM users WHERE city = 'Lahore';                       -- uses it
EXPLAIN SELECT * FROM users WHERE created_at > now() - interval '1 day'; -- does NOT
```

**3. Measure the write cost.** Time inserting 100,000 rows into the table with 0 indexes, then 1,
then 5. Plot it. That curve is why "index everything" is wrong.

**4. Break an index with a function.**
```sql
EXPLAIN SELECT * FROM users WHERE LOWER(email) = 'user1@example.com';   -- Seq Scan!
CREATE INDEX idx_email_lower ON users (LOWER(email));                    -- now it works
```

---

## Check yourself

<details>
<summary>1. You have an index on (a, b, c). Which of these can use it: WHERE b = 1; WHERE a = 1 AND c = 2; WHERE a = 1 AND b = 2?</summary>

- `WHERE b = 1` — **no.** It skips the leftmost column, so there's no way to locate a starting point.
- `WHERE a = 1 AND c = 2` — **partially.** It uses the index for `a`, then filters on `c` among those
  rows. Useful but not as good as a matching index.
- `WHERE a = 1 AND b = 2` — **yes.** A contiguous leftmost prefix.

The rule: you can use columns left-to-right without gaps.
</details>

<details>
<summary>2. Why does <code>WHERE DATE(created_at) = '2026-07-22'</code> not use an index on created_at?</summary>

The index stores raw `created_at` values in sorted order. `DATE(created_at)` is a computed value the
index knows nothing about, so the database has to evaluate the function on every row to test the
condition — a full scan. Fix it by rewriting as a range over the raw column
(`created_at >= '2026-07-22' AND created_at < '2026-07-23'`), which the index handles natively, or
by creating an expression index on `DATE(created_at)`.
</details>

<details>
<summary>3. Your table has 12 indexes and inserts have become slow. Explain and fix.</summary>

Every insert writes the row plus updates all 12 B-trees, each of which may split pages — so one
logical write becomes 13+ physical writes with random I/O. Fix: find unused indexes
(`idx_scan = 0` in `pg_stat_user_indexes`) and drop them; consolidate overlapping indexes (an index
on `(a)` is redundant if you have `(a, b)`); consider partial indexes to shrink the ones you keep;
and question whether some read queries can tolerate being slower in exchange for write throughput.
</details>

<details>
<summary>4. What's a covering index and why is it faster?</summary>

An index that contains every column a query needs, so the database answers entirely from the index
and never reads the table ("index-only scan"). It's faster because it skips the random I/O of
fetching heap rows — often the dominant cost when a query matches many rows. The cost is a larger
index (more storage, more write overhead), so it's worth it for hot, high-frequency queries rather
than by default.
</details>

<details>
<summary>5. A query was fast last month and is slow now, with no code changes. What do you check?</summary>

First, the query plan — has it changed? The most common cause is **stale statistics**: the planner
estimates row counts from statistics, and as data volume or distribution shifts, an old estimate
leads it to pick a plan that no longer fits (e.g. a nested loop that was fine at 1,000 rows and is
catastrophic at 1,000,000). Run `ANALYZE`. Other candidates: the table grew past the point where the
working set fits in the buffer pool; index bloat; a change in data skew making a previously-selective
predicate non-selective; or lock contention. Compare `EXPLAIN ANALYZE`'s estimated vs actual rows —
a large gap points straight at statistics.
</details>

---

## Further reading

- [Replication](./08-replication.md) — next
- [Storage Engines: B-Trees vs LSM-Trees](../03-data-and-storage/01-storage-engines.md)
- [Finding Bottlenecks](../10-performance/01-finding-bottlenecks.md)
- [Use The Index, Luke](https://use-the-index-luke.com) — the best free resource on this topic
