# Bloom Filters & Probabilistic Data Structures

> Trade a small, bounded amount of accuracy for an enormous amount of memory. At scale, "roughly
> right in 12 KB" beats "exactly right in 4 GB" surprisingly often.

**Prerequisites:** [Caching](./05-caching.md), [Latency Numbers](../01-foundations/08-latency-numbers.md)
**Time to read:** ~20 minutes

---

## The problem

A web crawler has visited 10 billion URLs. Before fetching one, it must ask: *"have I seen this
before?"*

The exact answer requires a set containing all 10 billion URLs.

📐 At ~80 bytes per URL, that's **800 GB** of RAM. Distributed across machines, it means a network
call on every single check — for a system doing millions of checks per second. It's not affordable.

But look at what you actually need. You need to *avoid re-crawling*. If you occasionally skip a URL
you haven't seen because the structure was slightly wrong, you lose one page out of ten billion.
Nobody notices.

**A Bloom filter answers the same question in 12 GB — or, with a 1% error rate, in about 12 GB for
10 billion items versus 800 GB exact.** For a million items it's 1.2 MB versus 80 MB.

That trade — bounded error for enormous space savings — is what this whole family of structures is
about.

---

## Bloom filters

A bit array plus k hash functions.

**Adding an item:** hash it k times, set those k bits to 1.
**Checking an item:** hash it k times. If *any* of those bits is 0, the item is **definitely not**
present. If *all* are 1, it's **probably** present.

```
Bit array (m = 16 bits), k = 3 hash functions

add("apple")  → hashes to 2, 7, 11
[0,0,1,0,0,0,0,1,0,0,0,1,0,0,0,0]

add("banana") → hashes to 4, 7, 13
[0,0,1,0,1,0,0,1,0,0,0,1,0,1,0,0]
                ↑ position 7 shared — that's fine

check("apple")  → 2✓ 7✓ 11✓  → probably present ✅
check("cherry") → 3✗          → definitely absent ✅ (one zero is proof)
check("durian") → 2✓ 4✓ 13✓  → probably present ❌ FALSE POSITIVE
                   (never added, but its bits happen to be set by others)
```

🚨 **The asymmetry is the whole point:**
- **"Definitely not present"** — a guarantee. Zero false negatives, ever.
- **"Probably present"** — could be wrong.

So a Bloom filter is only useful when a false positive is *cheap* and a false negative would be
*expensive*. That's exactly the shape of a cache-miss check: a false positive costs you one
unnecessary database query; a false negative would cost you correctness.

### Sizing it

```
m = -(n × ln p) / (ln 2)²        bits needed
k = (m / n) × ln 2               optimal number of hash functions
```

📐 **The rule of thumb worth memorizing:** about **10 bits per item for a 1% false positive rate.**

| Items | 1% FP rate | 0.1% FP rate | Exact set |
| --- | --- | --- | --- |
| 1 million | 1.2 MB | 1.8 MB | ~80 MB |
| 100 million | 120 MB | 180 MB | ~8 GB |
| 10 billion | 12 GB | 18 GB | ~800 GB |

Note the shape: **the space is proportional to the item count and only logarithmically sensitive to
the error rate.** Going from 1% to 0.1% costs only 50% more memory. That's why these are so
effective.

### The limitations

❌ **You cannot delete.** Clearing bits would create false *negatives* for other items sharing those
bits. (Counting Bloom filters use counters instead of bits to allow deletion, at 4× the space.)
❌ **You cannot enumerate** what's in it.
❌ **You must size it in advance.** Exceeding the planned item count degrades the false positive rate
badly — at 2× capacity a "1%" filter might be at 10%. (Scalable Bloom filters chain multiple filters
to grow.)

---

## Where Bloom filters are actually used

This is what makes the concept stick — it's in systems you already use.

