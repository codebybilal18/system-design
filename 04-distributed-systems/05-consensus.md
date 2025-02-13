# Consensus: Paxos, Raft, ZAB

> Getting a group of unreliable machines to agree on a single value. It sounds abstract; it's the
> foundation under every database primary, every distributed lock, and every configuration store you
> use.

**Prerequisites:** [Leader Election](./04-leader-election.md), [Failure Modes](./02-failure-modes.md)
**Time to read:** ~24 minutes

---

## The problem

Five nodes must agree on one thing — who is the leader, what the configuration is, what order these
writes happened in. And they must agree *despite*:

- Messages being lost, delayed, duplicated, or reordered.
- Nodes crashing and restarting at arbitrary moments.
- Network partitions splitting them into groups.
- No shared clock and no reliable way to detect failure.

🚨 **And the agreement must be permanent.** Once the group decides "X," no future sequence of events
may cause it to decide "Y." Not after a partition heals, not after a crashed node returns with stale
state, not ever.

That's the consensus problem, and it's the hardest fundamental problem in distributed systems.

---

## Why it's genuinely hard: the FLP result

**Fischer, Lynch, and Paterson (1985)** proved that in a fully asynchronous network — where messages
can be delayed arbitrarily and you cannot distinguish a slow node from a dead one — **no deterministic
algorithm can guarantee consensus if even one node may fail.**

🚨 **That's an impossibility proof, not an engineering gap.**

So how does anything work? Because real algorithms **relax one of the assumptions**:

- **Partial synchrony:** assume the network *eventually* behaves well for long enough. Raft and Paxos
  guarantee *safety* (never wrong) unconditionally, and *liveness* (eventually decides) only during
  periods of reasonable network behaviour.
- **Randomization:** use random timeouts to break symmetry. Raft's randomized election timeouts are
  exactly this — they make the pathological case arbitrarily unlikely rather than impossible.

🎙️ **The framing that shows understanding:** *"Consensus algorithms never sacrifice safety. They
sacrifice liveness — under a sufficiently bad network they may simply not make progress, but they
will never produce two conflicting decisions."*

---

## What consensus guarantees

Four properties:

