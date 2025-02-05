# Graph Databases

> When the relationships *are* the data. A query that needs four self-joins in SQL is one traversal
> here — but that specialization comes at a real cost.

**Prerequisites:** [Relational Modeling](./04-relational-modeling.md), [Choosing a Database](./06-choosing-a-database.md)
**Time to read:** ~18 minutes

---

## The problem

A social network. "Find friends of my friends who live in Lahore and work in tech, whom I don't
already follow."

In SQL:

```sql
SELECT DISTINCT u2.*
FROM follows f1
JOIN follows f2  ON f2.follower_id = f1.followee_id
JOIN users u2    ON u2.id = f2.followee_id
LEFT JOIN follows f3 ON f3.follower_id = 1 AND f3.followee_id = u2.id
WHERE f1.follower_id = 1
  AND u2.city = 'Lahore' AND u2.industry = 'tech'
  AND f3.followee_id IS NULL;
```

Two hops. Already awkward. Now make it four hops ("people connected to me through up to four
degrees"), and the SQL becomes a recursive CTE whose intermediate result sets explode.

📐 **The arithmetic that kills it:** with an average of 200 connections per person,
```
1 hop  →        200
2 hops →     40,000
3 hops →  8,000,000
4 hops → 1,600,000,000 rows in the intermediate set
```

Each join is an index lookup over the *whole* `follows` table. **The cost grows with total data
size, not with the size of the local neighbourhood you're exploring.**

---

## Index-free adjacency: the actual difference

🚨 **This is the concept to know, and it's the reason graph databases exist.**

In a relational database, following a relationship means an **index lookup** — go to the B-tree,
search for the key, find the rows. O(log n) against the whole table, for every hop.

In a native graph database, each node stores **direct pointers to its neighbours**. Traversing an
edge is dereferencing a pointer — **O(1), independent of graph size.**

```
Relational:  follow relationship → index lookup in a table of 5 billion rows
Graph:       node → pointer → neighbour node    (like following a linked list)
```

📐 **The consequence:** a 4-hop traversal in a graph database costs the same whether your graph has 1
million nodes or 1 billion, because you only touch the nodes you actually visit. In SQL, every join
gets slower as the table grows.

**That's the entire value proposition.** Everything else about graph databases follows from it.

---

## The model

**Property graph** — the common model (Neo4j, Neptune, JanusGraph):

- **Nodes** have labels and properties: `(:Person {name: "Bilal", city: "Lahore"})`
- **Relationships** have a type, a direction, and properties:
  `-[:FOLLOWS {since: 2024}]->`

🚨 **Relationships being first-class citizens with their own properties** is the key modeling
difference. In SQL a relationship is a row in a junction table; here it's a traversable object.

**Cypher** (Neo4j's query language) makes the traversal visual — the syntax literally draws the
pattern:

```cypher
MATCH (me:Person {id: 1})-[:FOLLOWS]->(friend)-[:FOLLOWS]->(fof:Person)
WHERE fof.city = 'Lahore' AND fof.industry = 'tech'
  AND NOT (me)-[:FOLLOWS]->(fof)
  AND me <> fof
RETURN fof, count(*) AS mutual_friends
ORDER BY mutual_friends DESC
LIMIT 20;
```

Compare that to the SQL above. **The graph version reads like the question.** Variable-depth
traversal is a single character change:

```cypher
MATCH path = (a:Person {id: 1})-[:FOLLOWS*1..4]->(b:Person {id: 999})
RETURN path ORDER BY length(path) LIMIT 1;    -- shortest path, up to 4 hops
```

Writing that in SQL is a recursive CTE with cycle detection and manual depth limiting.

**RDF / triple stores** (`subject → predicate → object`, queried with SPARQL) are the other model —
used for knowledge graphs, semantic web, and ontologies. Less common in application development.

---

## When a graph database is genuinely right

**Use one when:**

| Use case | Why |
| --- | --- |
| **Social networks** | Friends-of-friends, mutual connections, degrees of separation |
| **Recommendations** | "People who bought X also bought Y" is a 2-hop traversal |
| **Fraud detection** | Fraud rings are *literally* graph patterns — shared devices, addresses, cards |
| **Knowledge graphs** | Entities and their relationships, with inference |
| **Network/IT topology** | Impact analysis: "what breaks if this router fails?" |
| **Permissions hierarchies** | "Can this user access this resource through any group or role chain?" |
| **Supply chain / dependency graphs** | Multi-level impact and provenance |
| **Identity resolution** | Merging records that share attributes transitively |

🚨 **The fraud detection case is the most compelling**, because it's a query that's essentially
impossible otherwise: *"find groups of accounts connected by shared devices, IPs, or payment
methods within 3 hops, where at least one is flagged."* In SQL that's a nightmare; in Cypher it's
five lines. And the pattern — a *ring* of connections — is a graph structure by definition.

**Don't use one when:**

- ❌ You mostly do simple record lookups and updates. Relational is faster and simpler.
- ❌ You need bulk aggregations across everything ("total revenue by month"). Graphs are bad at this.
- ❌ Your "relationships" are just foreign keys used for occasional 1-hop joins. SQL handles that fine.
- ❌ You need extreme write throughput.
- ❌ You need straightforward horizontal scaling (see below).

---

## The costs, honestly

⚖️ **Graph databases are a specialized tool, and the trade-offs are real.**

🚨 **Sharding is genuinely hard.** This is the biggest practical limitation. Partitioning a graph
means cutting edges, and every cut edge becomes a network hop during traversal. There's no
partitioning that avoids this — graphs resist it by nature (this is the NP-hard graph partitioning
problem). So most graph databases scale *up*, not *out*, and large graphs are a real operational
challenge.

**Compare to a relational database**, where sharding by user ID keeps most queries local. A social
graph has no such clean boundary — that's the point of a social graph.

**Other costs:**
- **Smaller ecosystem and talent pool.** Fewer engineers know Cypher or Gremlin.
- **Weaker analytical queries.** Aggregations across the whole graph are slow.
- **Another datastore to operate**, monitor, back up, and keep in sync with your source of truth.
- **Licensing** — Neo4j's clustering features are in the enterprise edition.

---

## The alternatives worth considering first

🚨 **Most "we need a graph database" cases don't.** Try these:

**1. Recursive CTEs in Postgres.** For modest depth and modest graph size, this works well:
```sql
WITH RECURSIVE reachable AS (
    SELECT followee_id, 1 AS depth FROM follows WHERE follower_id = 1
    UNION
    SELECT f.followee_id, r.depth + 1
    FROM follows f JOIN reachable r ON f.follower_id = r.followee_id
    WHERE r.depth < 3
)
SELECT * FROM reachable;
```
Fine for hierarchies, org charts, category trees, and shallow social queries.

**2. Apache AGE** — a Postgres extension adding graph queries with Cypher syntax. You get graph
querying without a second database, which is often the right compromise.

**3. Precomputed adjacency in a key-value store.** For social feeds, storing each user's follower
list in Redis and intersecting sets in the application is frequently faster than a graph traversal —
and this is what large social networks actually do at scale.

**4. Denormalize the traversal result.** If the query is "friends of friends" and it's run
constantly, precompute it. → [Caching](../02-building-blocks/05-caching.md)

**5. A graph processing framework** for one-off analytics (PageRank, community detection) — Spark
GraphX, NetworkX — rather than a graph *database*.

🎙️ *"I'd check whether a recursive CTE in Postgres handles this first. If traversals are the core
query and go beyond 3 hops at scale, a graph database earns its place — but for a 2-hop
'friends-of-friends' on a moderate dataset, adding a second datastore isn't justified."*

---

## How the big social networks actually do it

🚨 **A useful reality check:** Facebook does *not* run Neo4j.

**Facebook's TAO** is a purpose-built distributed store for their social graph, built on sharded
MySQL with a very large caching layer. It handles objects (nodes) and associations (edges) with
simple, well-defined operations — `assoc_get`, `assoc_count`, `assoc_range` — and no general
traversal. At their scale, the winning design was a *restricted* graph API that shards cleanly, not
a general-purpose graph database.

**Twitter's FlockDB** (now retired) was similar: a distributed store for adjacency lists, optimized
for set operations (intersection, difference) rather than deep traversal.

**The lesson worth taking:** at extreme scale, social graphs are usually served by **specialized
sharded key-value stores with adjacency lists**, because general graph traversal doesn't distribute.
Graph databases shine in the middle ground — complex traversals over graphs that fit on a few
machines, where query expressiveness matters more than raw scale.

🎙️ *"For a social feed at scale I'd use adjacency lists in a sharded key-value store rather than a
graph database — Facebook's TAO is essentially that. Graph databases are better for fraud detection
or knowledge graphs, where traversals are genuinely deep and the graph fits on fewer machines."*

That's a strong, non-obvious answer.

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Graph database | O(1) traversal per hop; expressive queries | Hard to shard; smaller ecosystem; weak aggregations |
| Recursive CTE in Postgres | No new system; SQL | Degrades with depth and graph size |
| Adjacency lists in a KV store | Shards cleanly; very fast for 1–2 hops | No deep traversal; application does the work |
| Precomputed traversals | Instant reads | Staleness; storage; recomputation cost |
| Apache AGE (Postgres extension) | Cypher without a second database | Less mature than Neo4j |

---

## In the real world

- **Fraud detection at banks and payment companies** is the strongest commercial use of graph
  databases. Fraud rings share devices, IP addresses, addresses, and payment instruments in patterns
  that are invisible row-by-row and obvious as a graph. Several major providers have published on
  this.
- **The Panama Papers investigation** used Neo4j to trace ownership chains through shell companies —
  a canonical example of a problem that is *inherently* a traversal and essentially unanswerable in
  SQL.
- **Neo4j's index-free adjacency** is the technical claim underpinning the category, and it's real —
  but it's also why the database resists sharding, since pointers only work within one machine's
  address space. The strength and the limitation are the same design decision.

---

## 🚨 Interview traps

- **Proposing a graph database for anything with a foreign key.** Relationships in SQL are fine for
  1-hop joins.
- **Not knowing why graphs are hard to shard.** It's the key limitation and a likely follow-up.
- **Assuming Facebook and Twitter use graph databases.** They use sharded key-value stores with
  adjacency lists.
- **Forgetting it's another datastore to sync.** How does it stay current with your source of truth?
  (Usually [CDC](./11-change-data-capture.md).)
- **Using a graph database for aggregations.** "Total revenue by region" is not a traversal.
- **Not mentioning recursive CTEs** as the cheaper first option.

---

## 🎙️ Soundbites

- *"Graph databases use index-free adjacency — each node points directly at its neighbours, so a hop
  is a pointer dereference rather than an index lookup. That's why traversal cost is independent of
  total graph size."*
- *"Four hops in SQL means four joins whose intermediate results explode combinatorially. In Cypher
  it's one pattern, and the cost scales with the neighbourhood we actually visit."*
- *"The limitation is sharding — partitioning a graph cuts edges, and every cut edge becomes a
  network hop. That's why graph databases scale up rather than out."*
- *"For a social feed I'd use adjacency lists in a sharded key-value store rather than a graph
  database — that's essentially what Facebook's TAO is. I'd reach for a graph database for fraud
  ring detection, where traversals are deep and the pattern *is* the query."*
- *"Before adding one, I'd try a recursive CTE in Postgres. For 2–3 hops on a moderate dataset it's
  usually fine, and it doesn't add a system to operate."*

---

## 🛠️ Try it

**1. Feel the difference.** Load a social graph (the SNAP datasets are free — try the Facebook or
Twitter ego networks) into both Postgres and Neo4j. Run:
- 1-hop: "my friends" — both are fast.
- 2-hop: "friends of friends" — Postgres is still OK.
- 4-hop: "people within 4 degrees" — Postgres will struggle or time out; Neo4j will not.

**Plot the times against hop count.** The two curves diverging is the whole chapter in one graph.

**2. Write the same query twice.** Take "shortest path between two users" and implement it as a
recursive CTE in Postgres and as `shortestPath()` in Cypher. Compare the code length and the
correctness edge cases (cycles!) you had to handle manually in SQL.

**3. Build a fraud ring detector.** Create accounts sharing devices and payment methods. Then in
Cypher:
```cypher
MATCH (a:Account)-[:USED_DEVICE]->(d:Device)<-[:USED_DEVICE]-(b:Account)
WHERE a <> b AND a.flagged = true
RETURN b, count(d) AS shared ORDER BY shared DESC;
```
Then try to express it in SQL. The difference in effort is the argument.

**4. Try Apache AGE** in Postgres — Cypher queries against a Postgres-backed graph. It's often the
best of both worlds for teams already on Postgres.

---

## Check yourself

<details>
<summary>1. What is index-free adjacency and why does it matter?</summary>

Each node stores direct physical pointers to its neighbouring nodes and relationships, so traversing
an edge is a pointer dereference — O(1) — rather than an index lookup. In a relational database,
following a relationship means searching a B-tree over the entire join table, which is O(log n) in
*total* table size, per hop. The consequence: a graph traversal's cost depends only on the size of
the neighbourhood you actually visit, not on how big the graph is overall, so a 4-hop query performs
the same on a 1-million-node graph and a 1-billion-node graph. That property is the entire reason
the category exists.
</details>

<details>
<summary>2. Why are graph databases hard to scale horizontally?</summary>

Because partitioning a graph means cutting edges, and every cut edge becomes a network round trip
during traversal — destroying the O(1)-per-hop advantage that justified the database in the first
place. Finding a partition that minimizes cut edges is the graph partitioning problem, which is
NP-hard, and real social or knowledge graphs have no natural boundaries anyway (that's what makes
them interesting). Index-free adjacency is fundamentally about pointers within one address space.
So graph databases predominantly scale up — bigger machines — rather than out, which caps the graph
size you can handle.
</details>

<details>
<summary>3. When is a recursive CTE in Postgres good enough?</summary>

For bounded-depth traversals over moderate graphs: org charts, category trees, comment threads,
folder hierarchies, bill-of-materials, and shallow social queries (1–3 hops) on datasets in the
millions rather than billions. It's a query, not a system — no new datastore, no synchronization, no
new language. It degrades when depth grows (intermediate result sets explode combinatorially), when
the graph is large enough that each join scans a huge table, or when queries need variable-depth
pathfinding with cycle detection, which is painful to express and easy to get wrong in SQL.
</details>

<details>
<summary>4. How do Facebook and Twitter actually store their social graphs?</summary>

Not with graph databases. Facebook built **TAO** — a distributed store for objects (nodes) and
associations (edges) on top of sharded MySQL with a very large cache layer, exposing a deliberately
*restricted* API (`assoc_get`, `assoc_count`, `assoc_range`) rather than general traversal. Twitter's
FlockDB was similar: distributed adjacency lists optimized for set operations like intersection.
The lesson is that at extreme scale, a restricted graph API that shards cleanly beats a general
traversal engine that doesn't. Graph databases are strongest in the middle ground — deep, expressive
traversals over graphs that fit on a small number of machines.
</details>

<details>
<summary>5. Give a use case where a graph database is clearly the right choice.</summary>

Fraud ring detection. The query is "find groups of accounts connected within 3 hops through shared
devices, IP addresses, payment instruments, or addresses, where at least one account is already
flagged." That's a pattern-matching problem over relationships — expressible in a few lines of
Cypher, and essentially unwritable in SQL (variable-depth traversal over multiple relationship types
with cycle handling). The connections *are* the signal: no individual row looks suspicious; the
*structure* is what identifies the ring. Similar cases: tracing ownership through shell companies,
permission resolution through nested group hierarchies, and impact analysis over network topology.
</details>

---

## Further reading

- [Analytics Storage](./09-analytics-storage.md) — next
- [Choosing a Database](./06-choosing-a-database.md)
- [Design a Recommendation System](../12-case-studies/33-recommendation-system.md)
- [Design a Fraud Detection System](../12-case-studies/32-fraud-detection.md)
- Facebook's [TAO paper](https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf)
