# Why Distributed Systems Are Hard: The 8 Fallacies

> Eight assumptions that are true on your laptop and false everywhere else. Nearly every distributed
> systems bug you will ever debug traces back to one of them.

**Prerequisites:** [Networking 101](../01-foundations/02-networking-basics.md), [Scalability](../01-foundations/11-scalability.md)
**Time to read:** ~20 minutes

---

## The problem

On one machine, a function call is:

- **Reliable** — it either runs or the process dies. There's no third outcome.
- **Instant** — nanoseconds.
- **Ordered** — statement 1 happens before statement 2.
- **Atomic** — you don't see half-updated memory (with a lock).
- **Honest about failure** — an exception tells you what happened.

Split that function across two machines and **every one of those properties disappears.** The call
might succeed but the response is lost. It might take 30 seconds. Two calls might arrive out of
order. A timeout tells you nothing about whether the work happened.

The **fallacies of distributed computing** (Peter Deutsch and colleagues at Sun, 1994) name the eight
assumptions engineers keep making anyway.

---

## 1. The network is reliable

**The assumption:** if I send it, it arrives.

**The reality:** packets are dropped, switches fail, cables are unplugged by cleaners, cloud
providers have partitions, and BGP misconfigurations blackhole traffic. At scale, some link is
failing right now.

**What it causes:**
```python
response = payment_service.charge(card, 100)   # ← what if this never returns?
db.mark_order_paid(order_id)                   # ← never reached
```
The charge succeeded. Your database says unpaid. The customer was charged and got nothing.

**What you do about it:**
- **Timeouts on every call.** No exceptions.
- **Retries with backoff and jitter** → [Retries & Timeouts](./14-retries-and-timeouts.md)
- 🚨 **Idempotency**, because retries are unavoidable → [Idempotency](./11-idempotency.md)
- **Circuit breakers** so a failing dependency doesn't consume you
  → [Resilience Patterns](./13-resilience-patterns.md)

🚨 **The deepest consequence:** a timeout is *ambiguous*. You cannot distinguish "the request never
arrived," "it arrived and is still running," and "it completed and the response was lost." **All
three look identical**, and this ambiguity is the root of most distributed systems difficulty.

---

## 2. Latency is zero

**The assumption:** a remote call is like a local call.

**The reality:** local function call ~1 ns; same-datacenter round trip ~500 µs (500,000× slower);
cross-continent ~150 ms (150,000,000× slower).
→ [Latency Numbers](../01-foundations/08-latency-numbers.md)

**What it causes:** chatty APIs, and the N+1 problem in distributed form.

📐 A loop calling a service 50 times:
```
Same datacenter:  50 × 0.5 ms  =  25 ms      (annoying)
Cross-region:     50 × 150 ms  = 7.5 s       (broken)
```

**What you do about it:**
- **Batch.** One call for 50 items, not 50 calls.
- **Parallelize** independent calls — `max()` instead of `sum()`.
- **Colocate** chatty services in the same region.
- **Cache** and **denormalize** so the call isn't needed.

🚨 This is why "we'll just call the other service" is a load-bearing design decision, not an
implementation detail. Every arrow on your diagram is a latency budget line item.

---

## 3. Bandwidth is infinite

**The assumption:** payload size doesn't matter.

**The reality:** 1 Gbps = 125 MB/s. Serving 2 MB responses caps one machine at ~62 requests/second —
with an idle CPU.

**What it causes:** APIs returning entire objects when the client needs three fields. Uploads
proxied through app servers. Chatty replication saturating inter-AZ links (which you also pay for
per gigabyte).

**What you do about it:** field selection / GraphQL, pagination, compression, and
[CDNs](../02-building-blocks/04-cdn.md) for large assets. Push blobs to
[object storage](../02-building-blocks/13-object-storage.md), never through your API tier.

---

## 4. The network is secure

**The assumption:** internal traffic is safe because it's "behind the firewall."

**The reality:** perimeter security fails. An attacker who compromises any one service, container, or
CI runner is now *inside*. Cloud misconfigurations expose internal endpoints. Insider threats exist.

**What it causes:** plaintext internal traffic, services that trust any caller, credentials in
environment variables and config files, databases with no authentication because "only our services
can reach it."

