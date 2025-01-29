# Rate Limiting

> Capping how fast clients can hit you. It's how you survive abuse, protect downstream systems, and
> keep one customer from starving everyone else.

**Prerequisites:** [HTTP & TLS](../01-foundations/05-http-https-tls.md), [Caching](./05-caching.md)
**Time to read:** ~24 minutes

---

## The problem

Your API is public. Then one of these happens:

- A bug in someone's retry loop sends 50,000 requests/second.
- A scraper decides to download your entire catalogue in an hour.
- One enterprise customer's batch job consumes all your capacity, and everyone else times out.
- A credential-stuffing attack tries 10,000 passwords a minute.
- A downstream service you call charges per request, and someone just cost you $8,000.

Without limits, the loudest client determines everyone's experience. Rate limiting turns "the system
falls over" into "that one client gets 429s."

**It's not only about attacks.** Rate limiting is fundamentally about **fairness and capacity
protection** — a much better framing in an interview than "to stop hackers."

---

## The algorithms

Five of them, and the differences genuinely matter.

### 1. Fixed window counter

Count requests per fixed time window.

```python
key = f"rate:{user_id}:{int(time.time() // 60)}"   # per-minute bucket
count = redis.incr(key)
if count == 1:
    redis.expire(key, 60)
if count > LIMIT:
    return 429
```

✅ Trivially simple, memory-efficient (one counter per user), fast.

❌ 🚨 **The boundary burst problem** — and this is the classic interview question:

```
Limit: 100 requests/minute

10:00:59  →  100 requests   (window 10:00 — allowed)
10:01:00  →  100 requests   (window 10:01 — allowed)
─────────────────────────────
200 requests in 2 seconds, with a "100/minute" limit.
```

You can get **2× your intended rate** across a window boundary. Fine for coarse quotas; bad when the
limit exists to protect a fragile downstream.

### 2. Sliding window log

Store a timestamp for every request; count those within the last N seconds.

```python
now = time.time()
key = f"rate:{user_id}"
pipe = redis.pipeline()
pipe.zremrangebyscore(key, 0, now - WINDOW)   # drop expired entries
pipe.zadd(key, {str(uuid4()): now})
pipe.zcard(key)                                # how many remain
pipe.expire(key, WINDOW)
_, _, count, _ = pipe.execute()
if count > LIMIT:
    return 429
```

✅ **Perfectly accurate.** No boundary problem at all.

❌ **Memory-expensive.** You store one entry per request. A limit of 10,000/hour means up to 10,000
timestamps per user in memory. At a million users, that's not viable.

**Use for:** low limits where precision matters — login attempts, password resets, expensive
operations.

### 3. Sliding window counter — the practical default

Approximate the sliding window using the current and previous fixed windows, weighted:

```
count = current_window_count
      + previous_window_count × (fraction of the previous window still in view)
```

```python
# 30 seconds into the current minute
# previous window had 80 requests, current has 40
estimated = 40 + 80 × 0.5 = 80
```

✅ **Nearly as accurate as the log, with the memory of a fixed window** (two counters per user).
✅ Smooths out the boundary burst.
❌ Slightly approximate — it assumes requests in the previous window were uniformly distributed.

🎙️ **This is usually the right answer in an interview:** *"I'd use a sliding window counter — it
avoids the fixed-window boundary burst without storing a timestamp per request."*

### 4. Token bucket — the one that allows bursts

A bucket holds tokens. Tokens refill at a constant rate. Each request consumes one. Empty bucket →
rejected.

```python
def allow(user_id, cost=1):
    now = time.time()
    tokens, last = redis.hmget(key, "tokens", "ts")
    tokens = float(tokens or CAPACITY)
    last = float(last or now)

    tokens = min(CAPACITY, tokens + (now - last) * REFILL_RATE)   # refill
    if tokens < cost:
        return False
    redis.hset(key, mapping={"tokens": tokens - cost, "ts": now})
    return True
```

🧠 **Mental model:** a bucket under a slow tap. It fills at a steady rate up to a maximum. You can
scoop out a full bucket at once (a burst), but then you must wait for it to refill.

✅ **Allows bursts while enforcing a long-run average.** This matches real usage: a client that's been
idle for ten minutes has "saved up" credit and can legitimately make a batch of requests.
✅ Memory-efficient — two values per user.
✅ **Supports weighted costs.** An expensive endpoint can cost 10 tokens; a cheap one, 1. This is how
you rate limit fairly across heterogeneous operations, and it's a nice detail to mention.

**This is what most production API rate limiters actually use** — Stripe, GitHub, AWS.

### 5. Leaky bucket

