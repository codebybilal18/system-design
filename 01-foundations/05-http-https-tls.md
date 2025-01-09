# HTTP, HTTPS, and TLS

> The protocol every API you design will speak, the security layer under it, and the caching
> semantics that most engineers never learn.

**Prerequisites:** [Networking 101](./02-networking-basics.md), [TCP, UDP, IP](./03-tcp-udp-ip.md)
**Time to read:** ~22 minutes

---

## The problem

TCP gives you a stream of bytes between two machines. That's not enough to build anything. You need
agreed answers to:

- How do I say *which* resource I want?
- How do I say what I'm doing to it — reading, creating, deleting?
- How does the server tell me it worked, or why it didn't?
- How do I attach metadata (who I am, what format I want, whether I have a cached copy)?
- How do we stop the coffee shop Wi-Fi from reading and modifying all of it?

HTTP answers the first four. TLS answers the last.

---

## HTTP: the shape of a request

HTTP is text (in 1.1 — binary in 2 and 3, but the semantics are identical). A request:

```http
GET /users/42?fields=name,email HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGci...
Accept: application/json
If-None-Match: "a3f5c9"
User-Agent: MyApp/1.2

```

And a response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 47
Cache-Control: private, max-age=60
ETag: "a3f5c9"

{"id":42,"name":"Bilal","email":"b@example.com"}
```

Four parts to each: a start line, headers, a blank line, and an optional body. That's the entire
protocol structure. Everything else is convention layered on top.

**HTTP is stateless.** The server remembers nothing between requests. Every request must carry
everything needed to serve it (usually a token or cookie). This is not a limitation — **it is the
property that makes horizontal scaling possible.** Any server can serve any request, so you can add
and remove servers freely. → [Scalability](./11-scalability.md)

---

## Methods, and the two properties that actually matter

| Method | Purpose | Safe? | Idempotent? | Cacheable? |
| --- | --- | --- | --- | --- |
| `GET` | Read | ✅ | ✅ | ✅ |
| `HEAD` | Read headers only | ✅ | ✅ | ✅ |
| `POST` | Create / process | ❌ | ❌ | Rarely |
| `PUT` | Replace at a known URI | ❌ | ✅ | ❌ |
| `PATCH` | Partial update | ❌ | ❌ (usually) | ❌ |
| `DELETE` | Remove | ❌ | ✅ | ❌ |
| `OPTIONS` | Capability discovery / CORS preflight | ✅ | ✅ | ❌ |

Two words carry most of the weight here:

**Safe** = no side effects. A crawler, a browser prefetcher, or a corporate proxy may issue safe
requests without asking you. 🚨 This is why `GET /deleteUser?id=42` is a genuine catastrophe waiting
for a search engine crawler to find it.

**Idempotent** = doing it twice has the same effect as doing it once. This is *the* property that
makes retries safe, and retries are unavoidable in distributed systems, because when a request times
out you have no idea whether it succeeded.

- `PUT /users/42 {name: "Bilal"}` twice → same final state. Safe to retry.
- `POST /orders` twice → two orders. Not safe to retry — and this is how people get double-charged.

The fix for POST is an **idempotency key**: the client generates a unique key, sends it in a header,
and the server records it and returns the original result on a repeat. Stripe's API is the canonical
example. → [Idempotency](../04-distributed-systems/11-idempotency.md) ⭐

---

## Status codes that matter

Learn the classes first: **1xx** informational, **2xx** success, **3xx** redirect, **4xx** *your*
fault, **5xx** *my* fault.

| Code | Meaning | When you'd return it |
| --- | --- | --- |
| `200 OK` | Success with a body | Normal reads |
| `201 Created` | Resource created | POST that made something; include a `Location` header |
| `202 Accepted` | Queued, not done yet | Async work — you'll poll or get a webhook |
| `204 No Content` | Success, nothing to say | DELETE, or a PUT with no useful body |
| `301 / 308` | Moved permanently | Domain change. **Cached aggressively and hard to undo — be careful.** |
| `302 / 307` | Moved temporarily | Short URL redirects, A/B tests |
| `304 Not Modified` | Your cached copy is still good | Response to `If-None-Match` — saves the whole body |
| `400 Bad Request` | Malformed | Validation failure |
| `401 Unauthorized` | Not authenticated | Missing/invalid token (badly named — it means *unauthenticated*) |
| `403 Forbidden` | Authenticated but not allowed | Wrong permissions |
| `404 Not Found` | No such resource | Also used to hide existence from unauthorized users |
| `409 Conflict` | State conflict | Optimistic-concurrency version mismatch, duplicate creation |
| `422 Unprocessable` | Syntactically fine, semantically wrong | Business-rule violation |
| `429 Too Many Requests` | Rate limited | **Always include `Retry-After`** → [Rate Limiting](../02-building-blocks/15-rate-limiting.md) |
| `500 Internal Server Error` | We broke | Unhandled exception |
| `502 Bad Gateway` | Upstream returned garbage | Your LB couldn't get a valid response |
| `503 Service Unavailable` | Overloaded/maintenance | Shed load here; include `Retry-After` |
| `504 Gateway Timeout` | Upstream too slow | The timeout you set fired |

🚨 **The 4xx/5xx distinction is not pedantry — it drives behaviour.** Clients retry 5xx and 429.
They must *not* retry 400 or 422, because the request will never succeed. Returning 500 for
validation errors causes clients to retry forever and turns a bug into an outage. Your monitoring
and error budgets also key off this split.

---

## Headers you'll actually use

**Caching** — the most under-used part of HTTP:

| Header | Does |
| --- | --- |
| `Cache-Control: public, max-age=3600` | Anyone may cache for an hour |
| `Cache-Control: private, max-age=60` | Only the browser, not shared caches/CDNs |
| `Cache-Control: no-store` | Never store (use for sensitive data) |
| `Cache-Control: no-cache` | Store, but revalidate before each use (**not** "don't cache") |
| `Cache-Control: stale-while-revalidate=60` | Serve stale instantly, refresh in background — excellent for latency |
| `ETag: "a3f5c9"` | A version fingerprint for the resource |
| `If-None-Match: "a3f5c9"` | Client: "only send it if it changed" → gets `304` if not |
| `Last-Modified` / `If-Modified-Since` | Same idea, timestamp-based, weaker |
| `Vary: Accept-Encoding, Authorization` | Cache key must include these headers |

📐 A `304 Not Modified` is ~200 bytes instead of a 500 KB body. On a mobile network that's the
difference between instant and a visible pause. Conditional requests are free performance, and most
APIs never implement them.

🚨 `Vary` is a classic bug source: forget `Vary: Authorization` on a CDN-cached endpoint and you
will serve one user's private data to everyone. This has happened to real companies.

**Content negotiation:** `Content-Type`, `Accept`, `Accept-Encoding: gzip, br`, `Content-Encoding`.

**Identity:** `Authorization: Bearer <token>`, `Cookie` / `Set-Cookie`.

**Operational (add these, thank yourself later):** `X-Request-ID` / `traceparent` for
[tracing](../08-observability/04-distributed-tracing.md), `Retry-After`, and rate-limit headers
(`X-RateLimit-Remaining`, `X-RateLimit-Reset`).

---

## Cookies, briefly

`Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Max-Age=86400`

The flags are the entire security story:

- **`HttpOnly`** — JavaScript cannot read it. Blocks token theft via XSS. Use it always for session
  cookies.
- **`Secure`** — HTTPS only. Always.
- **`SameSite=Lax|Strict`** — don't send on cross-site requests. This is the modern CSRF defence.
- **`Domain` / `Path`** — scope. Setting `Domain=.example.com` shares the cookie with all
  subdomains, which is convenient and occasionally a security hole.

→ [Sessions, JWT, OAuth](../07-security/02-sessions-jwt-oauth.md)

---

## HTTPS and TLS

HTTP over the open internet is plaintext. Anyone on the path — the coffee shop router, the ISP, a
compromised switch — can read every byte and modify it. TLS fixes three separate things:

1. **Confidentiality** — nobody can read it.
2. **Integrity** — nobody can modify it undetected.
3. **Authentication** — you're actually talking to `example.com`, not an impostor.

That third one is the part people forget, and it's the hardest. Encryption is easy; knowing *who
you encrypted to* is the whole problem.

### The handshake, conceptually

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (TLS versions, cipher suites, random, SNI)
    S->>C: ServerHello (chosen cipher) + Certificate + key share
    Note over C: Verify certificate chain against trusted CAs<br/>Check hostname, expiry, revocation
    C->>S: key share, Finished
    Note over C,S: Both derive the same session key
    C->>S: Encrypted HTTP request
```