**What you do about it: zero trust.** Assume the network is hostile.
- **mTLS between services** → [Service Mesh](../05-architecture-patterns/08-service-mesh.md)
- **Authenticate every request**, including internal ones
  → [API Gateway](../02-building-blocks/03-api-gateway.md#authentication-the-highest-value-job)
- **Encrypt at rest and in transit** → [Encryption](../07-security/03-encryption.md)
- **Secrets in a manager**, not in config → [Secrets Management](../07-security/04-secrets-management.md)
- Least privilege, network policies, and short-lived credentials.

---

## 5. Topology doesn't change

**The assumption:** the servers I know about are the servers that exist.

**The reality:** autoscaling adds and removes instances constantly. Containers are rescheduled. IPs
change on every deploy. Kubernetes pods are ephemeral by design.

**What it causes:** hardcoded IPs, connection pools holding dead endpoints, DNS caching that outlives
a failover, load balancer configs listing machines that were terminated last week.

**What you do about it:**
- **Service discovery**, never hardcoded addresses
  → [Coordination Services](../02-building-blocks/18-coordination-services.md)
- **Health checks** and automatic removal
  → [Load Balancers](../02-building-blocks/01-load-balancers.md)
- **Short DNS TTLs**, and don't rely on DNS for fast failover
  → [DNS](../01-foundations/04-dns.md)
- **Graceful shutdown and connection draining** so instances leave cleanly.
- 🚨 Watch client-side DNS caching — the JVM's historic "cache forever" default has caused many
  "we failed over but traffic kept hitting the dead host" incidents.

---

## 6. There is one administrator

**The assumption:** someone understands the whole system.

**The reality:** twelve teams own pieces. A third party owns your payment gateway. Your cloud
provider owns the network. Nobody has the complete picture, and the person who wrote the critical
service left last year.

**What it causes:** changes that break downstream consumers nobody knew about. Incidents where four
teams debug in parallel without talking. Undocumented dependencies discovered during an outage.

**What you do about it:**
- **Service ownership** — every service has a named owner and an on-call rotation.
- **Contracts and versioning** → [API Versioning](../06-api-design/06-versioning.md)
- **Distributed tracing**, so you can follow a request across team boundaries
  → [Tracing](../08-observability/04-distributed-tracing.md)
- **Runbooks and blameless postmortems**
  → [Incident Response](../08-observability/05-incident-response.md)
- **Consumer-driven contract tests** so you learn at build time who depends on you.

---

## 7. Transport cost is zero

**The assumption:** moving data around is free.

**The reality:** serialization costs CPU (often the largest single consumer in a "simple" service).
Cross-AZ traffic is billed per gigabyte. Cross-region egress is expensive. Internet egress is
*very* expensive.

📐 A service doing 150 MB/s of internet egress: ~390 TB/month ≈ **$25,000/month in bandwidth alone**
— usually more than the compute.

**What you do about it:** binary protocols for internal high-volume paths
([protobuf/gRPC](../06-api-design/04-grpc.md)), compression, colocating chatty services in one AZ,
and CDNs (whose egress is cheaper than origin egress).

🎙️ Bringing up cross-AZ data transfer cost unprompted is a genuine senior signal — almost nobody
does.

---

## 8. The network is homogeneous

**The assumption:** everything speaks the same protocols and versions.

**The reality:** three programming languages, two protocol versions, a legacy SOAP service, a
partner's API from 2016, mobile clients running builds from two years ago that will never update.

**What it causes:** subtle serialization mismatches, timezone and encoding bugs, features that work
on one client and not another, and breaking changes that break customers you didn't know you had.

**What you do about it:** explicit schemas with compatibility rules
([serialization](../01-foundations/16-serialization.md)), a schema registry that rejects breaking
changes in CI, versioned APIs, and designing for the oldest client you still support.

---

## The two that got added later

**9. Failures are always detectable.** They aren't. A slow node and a dead node are
indistinguishable, and a GC pause looks exactly like a network partition to everyone else.
→ [Failure Modes](./02-failure-modes.md)

**10. Time is consistent across machines.** It isn't. Clocks drift, NTP corrects them backwards, and
"later timestamp" does not reliably mean "happened later."
→ [Time & Clocks](./03-time-and-clocks.md)

---

## The unifying insight

🚨 **Almost every fallacy reduces to one thing: partial failure.**

On one machine, an operation either succeeds or the whole process dies. In a distributed system,
**some parts succeed and others don't, and you often can't tell which.**

```
Service A calls B, which calls C.
C succeeds. B crashes before responding to A. A times out.

A doesn't know: did C run? Did B commit? Should I retry?
```

Every technique in Part 4 exists to make partial failure survivable:

| Technique | What it addresses |
| --- | --- |
| [Idempotency](./11-idempotency.md) | Retrying an ambiguous outcome is safe |
| [Timeouts & retries](./14-retries-and-timeouts.md) | Bounding the wait, recovering from loss |
| [Circuit breakers](./13-resilience-patterns.md) | Not inheriting a dependency's failure |
| [Sagas](./10-saga-pattern.md) | Undoing partially-completed work |
| [Consensus](./05-consensus.md) | Agreeing despite failures |
| [Quorums](./06-quorums.md) | Making progress with some nodes down |
| [Tracing](../08-observability/04-distributed-tracing.md) | Seeing what actually happened |

---

## 🚨 Interview traps

- **A design where a service calls another with no timeout.** The single most common cause of
  cascading outages.
- **Not addressing the ambiguous timeout.** "What if the payment call times out?" is a very common
  follow-up. The answer is idempotency keys and a status-check path.
- **Chatty inter-service calls** without noticing the latency multiplication.
- **Trusting internal traffic.** "It's on the private network" is not a security model.
- **Hardcoded addresses** or assuming stable topology.
- **Forgetting old clients exist**, especially mobile.
- **Never mentioning cost.** Cross-AZ and egress charges are real and large.

---

## 🎙️ Soundbites

- *"A timeout is ambiguous — we can't tell whether the request never arrived, is still running, or
  succeeded with a lost response. That's why this endpoint needs an idempotency key rather than a
  plain retry."*
- *"That's 50 sequential calls. In-region it's 25 milliseconds; if these services ever end up in
  different regions it's seven seconds. I'd batch them."*
- *"I'd treat the internal network as hostile — mTLS between services and authentication on every
  call, including internal ones. Perimeter security fails the moment any single service is
  compromised."*
- *"Instances come and go constantly, so service discovery rather than configured addresses, and
  graceful draining on shutdown so we don't route to something that's leaving."*
- *"Cross-AZ transfer is billed per gigabyte, so I'd keep these two chatty services in the same zone
  and accept slightly worse failure isolation — or batch the calls."*

---

## 🛠️ Try it

**1. Experience the ambiguous timeout.** Build service A calling service B. Have B write to a
database and *then* sleep 10 seconds before responding. Set A's timeout to 2 seconds. A times out;
the write happened. Now make A retry. Watch the double write. Then add an idempotency key and watch
it stop. **This single exercise teaches more than the rest of the chapter.**

**2. Break the network deliberately.** With `tc` on Linux (or Toxiproxy, which is easier):
```bash
sudo tc qdisc add dev eth0 root netem delay 200ms loss 5%
```
Run your app. Watch what fails, what retries, and what falls over. Most systems behave much worse
than their authors expect.

**3. Measure serialization cost.** Profile a service under load. Find what fraction of CPU is JSON
encoding and decoding. It's usually a surprise.

**4. Find your hardcoded assumptions.** Grep your codebase for IP addresses, hostnames, and calls
with no timeout parameter. Every one is a latent incident.

---

## Check yourself

<details>
<summary>1. Why is a timeout ambiguous, and what follows from that?</summary>

Because three completely different situations produce identical observations: the request never
reached the server; it reached the server and is still executing; or it completed successfully and
the *response* was lost. The caller cannot distinguish them. What follows is that you can't simply
"retry on timeout" for anything with side effects — you might duplicate a payment. You need either
idempotency (so retrying is provably safe), a status-check endpoint (ask whether the operation
happened), or an explicit reconciliation process. This ambiguity is the single most important
practical consequence of the network being unreliable.
</details>

<details>
<summary>2. Which fallacy explains why "it's on the internal network so it's safe" is wrong?</summary>

"The network is secure." Perimeter-based security assumes an inside and an outside, but an attacker
who compromises *any* component — a vulnerable service, a container image, a CI runner, a leaked
credential, an SSRF bug — is now inside and can reach everything that trusts the internal network.
Cloud misconfigurations regularly expose internal endpoints directly. The response is zero trust:
mutual TLS between services, authentication and authorization on every request including internal
ones, network policies restricting which services can talk to which, least-privilege credentials, and
encryption at rest and in transit.
</details>

<details>
<summary>3. How does the "latency is zero" fallacy show up in real designs?</summary>

As chatty APIs and distributed N+1 problems. Code that loops over 50 items calling a service for each
one looks harmless locally (microseconds per call) and costs 25 ms in the same datacenter — then 7.5
seconds if either service moves to another region. It also shows up as deep synchronous call chains,
where each service calls two more and the request's latency is the sum of everything below it. Fixes:
batch APIs, parallelize independent calls so latency is the max rather than the sum, colocate chatty
services, and cache or denormalize so the call isn't needed at all.
</details>

<details>
<summary>4. What is partial failure and why does it make distributed systems fundamentally harder?</summary>

On a single machine, an operation either completes or the process dies — there's no state where half
your code ran and you don't know about it. In a distributed system, some components succeed while
others fail, and the surviving components often cannot determine which. A request may have updated two
of three services; a message may have been processed but not acknowledged; a node may be dead or
merely slow. Every distributed technique — idempotency, sagas, consensus, quorums, circuit breakers,
tracing — exists to make partial failure either preventable, detectable, or recoverable. It's the
defining difficulty of the field.
</details>

<details>
<summary>5. Give a concrete design consequence of "topology doesn't change" being false.</summary>

You cannot configure service addresses statically. In an autoscaled or containerized environment,
instances are created and destroyed continuously and IPs are reused, so a hardcoded address will
eventually point at nothing — or, worse, at a different service. Consequences for your design:
service discovery (DNS-based, or a registry like Consul/etcd, or Kubernetes Services) rather than
config files; health checks with automatic removal from load balancer pools; graceful shutdown with
connection draining so departing instances finish in-flight work; short DNS TTLs and awareness of
client-side DNS caching (the JVM's historic infinite cache has caused many failover incidents); and
connection pools that detect and discard dead connections.
</details>

---

## Further reading

- [Failure Modes and Fault Tolerance](./02-failure-modes.md) — next
- [Idempotency](./11-idempotency.md) ⭐
- [Retries & Timeouts](./14-retries-and-timeouts.md)
- [Resilience Patterns](./13-resilience-patterns.md)
- Kleppmann, *DDIA*, Chapter 8 — "The Trouble with Distributed Systems"
