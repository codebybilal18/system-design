# Storage Engines: B-Trees vs LSM-Trees

> How a database actually puts bytes on disk. Two designs, one fundamental trade-off, and it explains
> why Postgres and Cassandra behave so differently.

**Prerequisites:** [Computer Fundamentals](../01-foundations/01-computer-fundamentals.md), [Indexing](../02-building-blocks/07-indexing.md)
**Time to read:** ~24 minutes

---

## The problem

You need to store key-value pairs on disk and retrieve them fast. Disk has one dominant property
([Computer Fundamentals](../01-foundations/01-computer-fundamentals.md)):

```
Sequential write:  ~500 MB/s (SSD), ~200 MB/s (HDD)
Random write:      ~50 MB/s (SSD), ~2 MB/s (HDD)
```

**Sequential is 10–100× faster than random.** Everything below follows from that one fact.

The simplest possible database:

```bash
db_set() { echo "$1,$2" >> database; }              # append — sequential, fast
db_get() { grep "^$1," database | tail -1 | cut -d, -f2; }   # scan everything — O(n)
```

Writes are as fast as physically possible. Reads are hopeless. **The entire history of storage
engines is about keeping fast writes while making reads acceptable** — and the two answers pull in
opposite directions.

---

## B-trees: optimize for reads

The design behind almost every relational database — Postgres, MySQL/InnoDB, SQL Server, Oracle.

**The idea:** keep data in a balanced tree of fixed-size pages (usually 4–8 KB, matching the disk
page). Each lookup follows pointers down the tree.

```
                     [ 50 | 100 ]                 ← root (always cached)
                    /      |      \
            [10|30]     [60|80]     [150|200]     ← internal pages
           /   |   \    /   |  \    /    |   \
        [..] [..] [..] ...             [..] [..]  ← leaf pages: the actual data
         ↕     ↕    ↕                        ↕
        (leaves linked for range scans)
```

📐 With ~500 keys per page, a 4-level tree indexes 500⁴ = **62 billion keys**. Any lookup is 3–4 page
reads, and the top levels are always in the buffer pool — so it's typically **one actual disk read**.

**Writing means updating in place.** Find the right leaf page, modify it, write it back.

🚨 **That's a random write.** And if the page is full, it **splits**: allocate a new page, move half
the keys, update the parent (which may itself split, recursively up to the root). One logical insert
can become several random writes.

### The write-ahead log (WAL)

A page split that's half-finished when the machine loses power leaves a corrupted tree. So before
touching any page, the database appends the intended change to a **write-ahead log** — sequentially.

```
1. Append "change X" to the WAL      ← sequential, fsync'd, durable
2. Acknowledge the commit to the client
3. Modify pages in memory
4. Flush dirty pages to disk later, in the background
5. Crash? Replay the WAL from the last checkpoint
```

🚨 **This is one of the most important mechanisms in databases**, and it does much more than crash
recovery:

- **It's what makes commits fast.** The commit only waits for a sequential append, not for random
  page writes.
- **It's the basis of [replication](../02-building-blocks/08-replication.md)** — followers replay the
  leader's log.
- **It's the basis of [CDC](./11-change-data-capture.md)** — Debezium reads exactly this log.
- **It's how point-in-time recovery works** — restore a base backup, replay the log to any moment.

The trade-off: every committed write is written **twice** (once to the WAL, once to the data pages).
That's part of B-tree write amplification.

### B-tree characteristics

✅ **Predictable, fast reads** — always 3–4 page reads, no matter how much data.
✅ **Excellent range scans** — leaves are linked in sorted order.
✅ **Every key exists in exactly one place** — so uniqueness constraints and transactional in-place
updates are natural.
✅ Mature: 45 years of optimization, and every DBA understands them.

❌ **Random writes** — updates scatter across the disk.
❌ **Write amplification** — WAL + page write + page splits + every secondary index. One row insert
into a table with 5 indexes is 6+ physical writes.
❌ **Fragmentation** — pages end up partially full after splits and deletes, so the index is larger
than the data warrants and needs periodic maintenance (`VACUUM`, `OPTIMIZE TABLE`).

---

## LSM-trees: optimize for writes

The design behind Cassandra, RocksDB, LevelDB, HBase, ScyllaDB, and (optionally) MongoDB via
WiredTiger.

**The idea: never update in place. Only ever append.**

```mermaid
flowchart TB
    W[Write] --> WAL[Commit log<br/>sequential append, durability]
    W --> M["Memtable<br/>sorted structure in RAM"]
    M -->|full → flush| L0["SSTable L0<br/>sorted, immutable file"]
    L0 -->|compaction| L1[SSTable L1]
    L1 -->|compaction| L2[SSTable L2 …]
```