**TLS 1.3 does this in one round trip** (down from two in TLS 1.2), and **zero** for a resumed
session. It also removed all the old broken ciphers. If a design question involves TLS overhead,
saying "with TLS 1.3 and session resumption the handshake cost is largely amortized" is a good
signal.

### Certificates and trust

A certificate binds a **public key** to a **domain name**, signed by a **Certificate Authority** your
OS/browser already trusts. The chain goes: your cert → intermediate CA → root CA (pre-installed).

Practical things to know:

- **Let's Encrypt** made certificates free and automatic (ACME protocol, 90-day certs, auto-renewal).
  There is no longer any excuse for plaintext HTTP.
- **Expired certificates cause outages constantly.** Automate renewal *and* alert on expiry ≥ 30
  days out. This is one of the most common self-inflicted outages in the industry.
- **SNI (Server Name Indication)** lets one IP serve many domains — the client sends the hostname in
  the clear during the handshake so the server knows which cert to present. (It's in the clear,
  which is a privacy leak that Encrypted Client Hello aims to fix.)
- **mTLS (mutual TLS)** — the *client* also presents a certificate. Standard for service-to-service
  auth inside a mesh. → [Service Mesh](../05-architecture-patterns/08-service-mesh.md)

### Where TLS terminates — a real design decision