| Property | Meaning |
| --- | --- |
| **Agreement** | No two nodes decide different values |
| **Validity** | The decided value was proposed by someone (not invented) |
| **Integrity** | Each node decides at most once |
| **Termination** | Every non-faulty node eventually decides (liveness — the one that's conditional) |

---

## Raft: the one to actually understand

Raft (2014) was explicitly designed to be *understandable*, after a decade of Paxos being notoriously
hard to implement correctly. It's what etcd, Consul, CockroachDB, TiKV, and modern Kafka (KRaft) use.

🚨 **In an interview, explain Raft. Mention Paxos exists.** Raft is what you'd actually deploy, and
you can describe it coherently in two minutes.

### The core idea: a replicated log

Every node holds an identical, ordered log of commands. If all nodes apply the same commands in the
same order to the same starting state, they end up in the same state.

```
Node A log: [set x=1] [set y=2] [del x] [set z=9]
Node B log: [set x=1] [set y=2] [del x] [set z=9]
Node C log: [set x=1] [set y=2] [del x] [set z=9]
                                          ↑ all identical, all in order
```

**So the consensus problem reduces to: agree on the contents and order of the log.**

### Three roles

- **Leader** — the only node that accepts client writes. Replicates them to followers.
- **Follower** — passive; accepts entries from the leader, votes in elections.
- **Candidate** — a follower that hasn't heard from a leader and is campaigning.

### Terms: the fencing mechanism

Time is divided into **terms**, each with at most one leader. Every message carries a term number.

🚨 **A node seeing a higher term immediately steps down and becomes a follower.** This is Raft's
built-in fencing — an old leader returning after a partition sees a newer term and demotes itself
automatically. It's the same idea as [fencing tokens](./04-leader-election.md), integrated into the
protocol.

### Leader election

```
1. Followers expect a heartbeat from the leader.
2. No heartbeat within the election timeout (randomized, e.g. 150–300 ms)?
   → become a candidate, increment the term, vote for yourself, request votes.
3. A node grants its vote if:
     - it hasn't already voted in this term, AND
     - the candidate's log is at least as up to date as its own    ← critical
4. Majority of votes → leader. Start sending heartbeats.
5. Split vote (nobody gets a majority)? Timeout, retry with new random timeouts.
```

🚨 **Two details that matter and are worth mentioning:**

**Randomized timeouts** prevent all followers from campaigning simultaneously, which would split the
vote repeatedly. This randomization is how Raft sidesteps the FLP symmetry problem.

**The log-completeness check** guarantees the elected leader has every committed entry. A node with a
stale log cannot win, because a majority of nodes have the committed entries and won't vote for
someone behind them. **This is why Raft never loses committed data.**

### Log replication

```
1. Client sends a command to the leader.
2. Leader appends it to its own log (uncommitted).
3. Leader sends AppendEntries to all followers.
4. Once a MAJORITY have written it to their logs → the entry is COMMITTED.
5. Leader applies it to its state machine and responds to the client.
6. Followers apply it once they learn the commit index (on the next heartbeat).
```

📐 **Note step 4: a majority, not everyone.** This is why the cluster tolerates minority failures and
why write latency is bounded by the *median* follower, not the slowest one — a slow or dead node
doesn't block commits.

**Safety under partition:** a leader on the minority side cannot reach a majority, so it cannot commit
anything. It accepts client requests and they simply never commit — the correct behaviour, though it
means clients time out. Meanwhile the majority side elects a new leader and proceeds.

### Extras worth knowing

**Log compaction / snapshots.** The log can't grow forever. Nodes periodically snapshot their state
machine and discard the prefix. A far-behind follower receives a snapshot instead of replaying
millions of entries.

**Membership changes.** Adding or removing nodes is genuinely subtle — a naive switch can briefly
create two disjoint majorities. Raft uses joint consensus (a transitional configuration requiring
majorities in *both* old and new sets) or single-node-at-a-time changes.

**Read consistency.** 🚨 A subtle trap: a leader might have been deposed without knowing yet, so
serving a read from its local state can return stale data. Solutions: route reads through the log
(correct, slow), confirm leadership with a heartbeat round before answering (**ReadIndex** — the
common choice), or use leader leases with clock assumptions.

---

## Paxos and ZAB, briefly

**Paxos** (Lamport, 1989) is the original and the theoretical foundation. It's correct, it's
influential, and it's notoriously difficult — the original paper was rejected, and Google engineers
famously reported that turning Paxos into working code required solving many problems the paper
doesn't address.

Basic Paxos agrees on *one* value; **Multi-Paxos** extends it to a log and adds a stable leader,
converging on something structurally similar to Raft. Used in Google Chubby and Spanner.

**ZAB** (ZooKeeper Atomic Broadcast) is ZooKeeper's protocol. Similar to Raft, but designed
specifically for primary-backup state machine replication with strong ordering guarantees.

🎙️ **The honest framing:** *"They're all solving the same problem with the same core mechanism —
a stable leader plus majority quorums. Raft is the one designed to be implementable, which is why
it's what modern systems use."*

---

## When you need consensus — and when you don't

**You need it for:**
- Leader election and cluster membership
- Distributed locks with correctness guarantees
- Configuration that must be identical everywhere
- Strongly consistent metadata (which shard lives where)
- Linearizable key-value storage (etcd, ZooKeeper)
- Atomic commit across partitions in a distributed database

**You don't need it for:**
- 🚨 **Application data at scale.** Consensus is *slow* — every write is a round trip to a majority.
- Anything tolerating eventual consistency (counters, feeds, caches, catalogues)
- Work that can be partitioned so nodes never need to agree
- Idempotent operations where duplicate execution is harmless

📐 **The performance reality:**

```
Local write:              ~1 ms
Consensus, same DC:       ~2–10 ms       (majority round trip)
Consensus, multi-region:  ~100–300 ms    (cross-region round trip)

Throughput: typically 1,000–10,000 writes/second for a whole cluster
```

🚨 **That last number is the important one.** A consensus cluster handles thousands of writes per
second, not hundreds of thousands. **This is why you store *metadata* in etcd, not application data.**

🎙️ *"I'd use etcd for cluster metadata and leader election, but application data goes in a store built
for throughput. Consensus caps us at a few thousand writes per second because every write needs a
majority round trip."*

---

## Designing with consensus

**Use 3 or 5 nodes.** Never even numbers ([why](./04-leader-election.md#1-quorum--only-a-majority-can-elect)).
Beyond 5, write latency grows with negligible availability gain.

**Spread across failure domains.** 5 nodes in one rack survives 2 node failures and zero rack
failures. Spread across availability zones.

🚨 **But mind the latency:** cross-AZ adds ~1–2 ms per round trip; cross-region adds 50–200 ms. A
consensus group spanning continents has terrible write latency. The usual answer is a consensus group
per region, with asynchronous replication between them.

**Never implement it yourself.** Use etcd, ZooKeeper, Consul, or a proven library (hashicorp/raft,
etcd/raft). Consensus implementations have subtle bugs that only appear under specific failure
interleavings — this is exactly what Jepsen testing exists to find, and it has found bugs in most
major implementations.

**Plan for unavailability.** A consensus cluster losing its majority stops accepting writes.
Deliberately. Your application must handle "the config store is unavailable" by using cached
last-known-good values rather than halting.
→ [Coordination Services](../02-building-blocks/18-coordination-services.md)

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Consensus | Provable agreement; no split brain; linearizability | ~1k–10k writes/s ceiling; a round trip per write; unavailable without a majority |
| 3 nodes | Lower latency, cheaper | Tolerates only 1 failure |
| 5 nodes | Tolerates 2 failures | More nodes to convince; higher write latency |
| Cross-region consensus | Survives a region loss | 100–300 ms per write |
| Leader-based reads | Fast | Stale if the leader was deposed — needs ReadIndex or leases |
| Avoiding consensus | Far higher throughput | Eventual consistency; conflicts to resolve |

---

## In the real world

- **etcd is the store behind every Kubernetes cluster** — every pod, service, and secret is a Raft
  consensus write. This is also why etcd performance and disk latency are the first things to check
  when a cluster misbehaves, and why etcd is the thing you back up.
- **Kafka's move from ZooKeeper to KRaft** replaced an external consensus dependency with an embedded
  Raft implementation, simplifying operations and improving metadata scalability. It's part of a broad
  trend toward embedding consensus rather than depending on a separate coordinator.
- **Jepsen** has found correctness bugs in a large number of distributed databases by testing exactly
  these guarantees under partition. Aphyr's reports are the best available evidence that consensus is
  hard to get right, and the strongest argument for using a proven implementation rather than writing
  your own.

---

## 🚨 Interview traps

- **Suggesting you'd implement consensus yourself.** Use etcd or a proven Raft library.
- **Using consensus for high-throughput application data.** It caps at thousands of writes/second.
- **Forgetting reads can be stale** even from a leader (the ReadIndex problem).
- **Even-numbered clusters**, or clusters larger than 5–7.
- **A consensus group spanning regions** without noting the 100–300 ms write latency.
- **Not knowing what FLP says.** "Consensus is impossible in an asynchronous network with one
  faulty process" — and real systems relax the asynchrony assumption.
- **No plan for majority loss.** The cluster *will* refuse writes; what does your app do?

---

## 🎙️ Soundbites

- *"Raft reduces consensus to agreeing on a replicated log: one leader appends entries, a majority
  must acknowledge before commit, and every message carries a term so a returning old leader demotes
  itself automatically."*
- *"A candidate only wins if its log is at least as up to date as the majority's — that's what
  guarantees the new leader has every committed entry, so we never lose acknowledged writes."*
- *"Consensus is a few thousand writes per second for the whole cluster, so etcd holds our metadata
  and leader election. Application data goes somewhere built for throughput."*
- *"Consensus algorithms never sacrifice safety — under a bad network they stop making progress
  rather than producing two conflicting decisions."*
- *"Five nodes across three AZs. Not across regions — a cross-region round trip on every write would
  put us at 200 milliseconds."*

---

## 🛠️ Try it

**1. Watch Raft in your browser.** The [Raft visualization](https://raft.github.io/) lets you kill
nodes, partition the network, and watch elections and log replication happen. **Ten minutes here is
worth more than reading the paper**, and it makes terms and log matching intuitive.

**2. Run a real cluster.** Three etcd nodes in Docker Compose:
```bash
etcdctl put /foo bar
etcdctl endpoint status --cluster -w table    # see who's leader
docker pause etcd2                             # still works — 2 of 3 is a majority
etcdctl put /foo baz                           # ✅
docker pause etcd3                             # now only 1 of 3
etcdctl put /foo qux                           # ❌ no quorum — writes refused
```
**That last failure is the CP choice made visible.** Then unpause and watch it recover.

**3. Force an election.** Identify the leader, kill it, and time how long until a new one is elected.
Then kill it repeatedly and watch terms increment.

**4. Measure the throughput ceiling.** Benchmark etcd writes (`etcdctl check perf`). Compare to
Postgres or Redis on the same hardware. The gap is the price of agreement, and knowing the number
makes the "metadata not application data" rule concrete.

---

## Check yourself

<details>
<summary>1. What does the FLP impossibility result say, and how do real systems work despite it?</summary>

In a fully asynchronous network — where message delays are unbounded, so you cannot distinguish a
slow node from a crashed one — no deterministic algorithm can guarantee consensus if even one node
may fail. It's a proof, not a limitation of current techniques. Real systems work by relaxing the
assumptions: they assume **partial synchrony** (the network eventually behaves reasonably for long
enough to complete a round) and use **randomized timeouts** to break symmetry. Crucially, they never
compromise **safety** — Raft will never produce two conflicting decisions — they compromise
**liveness**, meaning under a sufficiently bad network they may simply fail to make progress.
</details>

<details>
<summary>2. Why does Raft require a candidate's log to be at least as up to date as the voter's?</summary>

To guarantee that any elected leader already contains every committed entry, so committed data is
never lost. An entry is committed once a majority have it. Since a candidate needs votes from a
majority, and any two majorities overlap in at least one node, at least one voter holds every
committed entry — and that node will refuse to vote for a candidate whose log is behind. Therefore a
candidate with a stale log cannot assemble a majority. Without this check, a lagging node could win
an election and overwrite entries that were already acknowledged to clients.
</details>

<details>
<summary>3. Why is a consensus store the wrong place for application data?</summary>

Because every write requires a round trip to a majority of nodes before it can commit, capping
throughput at roughly 1,000–10,000 writes per second for the entire cluster — regardless of hardware
— and adding milliseconds of latency (hundreds if the cluster spans regions). Consensus stores are
also deliberately small (etcd recommends keeping the total dataset in the low gigabytes) because all
data must fit in memory and be replicated to every node. They're built for *agreement*, not
throughput. Use them for metadata — leader identity, cluster membership, configuration, shard
assignments — and put application data in a store designed for volume.
</details>

<details>
<summary>4. Can a Raft leader safely serve a read from its local state?</summary>

Not without extra care. A leader may have been deposed by a partition without knowing yet — the new
term was decided by the majority it can't reach — so its local state can be stale, and serving from
it breaks linearizability. Three solutions: route reads through the log as entries (correct but slow,
since every read becomes a consensus round); use **ReadIndex**, where the leader confirms it's still
leader with a heartbeat round to a majority before answering (the common approach — one round trip,
no log write); or use leader leases, which avoid the round trip but depend on bounded clock drift.
</details>

<details>
<summary>5. Your 5-node etcd cluster loses 3 nodes. What happens, and what should your application do?</summary>

The remaining 2 nodes cannot form a majority (3 of 5 required), so the cluster **stops accepting
writes entirely** and cannot elect a leader. Reads may still be served but potentially stale. This is
deliberate CP behaviour: refusing service rather than risking divergence. Your application must
degrade rather than halt — continue operating on its last-known-good cached configuration and service
registry, log and alert loudly, and refuse only the operations that genuinely require fresh consensus
(acquiring a new lock, changing leadership). A service discovery client that empties its endpoint list
when etcd is unreachable turns a coordination outage into a total outage, which is a far worse
failure mode.
</details>

---

## Further reading

- [Quorums](./06-quorums.md) — next
- [Leader Election](./04-leader-election.md)
- [Coordination Services](../02-building-blocks/18-coordination-services.md)
- [The Raft paper](https://raft.github.io/raft.pdf) — genuinely readable, unlike most systems papers
- [Raft visualization](https://raft.github.io/) — start here
- [Jepsen analyses](https://jepsen.io/analyses)