Requests enter a queue and are processed at a fixed rate. Overflow is dropped.

✅ **Perfectly smooth output rate** — the downstream sees a constant load, never a spike.
❌ No bursts allowed, and queuing adds latency.

**Use when protecting something that genuinely cannot handle bursts** — a legacy system, a
third-party API with a hard rate limit, or a payment processor.

⚖️ **Token bucket vs leaky bucket in one line:** token bucket smooths the *average* and permits
bursts; leaky bucket smooths the *instantaneous rate* and forbids them.

### The comparison

| Algorithm | Memory/user | Accuracy | Bursts | Use when |
| --- | --- | --- | --- | --- |
| Fixed window | 1 counter | Poor (2× at boundary) | Accidental | Coarse quotas, simplicity matters |
| Sliding log | N timestamps | Perfect | No | Low limits, high precision (logins) |
| **Sliding counter** | 2 counters | Very good | No | **General-purpose default** |
| **Token bucket** | 2 values | Good | **Yes, controlled** | **Public APIs** |
| Leaky bucket | Queue | Good | No | Protecting fragile downstreams |

---

## What to limit by

The dimension matters as much as the algorithm.

| Key | Good for | Weakness |
| --- | --- | --- |
| **API key / user ID** | Authenticated APIs — **the best option** | Requires authentication |
| **IP address** | Unauthenticated endpoints | 🚨 NAT/CGNAT means a whole university or country shares one IP. Attackers rotate IPs cheaply. |
| **IP + endpoint** | Login endpoints | Same NAT problem |
| **Session / device ID** | Web apps | Clients can discard them |
| **Global** | Protecting a specific downstream | Doesn't isolate abusers |

🚨 **The IP problem is worth raising.** Rate limiting logins by IP alone means one office's shared IP
gets locked out by one careless user, while an attacker with a botnet or a rotating proxy pool is
barely inconvenienced. **Layer the limits:** per-account (5 failed logins), per-IP (100/hour), and
global (to detect a distributed attack), and require CAPTCHA or step-up auth rather than only
blocking.

**Layered limits are the general answer:**

```
Per user:      1,000 requests/hour
Per user per endpoint: 10 password-resets/hour
Per IP:        5,000 requests/hour
Global:        100,000 requests/second (capacity protection)
```

---

## Distributed rate limiting

You have 50 API servers. A user is limited to 100 requests/minute. Each server sees only its own
traffic.

**Option A — local counters.** Each server allows 100/50 = 2 per minute.
❌ Broken: load balancers don't distribute perfectly, so a user routed to one server hits the limit
while capacity sits unused elsewhere.

**Option B — centralized store (Redis).** All servers increment the same counter.
✅ Accurate. ❌ A network round trip (~0.5 ms) on every request, and Redis becomes a critical
dependency.

**Option C — local counters with async sync.** Count locally, share totals every few hundred
milliseconds.
✅ No latency cost. ❌ Approximate — a client can briefly exceed the limit during the sync window.

**In practice:** Redis with atomic operations is the standard answer. Use a Lua script so the
check-and-increment is atomic:

```lua
-- Without this, two servers can both read "99", both allow, and you're at 101.
local current = redis.call('INCR', KEYS[1])
if current == 1 then redis.call('EXPIRE', KEYS[1], ARGV[2]) end
if current > tonumber(ARGV[1]) then return 0 end
return 1
```

🚨 **The read-then-write race is a real bug.** `GET` then `INCR` as separate commands allows two
concurrent requests to both see 99 and both proceed. Use `INCR` (which is atomic and returns the new
value) or a Lua script.

🎙️ *"I'd use Redis with a Lua script so the check and increment are atomic — otherwise concurrent
requests across servers can both pass the check. It's a 0.5 ms round trip, which is acceptable at
the gateway."*

**And: what happens if Redis is down?** ⚖️ **Fail open or fail closed?**
- **Fail open** (allow the request): you stay available, but you're unprotected during the outage.
- **Fail closed** (reject): you're protected, but a Redis outage becomes a total outage.

For most public APIs, **fail open with a conservative local fallback limit** is right — a rate
limiter should not be able to take down your service. For security-critical limits (login attempts),
fail closed. Being asked this is common; having a considered answer is what matters.

---

## Where to put it

```mermaid
flowchart LR
    C[Client] --> E[CDN / Edge<br/>volumetric DDoS]
    E --> G[API Gateway<br/>per-key quotas]
    G --> S[Service<br/>per-operation limits]
    S --> D[(Downstream<br/>client-side limiting)]
```

- **Edge/CDN** — absorbs volumetric attacks before they reach your infrastructure. Cheapest place to
  reject.