**The write path:**
1. Append to a commit log (durability).
2. Insert into the **memtable** — a sorted in-memory structure (skip list or red-black tree).
3. When the memtable fills (say 64 MB), flush it to disk as an **SSTable** — a sorted, **immutable**
   file. This is one large sequential write.
4. Background **compaction** merges SSTables, discarding superseded values and deleted keys.

🚨 **Every disk write is sequential.** That's the whole point, and it's why LSM-trees can absorb
enormous write throughput on cheap hardware.

**Deletes are interesting.** You can't delete from an immutable file, so you write a **tombstone** — a
marker saying "this key is deleted." The real removal happens during compaction.

⚖️ This causes a genuine operational problem: a workload that writes and deletes heavily accumulates
tombstones, and reads must scan past them. Cassandra users regularly hit "too many tombstones" errors
on queue-like workloads. **LSM-trees are a poor fit for use-as-a-queue patterns**, and knowing that is
a good practical signal.

### The read path — and why it needs help

A key might be in the memtable, or in *any* SSTable. A naive read checks all of them.

**Three optimizations make it viable:**

1. **[Bloom filters](../02-building-blocks/17-probabilistic-data-structures.md)** per SSTable —
   "this key is definitely not in this file." Most files are eliminated with zero disk I/O. This is
   the single most important read optimization in an LSM-tree.
2. **Sparse index** per SSTable — key → approximate file offset, held in memory.
3. **Newest first** — check the memtable, then SSTables in recency order, and stop at the first hit.

📐 Even so, a read may touch several files. **LSM reads are slower and less predictable than B-tree
reads**, especially for keys that don't exist (every Bloom filter must be consulted).

### Compaction strategies

The background merging is where LSM-tree tuning lives:

| Strategy | How | Trade-off |
| --- | --- | --- |
| **Size-tiered (STCS)** | Merge SSTables of similar size | Write-friendly; **needs up to 50% free disk** during compaction; worse read amplification |
| **Leveled (LCS)** | Keep non-overlapping SSTables per level | Read-friendly, predictable space; much more write amplification |
| **Time-window (TWCS)** | Group by time window | Ideal for time-series with TTL — whole SSTables expire at once |

🚨 **Compaction is not free, and it's the most common operational surprise with LSM engines.** It
consumes CPU, disk I/O, and disk space in the background — and it competes with your live traffic.
Latency spikes during compaction are a well-known phenomenon. Sizing disk at 2× your data for
size-tiered compaction is a real requirement, not a suggestion.

### LSM characteristics

✅ **Extremely high write throughput** — everything is sequential.
✅ **Better compression** — SSTables are immutable and sorted, so they compress well and stay
compressed.
✅ **No fragmentation** — compaction continuously rewrites into dense files.
✅ **Smaller on disk** than an equivalent B-tree, typically.

❌ **Reads touch multiple files** — slower and more variable.
❌ **Compaction competes with live traffic** — latency spikes, CPU and I/O cost.
❌ **Space amplification** — obsolete data lingers until compacted.
❌ **Tombstones** accumulate on delete-heavy workloads.

---

## The comparison

| | B-tree | LSM-tree |
| --- | --- | --- |
| Writes | Random, in-place | **Sequential, append-only** |
| Write throughput | Good | **Excellent** |
| Read latency | **Predictable, ~1 disk read** | Variable, may touch several files |
| Range scans | **Excellent** | Good |
| Write amplification | Moderate (WAL + pages + indexes) | Moderate–high (compaction rewrites data repeatedly) |
| Space amplification | Fragmentation | Obsolete data pending compaction |
| Compression | Poorer (in-place pages) | **Better** |
| Background work | `VACUUM` / defragmentation | **Compaction (significant)** |
| Transactions | Natural | Harder (data in many places) |
| Used by | Postgres, MySQL, SQL Server, Oracle | Cassandra, RocksDB, LevelDB, HBase, ScyllaDB |

🎙️ **The one-line summary worth memorizing:** *"B-trees optimize reads by paying for random writes;
LSM-trees optimize writes by paying for complex reads and background compaction."*

---

## The three amplifications

A useful framework — every storage engine trades between these, and you cannot minimize all three:

| | Definition | B-tree | LSM |
| --- | --- | --- | --- |
| **Read amplification** | Disk reads per logical read | Low (~1) | Higher (several SSTables) |
| **Write amplification** | Bytes written per logical byte | Moderate | Higher (compaction rewrites repeatedly) |
| **Space amplification** | Disk used per logical byte | Fragmentation (~1.3×) | Obsolete data (up to 2×) |

