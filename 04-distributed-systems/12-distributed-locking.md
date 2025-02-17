# Distributed Locking

> Mutual exclusion across machines. It looks like a mutex and it isn't one — and the difference has
> caused a lot of corrupted data.

**Prerequisites:** [Coordination Services](../02-building-blocks/18-coordination-services.md), [Idempotency](./11-idempotency.md)
**Time to read:** ~22 minutes

---

## The problem

Ten worker instances. Exactly one should process this job / write this file / send this invoice.

On one machine, a mutex solves it. The OS guarantees that only one thread holds it, and if the
thread dies the OS knows.

Across machines, there is no OS. There is a network that drops messages, processes that pause
without warning, and clocks that disagree. **Every guarantee a local mutex gives you is gone.**

---

## The naive implementation, and why it's wrong

```python
# ❌ Broken in three ways
if not redis.get("lock:job-42"):
    redis.set("lock:job-42", "mine")
    do_work()
    redis.delete("lock:job-42")
```

**Bug 1 — not atomic.** Two clients both `GET` nothing, both `SET`, both proceed. Fix: `SET NX`,
which is a single atomic operation.

**Bug 2 — no expiry.** The holder crashes, and the lock is held forever. Nobody can ever run the job
again. Fix: `SET NX EX 30`.

**Bug 3 — anyone can delete anyone's lock.** Client A's lock expires, client B acquires it, then A
finishes and deletes the lock — releasing *B's* lock. Fix: store a unique token and only delete if it
matches, atomically (which requires Lua, because check-then-delete isn't atomic).

```python
# Better — but still not correct, see below
token = str(uuid4())
if redis.set("lock:job-42", token, nx=True, ex=30):
    try:
        do_work()
    finally:
        # Atomic compare-and-delete
        redis.eval("""
            if redis.call('get', KEYS[1]) == ARGV[1]
            then return redis.call('del', KEYS[1]) else return 0 end
        """, 1, "lock:job-42", token)
```

That's the *correct implementation of a broken idea.* Here's why.

---

## 🚨 The fundamental problem: a lock can't stop a paused process

This is the part that matters, and it's the thing most engineers don't know.

```
t=0    Client A acquires the lock, TTL 30 seconds.
t=1    Client A begins the work.
t=2    Client A's process is STOPPED — a long GC pause, CPU starvation,
       a VM being live-migrated, or the container being throttled.
t=35   The lock expires. Redis deletes it.
t=36   Client B acquires the lock legitimately and starts working.
t=40   Client A RESUMES. It has no idea any time passed.
       It finishes its work and writes to storage.

TWO CLIENTS WROTE. The lock was correctly implemented and did not help.
```

🚨 **A lock cannot pause a process that has already passed the check.** There is no mechanism by
which Redis can reach into client A and stop it. A stop-the-world GC pause of 30+ seconds is
unusual but entirely real, and a throttled container can be starved for far longer.

**This means: a distributed lock alone is never a correctness guarantee.**

### The fix: fencing tokens

Every lock acquisition returns a **monotonically increasing number**. Every write carries it. **The
protected resource rejects any write with a token lower than the highest it has seen.**

```
t=0    A acquires the lock → token 33
t=35   Lock expires
t=36   B acquires the lock → token 34
t=37   B writes with token 34 → storage records highest = 34 ✅
t=40   A resumes, writes with token 33 → storage REJECTS (33 < 34) ✅
```

🚨 **The critical requirement, and the most commonly missed part:** *the storage layer must enforce
the check.* If it accepts whatever it's given, the token is decorative. This is the same principle
as [epoch numbers in leader election](./04-leader-election.md).

**In practice** you often get fencing for free from something you already have:

| Mechanism | How it fences |
| --- | --- |
| Conditional write | `UPDATE ... WHERE version = 7` — a stale writer's version doesn't match |
| Unique constraint | The second insert simply fails |
| ZooKeeper `zxid` | Monotonic transaction ID, usable as a fence |
| etcd revision | Same idea |
| S3 conditional writes | `If-Match` on an ETag |

🎙️ *"I'd use a lock to avoid duplicate work, but I wouldn't rely on it for correctness — a GC pause
longer than the TTL means two holders. The actual guarantee comes from a conditional write with a
version check, which fences the stale writer."*

---

## Redlock and the debate

**Redlock** is Redis's algorithm for locking across N independent Redis instances: acquire from a
majority, with the acquisition timed to ensure enough TTL remains.

🚨 **Martin Kleppmann's critique** (2016) is one of the most-cited exchanges in distributed systems,
and knowing the shape of the argument is a real signal:

1. **If you need correctness**, Redlock doesn't provide it — the GC-pause problem above applies
   regardless of how many Redis instances you use, and only fencing tokens solve it. Redlock doesn't
   provide fencing tokens.
2. **Redlock depends on bounded clock drift** across instances, which isn't a safe assumption — a
   clock jump on one node can break the majority reasoning.
3. **If you only need efficiency** (avoiding duplicate work, not preventing corruption), a single
   Redis instance with a TTL is sufficient and Redlock's complexity buys nothing.

Antirez (Redis's creator) responded defending the algorithm under stated assumptions, and the
exchange is worth reading.

⚖️ **The practical takeaway, and the useful framing:**

> **Ask what the lock is for. If it's an optimization (don't do the work twice), a simple lock is
> fine and Redlock is overkill. If it's for correctness (must never happen twice), a lock alone is
> insufficient and you need fencing.**

---

## Making the lock less load-bearing

🚨 **The best distributed lock is the one you didn't need.** Every one of these is a better answer
than a better lock:

### 1. Idempotency

If running the operation twice is harmless, you don't need mutual exclusion.

```sql
INSERT INTO invoices (customer_id, period, amount)
VALUES (42, '2026-07', 150000)
ON CONFLICT (customer_id, period) DO NOTHING;
```

Two workers race; one inserts, the other no-ops. **No lock, no TTL, no fencing, no GC-pause problem.**
→ [Idempotency](./11-idempotency.md) ⭐

### 2. Partition the work

If each worker owns a disjoint set of keys, nothing is shared and no exclusion is needed.

```
❌ Ten workers competing for a lock on each job
✅ Worker N handles jobs where hash(job_id) % 10 == N
```
→ [Consistent Hashing](../02-building-blocks/14-consistent-hashing.md)

### 3. Use the database's own locking

If the work touches one database anyway, use its transactional facilities:

```sql
-- Atomically claim a job; other workers skip it without blocking
SELECT * FROM jobs WHERE status = 'pending'
ORDER BY created_at FOR UPDATE SKIP LOCKED LIMIT 1;
```

🚨 **`FOR UPDATE SKIP LOCKED` is excellent and underused.** It gives you a correct work queue with no
external lock service, and the lock is genuinely tied to the transaction — if the worker dies, the
transaction aborts and the row is released *by the database*, with no TTL guesswork.

Postgres advisory locks (`pg_advisory_lock`) are the other option, tied to a session.

### 4. Optimistic concurrency

Don't lock; detect. `UPDATE ... WHERE version = 7` fails if someone else changed it.
→ [Transactions](../03-data-and-storage/02-transactions.md)

### 5. Single-writer designs

Route all writes for a given entity through one owner — a Kafka partition consumer, a shard owner, an
actor. No two writers means no lock.

---

## If you genuinely need one

**Use a consensus-backed store**, not Redis, when correctness matters: etcd, ZooKeeper, or Consul.
They're built for this, they provide sessions with automatic cleanup, and their revision numbers give
you fencing tokens for free.
→ [Coordination Services](../02-building-blocks/18-coordination-services.md)

**Choose the TTL carefully.**

```
Too short → the lock expires mid-work → two holders
Too long  → a crashed holder blocks everyone for the full TTL
```

📐 There's no correct value. Set it to several times your p99 work duration, and **extend it via a
heartbeat** for long operations (a background thread renewing the lease every TTL/3). Note that a
heartbeat thread can itself be starved by the same GC pause — which is precisely why fencing is still
required.

**Always release in a `finally` block**, and always with the atomic compare-and-delete so you can't
release someone else's lock.

**Set an acquisition timeout.** Waiting indefinitely for a lock turns a lock-service problem into an
application-wide hang.

**Monitor lock wait time and contention.** A lock that's frequently contended is a scalability
bottleneck — it's a serial section, and
[Amdahl's law](../01-foundations/11-scalability.md#why-scaling-isnt-linear) applies.

---

## ⚖️ Trade-offs

| Approach | Gain | Cost |
| --- | --- | --- |
| Redis lock (`SET NX EX`) | Fast, simple, one line | Not safe for correctness; TTL guesswork |
| Redlock | Survives a Redis instance failure | Complex; still no fencing; disputed assumptions |
| etcd / ZooKeeper lock | Session-based cleanup; fencing tokens available | Slower; a consensus cluster to operate |
| `FOR UPDATE SKIP LOCKED` | Correct; no external service; released on abort | Only within one database; contention on the table |
| Fencing tokens | **Actual correctness** | The protected resource must enforce it |
| Idempotency instead | No lock at all; no failure modes | Requires a natural key or a design change |
| Partitioning instead | No coordination whatsoever | Requires partitionable work |

---

## In the real world

- **Kleppmann vs antirez on Redlock** is the most useful public discussion of this topic. The
  durable lesson is the efficiency/correctness distinction — asking *what the lock is for* changes
  which solution is appropriate.
- **Postgres `SKIP LOCKED`** underpins a whole generation of database-backed job queues (Que, Solid
  Queue, GoodJob, River). It's a good example of the right answer being "use what you already have."
- **Kubernetes leader election** uses Lease objects backed by etcd, with the resource version acting
  as a fence. Controllers renew their lease continuously and step down if renewal fails — which is
  the lease-plus-fencing pattern applied correctly.

---

## 🚨 Interview traps

- **Proposing a distributed lock for correctness** without mentioning fencing tokens. This is the
  standard follow-up: *"what if the lock holder pauses for longer than the TTL?"*
- **A non-atomic check-then-set** (`GET` then `SET` instead of `SET NX`).
- **A lock with no TTL** — a crashed holder blocks forever.
- **Releasing without a token check** — you can release someone else's lock.
- **Not considering idempotency or partitioning** as alternatives.
- **Using Redis for correctness-critical locks** when etcd or the database would be appropriate.
- **Forgetting that a lock is a serial section** and therefore a scalability limit.

---

## 🎙️ Soundbites

- *"A distributed lock can't stop a process that's already past the check. A GC pause longer than the
  TTL means the lock expires, someone else acquires it, and the original holder wakes up and writes
  anyway. So the lock is an optimization; the correctness has to come from a fencing token that
  storage enforces."*
- *"What's the lock for? If it's to avoid doing work twice, a Redis lock is fine. If two executions
  would corrupt data, a lock isn't enough — I'd use a conditional write with a version check."*
- *"I'd rather make the operation idempotent than lock it. An upsert on the natural key means two
  workers racing is harmless, with no TTL to tune and no failure mode."*
- *"For a job queue I'd use `SELECT ... FOR UPDATE SKIP LOCKED` in Postgres — correct, no external
  lock service, and the lock is released automatically if the worker's transaction aborts."*
- *"If correctness genuinely depends on the lock, it goes in etcd rather than Redis — sessions clean
  up automatically and the revision number gives us a fencing token."*

---

## 🛠️ Try it

**1. Demonstrate the GC-pause problem.** This is the exercise that makes the chapter stick:

```bash
# Terminal 1 — acquire a lock with a 10s TTL, then simulate a pause
python worker.py                # acquires lock, prints PID, then sleeps
kill -STOP <pid>                # freeze it — like a GC pause

# Terminal 2 — wait 11 seconds, then run a second worker
python worker.py                # acquires the lock legitimately, starts working

# Terminal 1
kill -CONT <pid>                # it resumes and writes, still believing it holds the lock
```

**Two writers. Correct lock implementation.** Then add a fencing token and a version check on the
target and watch the stale write get rejected.

**2. Break the naive implementation three ways.** Implement `GET`-then-`SET` and race two clients.
Implement it without a TTL and kill the holder. Implement release without a token check and have one
client release another's lock. Each takes two minutes and each is a real bug you'll now recognize.

**3. Build a job queue with `SKIP LOCKED`.** Ten concurrent workers against one jobs table. Confirm
no job is processed twice. Kill a worker mid-transaction and watch its job become available again
immediately — no TTL involved.

**4. Compare etcd and Redis.** Implement the same lock with both. Kill the holder and observe the
difference: Redis waits for the TTL; etcd's session expires and cleans up, and you get a revision
number you can fence with.

---

## Check yourself

<details>
<summary>1. Why can't a distributed lock guarantee mutual exclusion?</summary>

Because nothing can stop a process that has already acquired the lock and passed its check. If the
holder is paused — a stop-the-world GC pause, CPU starvation, container throttling, VM migration — for
longer than the lock's TTL, the lock expires, another client legitimately acquires it, and then the
original process resumes with no awareness that time passed and writes anyway. The lock service has
no mechanism to reach into the client and stop it. This is independent of the lock implementation:
Redis, etcd, and Redlock all have it. The only real fix is **fencing tokens**, where the protected
resource rejects writes carrying a stale token.
</details>

<details>
<summary>2. What is a fencing token and where must it be checked?</summary>

A monotonically increasing number issued with each lock acquisition, attached to every write the
holder makes. **The protected resource — the storage layer — must compare it against the highest
token it has seen and reject anything lower.** That's the critical part: if the resource accepts
whatever it's given, the token achieves nothing. In practice you often get fencing from mechanisms
you already have: a conditional update (`WHERE version = 7`), a unique constraint that makes the
second write fail, an object store's `If-Match` on an ETag, or ZooKeeper's `zxid` / etcd's revision
number.
</details>

<details>
<summary>3. What's the efficiency vs correctness distinction, and why does it change your answer?</summary>

If the lock exists for **efficiency** — avoiding duplicate work, saving compute, preventing redundant
API calls — then occasional double execution is merely wasteful, and a simple Redis lock with a TTL is
entirely adequate. If it exists for **correctness** — two executions would corrupt data, double-charge
a customer, or violate an invariant — then a lock alone is insufficient regardless of implementation,
because of the pause problem. You need fencing tokens enforced by the resource, or better, a design
that doesn't depend on exclusion at all (idempotency, partitioning, conditional writes). Asking
which one you're dealing with should be the first question.
</details>

<details>
<summary>4. Why is <code>SELECT ... FOR UPDATE SKIP LOCKED</code> often better than a Redis lock for a job queue?</summary>

Because the lock is tied to a database transaction rather than a timer. If the worker crashes or its
connection drops, the transaction aborts and the database releases the row *immediately* — no TTL to
guess, no window where a crashed worker blocks the job, and no risk of a lock expiring while work is
still in progress. `SKIP LOCKED` means other workers pass over claimed rows without blocking, so
concurrency is high. It also requires no additional service to run, monitor, or fail. The limitations:
it only works within one database, and heavy contention on the jobs table can become a bottleneck.
</details>

<details>
<summary>5. Give two ways to avoid needing a distributed lock at all.</summary>

**Idempotency:** design the operation so running it twice has the same effect as once — an upsert on
a natural key (`ON CONFLICT DO NOTHING`), an append-only ledger keyed by transaction ID, or a
conditional state transition. Two workers race, one wins, the other no-ops, and there's no lock, no
TTL, and no pause problem. **Partitioning:** assign each worker a disjoint subset of the work (worker
N handles keys where `hash(key) % N` matches, or each node owns specific shards) so no two workers
ever touch the same item and mutual exclusion is structural rather than enforced. Both eliminate a
failure mode rather than managing it, which is strictly more robust.
</details>

---

## Further reading

- [Resilience Patterns](./13-resilience-patterns.md) — next
- [Idempotency](./11-idempotency.md) ⭐
- [Coordination Services](../02-building-blocks/18-coordination-services.md)
- [Leader Election](./04-leader-election.md)
- Martin Kleppmann, ["How to do distributed locking"](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) — read this one
