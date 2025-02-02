# Transactions and ACID

> "All or nothing" sounds simple. Delivering it while a thousand other transactions run concurrently
> and the power might fail mid-write is one of the great achievements of computer science.

**Prerequisites:** [Storage Engines](./01-storage-engines.md), [Concurrency Basics](../01-foundations/15-concurrency-basics.md)
**Time to read:** ~22 minutes

---

## The problem

Transfer $100 from Ayesha to Bilal:

```sql
UPDATE accounts SET balance = balance - 100 WHERE id = 'ayesha';
UPDATE accounts SET balance = balance + 100 WHERE id = 'bilal';
```

Everything that can go wrong between those two lines:

- **The process crashes after the first statement.** $100 has vanished from the system.
- **The disk fails mid-write.** The row is half-updated and unreadable.
- **A concurrent transfer reads Ayesha's balance between the two statements.** It sees an
  inconsistent world where the money exists nowhere.
- **Two transfers from Ayesha run simultaneously.** Both read $500, both subtract $100, both write
  $400. One transfer silently disappeared — the **lost update**.
- **Ayesha only had $50.** The constraint was never checked and she's now overdrawn.

A transaction is the database's promise that a group of operations behaves as **one indivisible
operation** despite all of the above.

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 'ayesha';
  UPDATE accounts SET balance = balance + 100 WHERE id = 'bilal';
COMMIT;
```

---

## ACID, properly

Four guarantees, and they're less uniform than the acronym suggests.

### A — Atomicity

**All operations succeed, or none do.** If anything fails, everything rolls back as if it never
happened.

🚨 **The word is badly chosen.** Atomicity here has nothing to do with concurrency (that's
isolation). It's about **abortability** — the ability to safely give up partway through. Kleppmann
argues it should have been called that, and he's right.

**How it works:** the database writes an **undo log** alongside the
[WAL](./01-storage-engines.md#the-write-ahead-log-wal), recording the previous value of everything
changed. Rollback replays the undo log backwards. Crash recovery does the same for uncommitted
transactions found in the log.

**Why you care in system design:** atomicity is what lets you retry safely. Without it, a failed
operation leaves partial state, and you have no idea what to do next.

### C — Consistency

🚨 **The odd one out, and a common interview trip-up.**

ACID's "consistency" means **the database enforces your declared invariants** — foreign keys, unique
constraints, `CHECK` constraints, `NOT NULL`. A transaction takes the database from one valid state
to another valid state.

Note what this *isn't*:

- It is **not** the C in [CAP](../01-foundations/14-cap-and-pacelc.md), which is about what replicas
  show readers.
- It is **not** [distributed consistency](../01-foundations/13-consistency-models.md).
- It's arguably not even a database property — *you* define the invariants; the database just
  enforces the ones you declared. Application-level invariants ("a user's total order value must
  match their invoice sum") are your job.

🎙️ Being able to say *"the C in ACID is about constraint enforcement on a single database, which is
a completely different thing from the C in CAP"* is a small, specific, effective depth signal.

### I — Isolation

**Concurrent transactions don't interfere with each other.** Ideally, the result is as if they ran
one at a time.

This is the hardest property, and the one databases actually *weaken by default* for performance —
which is why it gets its own chapter. → [Isolation Levels](./03-isolation-levels.md)

🚨 **The default isolation level in Postgres, MySQL, Oracle, and SQL Server is not serializable.**
Most engineers assume their transactions are fully isolated. They aren't. This is the single most
important practical fact in this part of the guide.

### D — Durability

**Once committed, it survives** — crashes, power loss, restarts.

**How:** the WAL is `fsync`'d to disk before the commit is acknowledged. On restart, the log is
replayed.

📐 **Durability is a spectrum, not a boolean**, and this is where it gets interesting:

| Setting | Guarantee | Cost |
| --- | --- | --- |
| No fsync (OS buffer only) | Survives process crash, **not** power loss | Fastest |
| fsync to local disk | Survives power loss on this machine | ~0.1–10 ms per commit |
| fsync + synchronous replica | Survives this machine dying entirely | + one network round trip |
| + replica in another AZ | Survives a datacenter failure | + a few ms |
| + replica in another region | Survives a region failure | **+ 100–200 ms** |

⚖️ Every database exposes this as a knob: Postgres's `synchronous_commit`, MySQL's
`innodb_flush_log_at_trx_commit`, MongoDB's write concern, Cassandra's consistency level. **"Is this
durable?" is really "durable against which failure?"** — and answering that precisely is a strong
interview move.

🚨 And note: **a single machine's fsync is not enough** for anything important. Disks fail, machines
die, entire racks lose power. Real durability means the data is on more than one machine before you
acknowledge. → [Replication](../02-building-blocks/08-replication.md)

---

## How concurrency control actually works

Two families, and knowing the difference matters.

### Pessimistic: locking

Assume conflict is likely. Acquire a lock before touching data; others wait.

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 'ayesha' FOR UPDATE;   -- exclusive lock
UPDATE accounts SET balance = balance - 100 WHERE id = 'ayesha';
COMMIT;                                                         -- lock released
```