🚨 **This is the RUM conjecture** (Read, Update, Memory): you can optimize for at most two. It's a
genuinely useful frame for any storage discussion, and mentioning it signals real depth.

---

## Which one, when

**Choose a B-tree engine (Postgres, MySQL) when:**
- Reads dominate, or read latency must be predictable.
- You need transactions across multiple rows and tables.
- Range queries and sorting matter.
- You want operational simplicity and a large talent pool.
- **This is the default. Justify moving away from it.**

**Choose an LSM engine (Cassandra, RocksDB) when:**
- Writes dominate — time series, event logs, metrics, IoT, messaging.
- Write volume genuinely exceeds what a B-tree can absorb.
- The access pattern is known and mostly key/range lookups.
- You can accept eventual consistency and variable read latency.

📐 **The crossover point is higher than people assume.** A tuned Postgres on modern NVMe handles tens
of thousands of writes/second. Reaching for Cassandra at 2,000 writes/second is choosing operational
complexity you don't need.

🎙️ *"This is write-heavy — 100,000 inserts per second of append-only event data with known access
patterns. That's the LSM case, so Cassandra. If it were 5,000 writes/second with ad-hoc queries, I'd
stay on Postgres."*

---

## Beyond the two: what else exists

**Column-oriented storage.** Store all values of one column together rather than all fields of one
row. Analytical queries touching 3 of 50 columns read 6% of the data instead of 100%, and columns of
the same type compress spectacularly (10–100×). This is why analytics databases exist — ClickHouse,
Redshift, BigQuery, DuckDB, Parquet.
→ [Analytics Storage](./09-analytics-storage.md)

**Row vs column in one line:** rows for OLTP ("give me everything about order 42"), columns for OLAP
("average order value by month across 2 billion orders").

**In-memory engines** (Redis, SAP HANA) skip the disk problem entirely, at RAM prices.

**Hash indexes** (Bitcask) — an in-memory hash map of key → file offset. Extremely fast, but the key
set must fit in RAM and range queries are impossible.

**Fractal trees / B-ε trees** (TokuDB) buffer writes in internal nodes — a hybrid that improves B-tree
write performance.

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| B-tree | Predictable fast reads, transactions, range scans | Random writes, fragmentation, write amplification |
| LSM-tree | Huge write throughput, better compression | Slower/variable reads, compaction overhead, tombstones |
| Leveled compaction | Better reads, bounded space | More write amplification |
| Size-tiered compaction | Cheaper writes | Up to 2× disk space needed; worse reads |
| Column store | 10–100× faster analytics, great compression | Terrible for single-row reads and updates |
| Larger memtable | Fewer flushes, better batching | More data lost on crash (replayed from log), more RAM |

---

## In the real world