**1. Cache penetration defence.** Requests for keys that exist nowhere miss the cache *and* the
database. A Bloom filter of all valid keys rejects them before either.
→ [Caching](./05-caching.md#cache-penetration)

```python
if not bloom.might_contain(user_id):
    return None              # definitely doesn't exist — no DB query
return db.get(user_id)       # might exist — check for real
```

**2. LSM-tree storage engines.** 🚨 The most important real use. Cassandra, RocksDB, LevelDB, and
HBase keep a Bloom filter per SSTable. A read must check many SSTables; the filter says "this key is
definitely not in this file," so most files are skipped without any disk I/O.
→ [Storage Engines](../03-data-and-storage/01-storage-engines.md)

**3. Web crawlers.** The opening example — have I seen this URL?

**4. CDN caching decisions.** "Has this object been requested before?" — only cache on the second
request, so one-hit-wonders don't evict useful content.

**5. Chrome's malicious URL check** (historically). Ship a compact filter of known-bad URLs to every
browser; only if it says "probably bad" does the browser make a network call to verify. Privacy plus
speed.

**6. Databases avoiding pointless joins.** A Bloom filter on the join key skips rows that can't
possibly match.

🎙️ *"I'd put a Bloom filter in front of the cache. Requests for IDs that don't exist currently miss
the cache and hit the database — the filter rejects those in memory for about 12 MB, and a false
positive just means one unnecessary database lookup."*

---

## HyperLogLog: counting unique things

**The problem:** how many unique visitors did the site have today? Exact counting means storing every
visitor ID — 100 million IDs is ~1.6 GB per day, per dimension you want to count.

**HyperLogLog estimates cardinality in ~12 KB, with ~2% error.**

🧠 **The intuition** (which is genuinely elegant): hash each item and look at the number of leading
zeros in the hash. In random data, a hash starting with 10 zeros appears roughly once every 2¹⁰
items. So if the *maximum* leading-zero count you've seen is 10, you've probably seen about 1,024
distinct items. Averaging this estimate across many independent buckets (harmonic mean) tames the
variance.

📐 **12 KB for any cardinality**, from 100 to 100 billion. The size doesn't grow with the count.

```
redis> PFADD visitors:2026-07-22 user1 user2 user3
redis> PFCOUNT visitors:2026-07-22
(integer) 3
redis> PFMERGE visitors:week visitors:2026-07-22 visitors:2026-07-21 ...
```

🚨 **The killer feature is mergeability.** You can compute unique visitors per server independently
and merge the sketches to get the global unique count — which is *impossible* with simple counters
(you can't add up per-server unique counts, because visitors overlap). This makes distributed
cardinality counting practical.

**Use for:** unique visitors, unique search terms, distinct IPs, cardinality in analytics dashboards.
**Don't use for:** anything requiring an exact number — billing, compliance, or "you have exactly 47
followers."

---

## Count-Min Sketch: frequency estimation

**The problem:** which items are trending right now? Which keys are hot? Which IPs are attacking?

Exact counting means a counter per item — unbounded memory when the item space is unbounded (every
search query ever typed).

**Count-Min Sketch** is a 2D array of counters with a hash function per row. To increment, hash the
item once per row and increment that cell. To query, take the **minimum** across rows.

```
        col0  col1  col2  col3
row0 :   12    [5]    3     8      ← hash0("shoes") → col1 → 5
row1 :   [7]    2     9     4      ← hash1("shoes") → col0 → 7
row2 :    1     6    [5]    2      ← hash2("shoes") → col2 → 5

estimate("shoes") = min(5, 7, 5) = 5
```

Collisions only ever *inflate* a count, so taking the minimum gives the least-contaminated estimate.
**It never underestimates** — the true count is always ≤ the estimate.

**Use for:** heavy hitters (top-K), trending topics, per-key traffic in a rate limiter, hot key
detection. → [Hot Keys](../10-performance/04-hot-keys.md)

🚨 **It's biased toward overestimating**, and rare items suffer most (their counts get polluted by
frequent items). It's excellent for finding the *top* items, poor for accurately counting the tail.

---

## Other members of the family

| Structure | Answers | Memory | Note |
| --- | --- | --- | --- |
| **Bloom filter** | Membership | ~10 bits/item | No deletes; no false negatives |
| **Counting Bloom** | Membership + delete | ~40 bits/item | 4× the space for deletion |
| **Cuckoo filter** | Membership + delete | Similar to Bloom | Supports deletion, often better FP rate; more complex |
| **HyperLogLog** | Cardinality | ~12 KB fixed | Mergeable — the key property |
| **Count-Min Sketch** | Frequency | Fixed grid | Never underestimates |
| **t-digest / HDR histogram** | Percentiles | KBs | **Mergeable percentiles** — this is how monitoring computes fleet-wide p99 → [Performance Metrics](../01-foundations/10-performance-metrics.md) |
| **MinHash** | Set similarity | Fixed | Near-duplicate detection |

🚨 **The t-digest row is worth noting** — it's the answer to "why can't you average percentiles?"
Monitoring systems store mergeable sketches per host precisely so a correct fleet-wide p99 can be
computed. If you covered [percentiles](../01-foundations/10-performance-metrics.md) and wondered how
Prometheus actually does it, this is the answer.

---

## When to use these — and when not to

**Use when all of these hold:**
1. The exact answer is too expensive in memory or latency.
2. A bounded error rate is genuinely acceptable.
3. The error's *direction* is safe (false positives cheap, false negatives catastrophic — or vice
   versa).