**Two-phase locking (2PL)** is the classic protocol: acquire all locks (growing phase), then release
them all at commit (shrinking phase). It gives you serializability.

- **Shared (read) locks:** many readers, no writers.
- **Exclusive (write) locks:** one writer, no readers.

❌ **Contention.** Hot rows serialize everything. A counter updated by every request becomes a
bottleneck regardless of how many servers you add.
❌ **Deadlock.** Transaction A holds row 1 and wants row 2; B holds row 2 and wants row 1. Both wait
forever.

Databases detect deadlocks (usually with a wait-for graph) and kill one transaction with an error.
🚨 **Your application must handle deadlock errors by retrying** — they're a normal condition, not a
bug. Code that doesn't retry on `40001` / `deadlock detected` will fail intermittently in production.

**Deadlock prevention:** always acquire locks in a consistent global order (e.g. always the lower
account ID first). This is the same rule as in
[thread-level concurrency](../01-foundations/15-concurrency-basics.md).

### Optimistic: version checking

Assume conflict is rare. Don't lock — check at commit time whether anyone else changed the data.

```sql
-- Read
SELECT balance, version FROM accounts WHERE id = 'ayesha';   -- balance=500, version=7

-- Write, conditional on nothing having changed
UPDATE accounts SET balance = 400, version = 8
WHERE id = 'ayesha' AND version = 7;
-- 0 rows updated? Someone else won. Re-read and retry.
```

✅ No lock contention; readers never block.
❌ Wasted work on conflict; **performs badly under high contention** (constant retries).

⚖️ **The rule: optimistic for low-contention, pessimistic for high-contention.** A flash sale on one
product is high contention — optimistic locking would produce a retry storm. Editing your own
profile is low contention — optimistic is ideal.

🎙️ *"I'd use optimistic concurrency with a version column for profile edits — conflicts are rare and
readers never block. For inventory decrements during a flash sale I'd use a pessimistic row lock or
a conditional atomic update, because at high contention optimistic retries would thrash."*

### MVCC — how modern databases actually do it

**Multi-Version Concurrency Control** is what Postgres, MySQL/InnoDB, and Oracle really use, and it's
worth understanding because it explains a lot of their behaviour.

Instead of overwriting a row, keep **multiple versions**, each tagged with the transaction that
created it. Each transaction sees a **snapshot** — the versions that were committed when it started.

🚨 **The headline property: readers never block writers, and writers never block readers.** A
long-running report doesn't lock out updates; an update doesn't stall the report. This is why MVCC
won.

**The costs, which show up as real operational issues:**

- **Old versions accumulate.** Postgres needs `VACUUM` to reclaim dead tuples; InnoDB has an undo
  log and purge thread. Autovacuum falling behind is behind a large share of Postgres performance
  incidents.
- **A long-running transaction holds back cleanup** — nothing newer than the oldest open snapshot can
  be vacuumed. 🚨 An idle-in-transaction connection left open for hours will bloat your entire
  database. This is a genuinely common production problem.
- **Writes still conflict.** MVCC removes read-write blocking, not write-write blocking.

---

## Transactions in distributed systems

Everything above assumes **one database**. Once data spans machines, all of it gets harder.

| Situation | What's available |
| --- | --- |
| Single node | Full ACID |
| Replicated (one leader) | ACID at the leader; replicas lag |
| Sharded, transaction within one shard | Full ACID |
| Sharded, across shards | 🚨 **Two-phase commit or sagas** |
| Across microservices | 🚨 **Sagas — no ACID** |

**Two-phase commit (2PC)** gets you atomicity across nodes: a coordinator asks everyone to *prepare*,
then tells everyone to *commit*. It works, but it **blocks** — if the coordinator dies after the
prepare phase, participants hold locks indefinitely, unable to decide.
→ [Distributed Transactions](../04-distributed-systems/09-distributed-transactions.md)

**Sagas** are the practical alternative: a sequence of local transactions, each with a compensating
action to undo it. You get eventual consistency and no locks, but no isolation — intermediate states
are visible.
→ [Saga Pattern](../04-distributed-systems/10-saga-pattern.md)

🚨 **This is why "we'll shard" is a bigger decision than it looks.** You're not just splitting data;
you're giving up cross-shard transactions, and the replacement is a substantial amount of application
logic. → [Sharding](../02-building-blocks/09-sharding.md)