- **RocksDB** (Facebook's fork of LevelDB) is now an embedded storage engine inside dozens of
  systems: MySQL's MyRocks, CockroachDB, TiKV, Kafka Streams, Flink state backends. If you learn one
  LSM implementation, it's the one worth knowing.
- **Discord's move to ScyllaDB** was substantially about compaction: Cassandra's JVM garbage
  collection and compaction were causing latency spikes; ScyllaDB's C++ implementation with per-core
  sharding removed them. A good example of the *operational* characteristics of an engine mattering
  more than its theoretical properties.
- **Postgres's `VACUUM`** is the B-tree equivalent of compaction — reclaiming space from dead tuples.
  "We forgot to tune autovacuum" is behind a large share of Postgres performance incidents, and
  transaction ID wraparound is a genuinely scary failure mode worth reading about.

---

## 🚨 Interview traps

- **Not knowing why Cassandra handles writes so well.** The answer is sequential-only I/O, and it's
  a great chance to connect back to hardware fundamentals.
- **Forgetting compaction exists.** "Cassandra is fast for writes" is incomplete without "and
  compaction costs CPU, I/O, and disk space in the background."
- **Ignoring the WAL.** It's how commits are fast, how replication works, and how CDC works.
- **Choosing LSM for a read-heavy transactional workload.**
- **Using an LSM store as a queue** (write, read, delete) — tombstone accumulation makes this a known
  anti-pattern.
- **Not mentioning column stores** when the workload is analytical.

---

## 🎙️ Soundbites

- *"B-trees update in place, which means random writes; LSM-trees only ever append, which is why they
  absorb far more write throughput on the same hardware."*
- *"The write-ahead log is what makes commits fast — the client waits for a sequential append, not
  for random page writes. It's also what replication and CDC are built on."*
- *"Bloom filters are what make LSM reads viable — without them, every read would check every
  SSTable on disk."*
- *"Compaction isn't free: it competes with live traffic for CPU and I/O, and size-tiered compaction
  needs roughly double the disk space. That's a real operational cost of choosing Cassandra."*
- *"This workload is analytical — three columns out of fifty, aggregated over billions of rows. That's
  a column store, not a row store, regardless of B-tree or LSM."*

---

## 🛠️ Try it

**1. Watch write amplification.** In Postgres, insert 1 million rows into a table with 0 indexes,
then 5 indexes. Compare insert time *and* check `pg_stat_wal` for bytes written. The WAL volume
difference is the amplification, made visible.

**2. Watch compaction happen.** Run Cassandra in Docker, write a few million rows, then:
```bash
nodetool tablestats keyspace.table     # SSTable count, space used
nodetool compact keyspace table        # force compaction
nodetool tablestats keyspace.table     # watch the file count collapse
```
Monitor CPU and disk I/O during the compaction. That's the background cost.

**3. Cause the tombstone problem.** In Cassandra, insert 100,000 rows into a partition, delete 99,000
of them, then query the partition. Watch the read get slow and eventually warn about tombstones. This
is the "don't use Cassandra as a queue" lesson, demonstrated in five minutes.

**4. Feel the sequential/random difference directly.**
```bash
# Sequential write
dd if=/dev/zero of=seq.bin bs=1M count=1000 oflag=direct
# Random write
fio --name=rand --rw=randwrite --bs=4k --size=1G --direct=1
```
The ratio you measure is the reason both of these designs exist.

---

## Check yourself

<details>
<summary>1. Why can LSM-trees sustain much higher write throughput than B-trees?</summary>

Because every LSM disk write is sequential. Writes go to an in-memory memtable and a sequential
commit log; when the memtable fills it's flushed as one large sequential write to an immutable
SSTable. B-trees update pages in place, which means seeking to a specific location — a random write —
and page splits can cascade into several more. On an SSD sequential is ~10× faster than random; on an
HDD it's ~100×. The LSM design converts the entire write path into the operation hardware is best at.
</details>

<details>
<summary>2. What is a write-ahead log and why does it matter beyond crash recovery?</summary>

Before modifying data pages, the database appends the intended change to a sequential log and fsyncs
it — only then does it acknowledge the commit. Beyond crash recovery it does three more jobs:
**commit latency** (the client waits for a sequential append, not scattered random page writes);
**replication** (followers replay the leader's log — that's how streaming replication works); and
**change data capture** (tools like Debezium read the log to stream every committed change to other
systems). It also enables point-in-time recovery: restore a base backup and replay the log to any
moment.
</details>

<details>
<summary>3. Why do LSM-trees need Bloom filters?</summary>

Because a key can live in the memtable or in any of the SSTables on disk, and there's no single place
to look. Without filters, a read — especially for a key that doesn't exist — would have to check
every SSTable, meaning many disk reads. A Bloom filter per SSTable answers "this key is definitely
not in this file" in memory, eliminating most files with zero I/O. It's the difference between LSM
reads being usable and unusable. → [Probabilistic Data Structures](../02-building-blocks/17-probabilistic-data-structures.md)
</details>

<details>
<summary>4. What is compaction, and what does it cost you?</summary>

Background merging of SSTables: reading several sorted immutable files, merging them, discarding
superseded values and tombstoned keys, and writing new files. It's necessary because otherwise
SSTable count grows without bound and reads get slower, and because deleted/overwritten data is never
actually reclaimed. Costs: CPU and disk I/O that compete with live traffic (causing latency spikes),
write amplification (the same data is rewritten many times over its lifetime), and disk space —
size-tiered compaction can require up to double your data size as free space during a merge.
</details>

<details>
<summary>5. Why is using an LSM store as a work queue an anti-pattern?</summary>

Because queues are write-then-delete workloads, and LSM deletes write **tombstones** rather than
removing data. Reading the "head" of the queue means scanning past every tombstone for items already
processed — so reads get progressively slower until compaction removes them, and compaction can't
remove a tombstone until it's older than the grace period (needed to prevent deleted data
resurrecting from a lagging replica). Cassandra will start emitting tombstone warnings and eventually
fail queries. Use a purpose-built queue, or a B-tree store with `SKIP LOCKED`.
</details>

---

## Further reading

- [Transactions and ACID](./02-transactions.md) — next
- [Indexing](../02-building-blocks/07-indexing.md)
- [Change Data Capture](./11-change-data-capture.md)
- [Analytics Storage](./09-analytics-storage.md)
- Kleppmann, *DDIA*, Chapter 3 — the clearest explanation of this material anywhere