```
Option A:  Client ══TLS══► Load Balancer ──plaintext──► App servers
Option B:  Client ══TLS══► Load Balancer ══TLS══► App servers   (re-encrypt)
Option C:  Client ══════════TLS all the way═══════════► App server (passthrough)
```

| Option | Pro | Con |
| --- | --- | --- |
| **A. Terminate at LB** | Cheap; LB can inspect and route on content; centralized cert management | Internal traffic is plaintext — unacceptable in zero-trust or regulated environments |
| **B. Re-encrypt** | Encrypted end to end; LB still sees content | Double the CPU; certs to manage internally |
| **C. Passthrough** | LB never sees plaintext | No L7 routing, no content-based rules, per-app cert management |

Most systems do A inside a trusted VPC, and B or a service mesh when compliance or zero-trust
demands it. Being able to explain this choice is a solid senior signal.

**HSTS** (`Strict-Transport-Security`) tells browsers "always use HTTPS for this domain," which
closes the window where a user's first plaintext request could be hijacked.

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Aggressive `Cache-Control` | Fewer origin requests, faster users | Stale content; invalidation is hard |
| ETags + conditional requests | Big bandwidth savings | Server must compute/store the ETag |
| TLS everywhere | Security, and required by browsers for modern APIs | CPU + handshake latency (small with 1.3) |
| Terminate TLS at the edge | Fast handshakes near the user, warm origin connections | Internal traffic unencrypted unless re-encrypted |
| Idempotency keys on POST | Safe retries, no double charges | Server must store keys and dedupe |

---

## In the real world

- **Stripe** requires an `Idempotency-Key` header on POST requests and stores the result for 24
  hours, returning the original response on a retry. This is the reference implementation of safe
  payments over an unreliable network.
- **GitHub's API** uses ETags heavily and doesn't count `304` responses against your rate limit —
  a direct incentive to implement conditional requests.
- **Cloudflare and other CDNs** run TLS termination at hundreds of edge locations, so the expensive
  handshake happens ~10 ms from the user rather than across an ocean.

---

## 🚨 Interview traps

- **Using `GET` for mutations**, or `POST` for everything.
- **Returning `200` with an error in the body.** Clients, proxies, and monitoring all key off status
  codes. `{"success": false}` with a 200 breaks every one of them.
- **Not mentioning idempotency** when the design involves payments, orders, or any retried write.
  This is one of the highest-value things you can bring up unprompted.