4. The volume is large enough that the savings matter.

**Don't use when:**
- Exactness is required — money, compliance, user-visible counts that people will verify.
- The dataset is small. A Bloom filter for 10,000 items saves you 800 KB. Just use a hash set.
- 🚨 **The error direction is wrong for your use case.** A Bloom filter guarding "is this user
  authorized?" would grant access to unauthorized users via false positives. **Catastrophic.**

That third point is the one to be careful about, and it's a good interview discriminator: *why* is a
false positive acceptable here, specifically?

---

## ⚖️ Trade-offs

| | Gain | Cost |
| --- | --- | --- |
| Bloom filter | 50–100× less memory than an exact set | False positives; no deletion; no enumeration; fixed sizing |
| HyperLogLog | Constant 12 KB for any cardinality; mergeable | ~2% error; can't list the items |
| Count-Min Sketch | Bounded memory for unbounded key space | Overestimates, worst for rare items |
| Exact structures | Correct | Memory proportional to data; often infeasible at scale |

---

## In the real world

- **Cassandra and RocksDB** keep a Bloom filter per SSTable. Without them, a point read would need to
  check every SSTable on disk; with them, most files are eliminated in memory. It's the difference
  between an LSM-tree being usable and unusable for reads.
- **Google BigQuery and Presto** use HyperLogLog for `APPROX_COUNT_DISTINCT`. On a billion-row table,
  exact distinct counting requires a shuffle and gigabytes of state; the approximation returns in
  seconds. The 2% error is irrelevant for a dashboard.
- **Redis ships HyperLogLog natively** (`PFADD`/`PFCOUNT`/`PFMERGE`) precisely because unique-visitor
  counting is such a universal need — and the `PFMERGE` operation is what makes per-shard counting
  work.
- **Akamai and other CDNs** use "cache on second hit" driven by a Bloom filter, so the enormous
  long tail of one-hit-wonder URLs doesn't evict genuinely popular content.

---

## 🚨 Interview traps

- **Getting the asymmetry backwards.** Bloom filters have false *positives*, never false negatives.
  Say it precisely.
- **Using one where the error direction is unsafe** — authorization, payments, uniqueness
  enforcement.
- **Not sizing it.** "We'll use a Bloom filter" invites "how big, for what false positive rate?" The
  answer is ~10 bits per item for 1%.
- **Forgetting you can't delete.** If items are removed from the set, a plain Bloom filter goes
  stale — you need a counting filter, a cuckoo filter, or periodic rebuilds.
- **Missing the chance to mention them.** In crawler, cache, and LSM-tree discussions, bringing up
  Bloom filters unprompted is an easy depth signal.
- **Overusing them.** For 10,000 items, a normal set is simpler and exact.

---

## 🎙️ Soundbites

- *"A Bloom filter in front of the database stops cache penetration — requests for IDs that don't
  exist get rejected in memory. Around 12 MB for 10 million keys at a 1% false positive rate, and a
  false positive just costs us one unnecessary lookup."*
- *"Exact unique-visitor counting would mean storing every visitor ID. HyperLogLog gives us 2%
  accuracy in 12 KB, and crucially it's mergeable, so we can count per shard and combine."*
- *"Count-Min Sketch to detect hot keys — bounded memory regardless of how many distinct keys we see,
  and it never underestimates, so we won't miss a genuinely hot key."*
- *"I'd want a false positive to be cheap here — it costs one extra database read. A false negative
  would mean skipping real data, and Bloom filters guarantee those can't happen."*

---

## 🛠️ Try it

**1. Build a Bloom filter.** Thirty lines, and it makes the concept permanent:

```python
import hashlib, math

class BloomFilter:
    def __init__(self, n, p=0.01):
        self.m = int(-(n * math.log(p)) / (math.log(2) ** 2))
        self.k = max(1, int((self.m / n) * math.log(2)))
        self.bits = bytearray((self.m + 7) // 8)

    def _positions(self, item):
        h = hashlib.sha256(item.encode()).digest()
        h1, h2 = int.from_bytes(h[:8], 'big'), int.from_bytes(h[8:16], 'big')
        return [(h1 + i * h2) % self.m for i in range(self.k)]   # double hashing

    def add(self, item):
        for pos in self._positions(item):
            self.bits[pos // 8] |= 1 << (pos % 8)

    def might_contain(self, item):
        return all(self.bits[p // 8] & (1 << (p % 8)) for p in self._positions(item))

bf = BloomFilter(n=100_000, p=0.01)
for i in range(100_000):
    bf.add(f"user:{i}")

# Measure the actual false positive rate
fps = sum(bf.might_contain(f"absent:{i}") for i in range(100_000))
print(f"false positive rate: {fps / 100_000:.2%}")   # ≈ 1%
print(f"memory: {len(bf.bits) / 1024:.0f} KB vs ~{100_000 * 80 / 1024 / 1024:.0f} MB exact")
```

**2. Watch it degrade.** Size the filter for 100,000 items, then insert 500,000. Measure the false
positive rate again. It'll be dramatically worse — that's why sizing matters.

**3. Try HyperLogLog in Redis.** Add 10 million items and compare `PFCOUNT` to the true count and to
`MEMORY USAGE` of a real set with the same items. The memory ratio is startling.

**4. Use it for real.** Add a Bloom filter in front of a cache and generate traffic for
non-existent keys. Measure database QPS with and without it.

---

## Check yourself

<details>
<summary>1. Can a Bloom filter produce a false negative? Why does the answer matter?</summary>

No, never. Adding an item sets specific bits to 1, and bits are never cleared, so a previously-added
item will always have all its bits set and will always return "probably present." False *positives*
happen when a never-added item's bits happen to all be set by other items. This asymmetry is what
makes the structure usable: "definitely not present" is a hard guarantee you can build on, so you
can safely skip expensive work when the filter says no. It also means the structure is only
appropriate when a false positive is cheap.
</details>

<details>
<summary>2. Roughly how much memory for a Bloom filter over 100 million items at 1% false positives?</summary>

About 10 bits per item at 1%, so 100 million × 10 bits = 1 billion bits ≈ **120 MB**. An exact set of
100 million ~80-byte strings would be ~8 GB, plus hash table overhead. That's roughly a 70× saving.
Tightening to 0.1% costs about 15 bits per item (~180 MB) — note that a 10× better error rate costs
only 50% more memory, which is why these structures scale so well.
</details>

<details>
<summary>3. Why can't you delete from a Bloom filter?</summary>

Because bits are shared between items. Clearing the bits for one item may clear bits that another
added item also relies on — and that item would then return "definitely not present," a false
*negative*, which breaks the structure's one hard guarantee. Solutions: a **counting Bloom filter**
(each slot is a small counter, incremented on add and decremented on delete) at ~4× the memory, or a
**cuckoo filter**, which supports deletion natively and often has a better false positive rate per
bit. Or simply rebuild the filter periodically.
</details>

<details>
<summary>4. What makes HyperLogLog especially useful in distributed systems?</summary>

Mergeability. Each node maintains its own sketch of the items it saw, and the sketches can be merged
to give the cardinality of the *union* — which is exactly what you need for global unique counts.
Plain counters can't do this: you cannot add per-server unique-visitor counts, because the same
visitor may have hit several servers, and you have no way to correct for the overlap without the
underlying identities. HyperLogLog solves that in 12 KB per sketch, regardless of cardinality. The
same property (mergeability) is why t-digest is used for distributed percentiles.
</details>

<details>
<summary>5. Give an example where using a Bloom filter would be dangerous.</summary>

Any case where a false positive causes an incorrect *permissive* decision. Checking "is this user in
the authorized set?" — a false positive grants access to someone who shouldn't have it. Checking "has
this coupon already been redeemed?" is fine (false positive = wrongly rejects a valid coupon,
annoying but safe), while checking "is this coupon valid?" is not. Similarly, enforcing uniqueness
("is this username taken?") with a Bloom filter alone means occasionally rejecting available names —
acceptable — but using it to conclude a name is *free* would allow duplicates. Always ask: which
direction does the error go, and what does a wrong answer in that direction cost?
</details>

---

## Further reading

- [Coordination Services](./18-coordination-services.md) — next
- [Storage Engines](../03-data-and-storage/01-storage-engines.md) — Bloom filters in LSM-trees
- [Design a Web Crawler](../12-case-studies/05-web-crawler.md)
- [Hot Keys](../10-performance/04-hot-keys.md)