**NewSQL** (Spanner, CockroachDB, TiDB, YugabyteDB) provides distributed ACID transactions, using
consensus plus careful clock handling. It's real, and it costs latency — a cross-region transaction
pays cross-region round trips.

---

## Practical guidance

**Keep transactions short.** 🚨 The most important rule. A transaction holds locks and blocks MVCC
cleanup for its entire life.

```python
# ❌ Terrible: holds a transaction across a network call to a third party
with db.transaction():
    order = create_order()
    charge_card(order)          # 800 ms external API call, holding locks the whole time
    update_inventory(order)

# ✅ Better: transaction covers only database work
with db.transaction():
    order = create_order(status='pending')
    reserve_inventory(order)
charge_card(order)              # outside the transaction
with db.transaction():
    mark_order_paid(order)
```

The first version holds locks for nearly a second per order. Under load, the connection pool
exhausts and everything stops.

**Never hold a transaction across:** an HTTP call, a message publish, a file upload, user input, or
a `sleep`.

**Do the work in the database where you can.** `UPDATE accounts SET balance = balance - 100` is
atomic in one statement. Read-modify-write in application code needs a lock or a version check.

**Handle retryable errors.** Deadlocks and serialization failures are normal. Wrap transactions in a
retry with backoff.

**Watch connection pool interaction.** An open transaction holds a connection. Long transactions ×
concurrency = pool exhaustion. → [Connection Pooling](../10-performance/06-connection-pooling.md)

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Transactions | Correctness under concurrency and failure | Locks, contention, reduced throughput |
| Pessimistic locking | Correct under high contention | Blocking, deadlocks, serialization |
| Optimistic locking | No blocking; great when conflicts are rare | Retry storms under contention |
| MVCC | Readers don't block writers | Version bloat; vacuum burden; long transactions are toxic |
| Stronger durability (fsync + sync replica) | Survives more failures | Latency per commit |
| Distributed transactions (2PC) | Atomicity across nodes | Blocking, coordinator SPOF, slow |
| Sagas | No locks, works across services | No isolation; compensation logic; eventual consistency |

---

## In the real world

- **Postgres transaction ID wraparound** is a famous operational hazard: MVCC uses a 32-bit
  transaction counter, and if `VACUUM` doesn't run for long enough, the database goes into emergency
  read-only mode to avoid data loss. Several companies have had multi-hour outages from this. It's the
  clearest example of MVCC's hidden maintenance cost.
- **Stripe's API** uses database transactions plus idempotency keys together — the transaction gives
  atomicity within their system, the idempotency key protects against duplicate requests from the
  network. Both are needed; neither substitutes for the other.
  → [Idempotency](../04-distributed-systems/11-idempotency.md)
- **Google Spanner** provides externally-consistent distributed transactions by using GPS and atomic
  clocks to bound clock uncertainty, then waiting out that uncertainty before committing. It proves
  distributed ACID is possible — and that it costs you a few milliseconds of deliberate waiting on
  every commit.

---

## 🚨 Interview traps

- **Confusing ACID's C with CAP's C.** Different concepts entirely.
- **Assuming transactions are serializable by default.** They're almost never configured that way.
- **Holding transactions across external calls.** An instant negative signal if it appears in your
  design.
- **Not handling deadlock retries.** They're normal operation, not exceptional.
- **Forgetting that sharding removes cross-shard transactions.** Say what replaces them.
- **Claiming durability without specifying against what failure.** A local fsync doesn't survive the
  machine dying.
- **Read-modify-write in application code** without a version check or a lock.

---

## 🎙️ Soundbites

- *"The C in ACID is constraint enforcement on one database — that's a different thing from CAP's C,
  which is about what replicas show readers."*
- *"Durable against what? A local fsync survives a process crash and a power cut on that machine, but
  not the machine dying. For real durability I'd want a synchronous replica in another AZ before we
  acknowledge the commit."*
- *"I'd keep the payment call outside the transaction. Holding database locks across an 800 ms
  external API call would exhaust the connection pool under any real load."*
- *"Optimistic concurrency with a version column for profile edits, since conflicts are rare. For the
  inventory counter during a flash sale, a conditional atomic update — optimistic retries would
  thrash at that contention level."*
- *"Once we shard, cross-shard transactions are gone. For the one flow that needs them I'd use a saga
  with compensating actions rather than two-phase commit, which blocks if the coordinator dies."*

---

## 🛠️ Try it

**1. Create a lost update.** Two concurrent sessions in Postgres:

```sql
-- Session 1                          -- Session 2
BEGIN;                                BEGIN;
SELECT balance FROM accounts          SELECT balance FROM accounts
  WHERE id=1;      -- 500               WHERE id=1;      -- 500
UPDATE accounts SET balance = 400     UPDATE accounts SET balance = 400
  WHERE id=1;                           WHERE id=1;      -- blocks…
COMMIT;                               COMMIT;            -- …then overwrites
-- Final balance: 400, not 300. One withdrawal vanished.
```

Now redo it with `SELECT ... FOR UPDATE` and watch it become correct.

**2. Cause a deadlock deliberately.** Session 1 updates row A then row B; session 2 updates row B
then row A. Postgres will detect it and kill one with `deadlock detected`. Then fix it by having both
sessions update rows in ID order — and notice that the fix is a *convention*, not a feature.

**3. See MVCC bloat.** Open a transaction and leave it idle. In another session, update the same table
100,000 times. Then check:
```sql
SELECT relname, n_dead_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC;
```
Dead tuples pile up and `VACUUM` can't reclaim them while your idle transaction holds its snapshot.
This is the single most useful thing to have witnessed before running Postgres in production.

**4. Measure durability's cost.**
```sql
SET synchronous_commit = off;   -- then benchmark inserts
SET synchronous_commit = on;    -- benchmark again
```
The throughput difference is exactly what you're paying for durability.

---

## Check yourself

<details>
<summary>1. What does the C in ACID actually mean, and why is it confusing?</summary>

It means the database enforces the invariants *you declared* — foreign keys, unique constraints,
`CHECK` constraints, `NOT NULL` — so a transaction moves the database from one valid state to
another. It's confusing because it shares a name with CAP's consistency (what replicas show readers)
and with distributed consistency models, which are unrelated concepts about multi-node behaviour.
It's also arguably not a database guarantee at all: the database only enforces what you tell it to,
and application-level invariants remain your responsibility.
</details>

<details>
<summary>2. Why is holding a transaction open across an external API call so damaging?</summary>

The transaction holds locks and a database connection for the entire duration of the external call —
potentially hundreds of milliseconds or, if the third party is degraded, tens of seconds. Under
concurrency, connections in the pool are all tied up waiting on someone else's network, so unrelated
requests can't get a connection and the whole application stalls. With MVCC there's a second cost: the
open snapshot prevents `VACUUM` from reclaiming dead tuples database-wide, causing bloat. The fix is
to structure the flow as: short transaction → external call → short transaction, with a status field
tracking the intermediate state.
</details>

<details>
<summary>3. When is optimistic concurrency the wrong choice?</summary>

Under high contention. Optimistic control does the work, then checks at commit whether anyone else
changed the data, and retries from scratch if so. When many transactions target the same row — a
flash-sale inventory counter, a global sequence, a popular item's like count — most attempts fail and
retry, so you get a retry storm that burns CPU and gets slower as load increases. Pessimistic locking
(or a single atomic `UPDATE ... SET x = x - 1 WHERE x > 0`) serializes access cleanly instead. Use
optimistic where conflicts are genuinely rare.
</details>

<details>
<summary>4. What does MVCC give you, and what does it cost?</summary>

It gives you the property that **readers never block writers and writers never block readers** — each
transaction sees a consistent snapshot from its start time, so a long analytical query doesn't lock
out updates. Costs: old row versions accumulate and must be reclaimed (Postgres `VACUUM`, InnoDB
purge), which is background work that can fall behind; a long-running or idle-in-transaction session
pins the oldest snapshot and prevents cleanup of *anything* newer, bloating the whole database; and
write-write conflicts still occur — MVCC removes read/write blocking, not write/write.
</details>

<details>
<summary>5. What happens to transactions when you shard your database?</summary>

Transactions confined to a single shard still get full ACID. Transactions spanning shards do not —
there's no shared transaction manager. Your options become: **two-phase commit**, which provides
atomicity but blocks if the coordinator fails after the prepare phase (participants hold locks with
no way to decide), and is slow; **sagas**, a sequence of local transactions each with a compensating
action, giving eventual consistency and no isolation (intermediate states are visible to others); or
**NewSQL** databases like Spanner and CockroachDB that implement distributed transactions natively at
the cost of coordination latency. Practically, most teams design the shard key so that transactional
operations stay within one shard.
</details>

---

## Further reading

- [Isolation Levels & Anomalies](./03-isolation-levels.md) — next, and it's where the surprises are
- [Distributed Transactions](../04-distributed-systems/09-distributed-transactions.md)
- [Saga Pattern](../04-distributed-systems/10-saga-pattern.md)
- [Idempotency](../04-distributed-systems/11-idempotency.md)
- Kleppmann, *DDIA*, Chapter 7