- **Forgetting `Retry-After` on 429/503.** Without it, clients retry immediately and make the
  overload worse.
- **Saying "HTTPS encrypts the data" and stopping.** Mention authentication and integrity too.
- **Ignoring HTTP caching entirely** and jumping straight to Redis. Browser and CDN caching is
  cheaper and closer to the user than anything you can build.

---

## 🎙️ Soundbites

- *"I'd make this endpoint idempotent with a client-supplied idempotency key, because the client
  will retry on timeout and we can't tell a lost response from a lost request."*
- *"These responses are identical for all users and change hourly, so I'd set `Cache-Control:
  public, max-age=3600, stale-while-revalidate=600` and let the CDN absorb almost all of it."*
- *"We'd terminate TLS at the edge for handshake latency, then re-encrypt to origin since this
  handles payment data."*
- *"I'd return 429 with `Retry-After` rather than 503, so clients back off in a coordinated way
  instead of retrying immediately."*

---

## 🛠️ Try it

```bash
# See everything, including the TLS handshake
curl -v https://api.github.com/users/torvalds

# Conditional requests: grab the ETag, then use it
ETAG=$(curl -sI https://api.github.com/users/torvalds | grep -i '^etag:' | cut -d' ' -f2 | tr -d '\r')
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $ETAG" https://api.github.com/users/torvalds
# → 304, with no body transferred

# Inspect a certificate chain
openssl s_client -connect example.com:443 -servername example.com </dev/null | head -40

# Check when a cert expires
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates
```

Then: build a tiny endpoint that supports ETags and conditional GETs. It's ~10 lines and it will
make caching feel real.

---

## Check yourself

<details>
<summary>1. What's the difference between idempotent and safe, and why do you care?</summary>

Safe = no side effects at all (GET, HEAD). Idempotent = repeating it produces the same end state
(PUT, DELETE, and GET). You care because networks force retries: when a request times out you don't
know if it succeeded, so you must retry — and you can only safely retry idempotent operations.
Non-idempotent operations (POST) need an idempotency key to become retry-safe.
</details>

<details>
<summary>2. A client gets a timeout on <code>POST /payments</code>. Should it retry? What should the API have provided?</summary>

Not blindly — the payment may have succeeded and the response was lost. Retrying risks a double
charge. The API should accept an `Idempotency-Key` header: the server stores the key with the
result, and a retry with the same key returns the original response instead of charging again.
Without that, the client's only safe options are to poll for status or reconcile later.
</details>

<details>
<summary>3. What does <code>Cache-Control: no-cache</code> actually mean?</summary>

"You may store this, but you must revalidate with the origin before serving it." It is *not*
"don't cache" — that's `no-store`. Practically, `no-cache` plus an ETag gives you cheap
revalidation: the client stores the copy and usually gets a tiny `304` back instead of the full body.
</details>

<details>
<summary>4. Why is returning 500 for a validation error harmful?</summary>

Because 5xx means "my fault, try again," so well-behaved clients and libraries retry — forever, for
a request that can never succeed. It also pollutes your error rate metrics and error budget, hides
real server failures in the noise, and can trigger circuit breakers or page an on-call engineer for
what is actually a client bug. Validation failures are 400 or 422.
</details>

<details>
<summary>5. Your CDN starts serving one user's account page to other users. What header was probably missing?</summary>

`Vary: Authorization` (or `Cache-Control: private`). Without it, the CDN keys the cache only on the
URL, so the first authenticated response gets stored and returned to everyone requesting the same
path. Any endpoint whose response depends on a header must declare that header in `Vary`, and
per-user responses should be `private` or `no-store` at shared caches.
</details>

---

## Further reading

- [HTTP/1.1 vs HTTP/2 vs HTTP/3](./06-http-versions.md) — next
- [REST Done Properly](../06-api-design/02-rest.md)
- [Idempotency](../04-distributed-systems/11-idempotency.md) ⭐
- [Caching](../02-building-blocks/05-caching.md) ⭐
- MDN's [HTTP reference](https://developer.mozilla.org/en-US/docs/Web/HTTP) — genuinely excellent