- **API gateway** — the standard location for per-customer quotas.
  → [API Gateway](./03-api-gateway.md)
- **Service level** — fine-grained limits that need business context ("free tier gets 10 reports/day").
- **Client-side** — limit your *own* calls to third-party APIs so you never get throttled by them.

🚨 **Reject as early and as cheaply as possible.** A rate limiter that rejects after your service has
authenticated the user, queried the database, and started rendering has already spent the resources
it was meant to save.

---

## Responding correctly

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1735689600
Content-Type: application/json

{"error": "rate_limit_exceeded",
 "message": "Rate limit exceeded. Retry after 30 seconds.",
 "retry_after": 30}
```

🚨 **`Retry-After` is not optional.** Without it, clients retry immediately, which makes the overload
worse — you've built a rate limiter that amplifies the problem it's solving.

**Expose the limit headers proactively** (`X-RateLimit-Remaining`) so well-behaved clients can
self-throttle *before* being rejected. GitHub does this, and it meaningfully reduces the number of
clients that hit the wall.

**429 vs 503:** 429 means "you specifically are sending too much." 503 means "the service is
overloaded in general." Different causes, different client behaviour, different alerting. Don't
conflate them.

---

## Rate limiting vs load shedding vs throttling

Related, distinct, and worth distinguishing precisely:

- **Rate limiting** — a *policy* per client. "You get 1,000/hour." Applied regardless of system load.
- **Throttling** — slowing responses rather than rejecting them. Adds latency instead of errors.
- **Load shedding** — an *emergency* response to actual overload. When CPU hits 90%, drop the lowest-
  priority requests to keep the rest healthy. Applied regardless of who the client is.

🎙️ **You want both rate limiting and load shedding.** Rate limiting handles fairness and abuse; load
shedding handles the case where *legitimate* aggregate traffic exceeds capacity. Saying this
distinguishes you — most candidates conflate them.

**Priority-based shedding** is a good detail: under load, drop analytics and prefetch requests before
dropping checkout requests. Not all traffic is equally valuable.

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Fixed window | Simplest, cheapest | 2× burst at boundaries |
| Sliding log | Perfect accuracy | Memory proportional to request count |
| Token bucket | Allows legitimate bursts | Slightly more state; burst can hit downstream |
| Centralized (Redis) | Accurate across the fleet | Round trip per request; Redis becomes critical |
| Local counters | Zero latency | Inaccurate, unfair distribution |
| Fail open | Rate limiter can't cause an outage | Unprotected during a Redis outage |
| Limit by IP | Works unauthenticated | NAT punishes innocents; attackers rotate IPs |

---

## In the real world

- **Stripe** uses token buckets and publishes its approach, including limiting by *cost* rather than
  request count — expensive operations consume more budget. They also distinguish rate limits from
  concurrency limits (how many requests you may have *in flight*), which is a genuinely useful second
  dimension for protecting a backend.
- **GitHub's API** exposes `X-RateLimit-*` headers on every response and doesn't count `304 Not
  Modified` against your limit — a direct incentive for clients to use conditional requests.
  → [HTTP](../01-foundations/05-http-https-tls.md)
- **Cloudflare** does rate limiting at the edge across its anycast network, which means volumetric
  attacks are absorbed distributed across hundreds of PoPs rather than concentrated on one origin.

---

## 🚨 Interview traps

- **Not knowing the fixed-window boundary problem.** It's the most likely follow-up question here.
- **Forgetting `Retry-After`.** Without it, clients retry immediately and amplify the overload.
- **Limiting by IP only.** Raise the NAT and IP-rotation problems.
- **Ignoring the distributed case.** With 50 servers, where does the counter live?
- **Not handling the race condition.** `GET` then `SET` isn't atomic.
- **No answer for "what if Redis is down?"** Fail open or closed — pick and justify.
- **Conflating rate limiting with load shedding.** Different problems, both needed.

---

## 🎙️ Soundbites

- *"Token bucket for the public API — it enforces a long-run average while allowing legitimate
  bursts, which matches how clients actually behave."*
- *"Fixed windows let a client do double the limit across a boundary, so I'd use a sliding window
  counter — nearly as accurate as a log, with two counters instead of thousands of timestamps."*
- *"Counters live in Redis with a Lua script so check-and-increment is atomic. If Redis is
  unavailable I'd fail open with a conservative local limit — the rate limiter shouldn't be able to
  take down the API."*
- *"I'd layer limits: per account, per IP, and global. IP alone punishes everyone behind a corporate
  NAT and barely inconveniences an attacker with a proxy pool."*
- *"Rate limiting handles fairness; load shedding handles genuine overload. Under pressure I'd drop
  analytics and prefetch requests before anything on the checkout path."*

---

## 🛠️ Try it

**1. Build all four in Redis.** Implement fixed window, sliding log, sliding counter, and token
bucket against a local Redis. Then hammer each with a script sending 200 requests in 2 seconds
across a window boundary and record how many each allowed. **The fixed window will let through ~2×
the limit** — seeing that number yourself makes the interview answer stick.

**2. Prove the race condition.** Implement `GET` → check → `INCR` as three separate commands. Run 100
concurrent requests against a limit of 50. Count how many got through. It'll be more than 50. Then
convert to a Lua script and watch it become exactly 50.

**3. Feel the token bucket.** Set capacity 10, refill 1/second. Send 10 requests instantly (all
allowed), then 1 more (rejected), then wait 5 seconds and send 5 (allowed). That behaviour — saved-up
burst credit — is exactly why it suits public APIs.

**4. Try it in Nginx**, which has this built in:
```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
server {
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        limit_req_status 429;
    }
}
```
Experiment with `burst` and `nodelay` — they're the leaky-vs-token-bucket distinction in
configuration form.

---

## Check yourself

<details>
<summary>1. Explain the fixed window boundary problem with numbers.</summary>

With a limit of 100/minute, a client can send 100 requests at 10:00:59 (counted in the 10:00 window)
and another 100 at 10:01:00 (counted in the 10:01 window) — 200 requests in about one second, twice
the intended rate, without violating either window's count. The limit is enforced per discrete
bucket, not over any rolling interval. This matters when the limit exists to protect a downstream
that genuinely can't handle 200 requests in a second. Fixes: sliding window counter, sliding log, or
token bucket.
</details>

<details>
<summary>2. Token bucket vs leaky bucket — when would you pick each?</summary>

**Token bucket** enforces an average rate while permitting bursts up to the bucket capacity. Pick it
for public APIs, where a client that's been idle should be able to make a batch of requests — it
matches real usage and feels fair. **Leaky bucket** processes at a strictly constant rate, queuing
or dropping the excess, so the downstream never sees a spike. Pick it when protecting something that
genuinely cannot absorb bursts: a legacy system, a third-party API with a hard limit, or a payment
processor. The cost is added latency from queuing and no burst tolerance.
</details>

<details>
<summary>3. How do you rate limit across 50 stateless API servers?</summary>

Use a shared store — Redis — so all servers increment the same counter, with the check-and-increment
done atomically via `INCR` or a Lua script (separate GET/SET allows concurrent requests to both
pass). Cost is a ~0.5 ms round trip per request and a new critical dependency, so decide the failure
behaviour: usually fail open with a conservative per-instance local limit, since the rate limiter
must not be able to cause an outage. If the latency is unacceptable, use local counters with
periodic async reconciliation — faster, but approximate, allowing brief overshoot.
</details>

<details>
<summary>4. Why is rate limiting by IP address problematic, and what do you do instead?</summary>

Because IP doesn't map to user. Corporate networks, universities, mobile carriers (CGNAT), and whole
countries share small numbers of public IPs — so limiting by IP punishes thousands of innocent users
for one abuser. Conversely, attackers rent proxy pools and botnets, rotating through thousands of
IPs cheaply, so the limit barely constrains them. Instead: prefer authenticated identifiers (user ID,
API key) wherever possible; layer limits (per account *and* per IP *and* global); use IP limits as
one signal among several rather than a hard block; and respond with friction (CAPTCHA, step-up auth)
rather than outright rejection for borderline cases.
</details>

<details>
<summary>5. What's the difference between rate limiting and load shedding, and do you need both?</summary>

Rate limiting is a **per-client policy** applied regardless of system load — "you get 1,000 requests
per hour" — and its purpose is fairness and abuse prevention. Load shedding is an **emergency
response to actual overload** applied regardless of who's calling — "CPU is at 90%, start dropping
low-priority requests." You need both: rate limiting doesn't help when aggregate *legitimate*
traffic exceeds capacity (every client is within its limit and the system still falls over), and
load shedding doesn't provide fairness (it drops whoever happens to arrive during the spike). Good
load shedding is priority-aware: shed analytics and prefetches before checkout traffic.
</details>

---

## Further reading

- [Unique ID Generation](./16-unique-id-generation.md) — next
- [Design a Rate Limiter](../12-case-studies/03-rate-limiter.md) — the full case study
- [Resilience Patterns](../04-distributed-systems/13-resilience-patterns.md)
- [DDoS Protection](../07-security/06-ddos-protection.md)
