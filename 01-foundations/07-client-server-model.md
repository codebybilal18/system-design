# Client–Server, Peer-to-Peer, and Everything Between

> How the pieces of a system relate to each other — and why "who initiates the connection" turns out
> to be a design decision with enormous consequences.

**Prerequisites:** [Networking 101](./02-networking-basics.md)
**Time to read:** ~14 minutes

---

## The problem

Two programs need to exchange data. Someone has to start the conversation, and someone has to be
reachable. That sounds trivial, but the choice determines:

- Who needs a public address (and therefore who can be behind a NAT or firewall)
- Who bears the bandwidth and storage cost
- Who can be trusted with logic (spoiler: never the client)
- How you scale, and where the bottleneck lands

Get this wrong and you end up trying to push server updates to clients that cannot be reached, or
trusting a price calculation done in a browser.

---

## Client–server

One party (the **server**) waits at a known address. The other (the **client**) initiates.

```mermaid
flowchart LR
    C1[Client] --> S[(Server)]
    C2[Client] --> S
    C3[Client] --> S
```

**Why it dominates:**

- The server has a stable address and can be found. Clients are behind NATs, on changing IPs, on
  phones that sleep — they're unreachable, but they don't need to be reachable if they always
  initiate.
- Centralized data means one source of truth, and you can enforce rules.
- You control the code that matters, so you can update it without shipping anything to users.

**The consequences you design around:**

- The server is a bottleneck and a single point of failure — hence load balancers, replicas,
  multi-region.
- You pay for all the bandwidth and compute.
- **Clients cannot be trusted.** Ever. Anyone can modify the app, intercept the traffic, or write
  their own client. Any validation, pricing, permission check, or rate limit that exists only on the
  client is decoration. → [Security](../07-security/01-authn-vs-authz.md)

### Thin vs thick clients

| | Thin client | Thick client |
| --- | --- | --- |
| Logic lives | Server | Client |
| Examples | Server-rendered pages, terminals | SPAs, mobile apps, desktop apps |
| Update speed | Instant — deploy the server | Slow — app store review, users who never update |
| Offline | Impossible | Possible |
| Server load | Higher | Lower |
| Trust | Server-enforced by default | Must re-validate everything server-side |

🚨 **The mobile version-skew problem** is a real design constraint people forget. Once you ship a
mobile app, some users are on a version from two years ago and will never update. Your API must
support them or you break real customers. This is why
[API versioning](../06-api-design/06-versioning.md) and backward compatibility matter far more for
mobile than for web.

---

## Who initiates: the push problem

Client–server has one structural gap: **the server can't start a conversation.** The client is
behind a NAT, on a phone, with no reachable address.

But you constantly need server-initiated updates: a chat message arrives, a ride is matched, a
price changes, a notification fires. So the industry invented a set of workarounds, and choosing
between them is a common interview question.

| Technique | How | Latency | Server cost | Use when |
| --- | --- | --- | --- | --- |
| **Short polling** | Client asks every N seconds | Up to N seconds | Wasteful — most requests return nothing | Simple, low-frequency updates; N is minutes |
| **Long polling** | Client asks; server holds the request open until there's news | Near-instant | One held connection per client | Good fallback; simple to reason about |
| **SSE (Server-Sent Events)** | One long-lived HTTP stream, server→client only | Near-instant | One connection per client | Feeds, notifications, live dashboards |
| **WebSocket** | Full-duplex persistent connection | Near-instant | One connection per client | Chat, collaboration, gaming — anything bidirectional |
| **Push notifications** | Via APNs/FCM, works when the app is closed | Seconds | Offloaded to Apple/Google | Mobile, app not running |

📐 **The cost that decides it:** persistent connections mean *stateful* servers. 1 million concurrent
WebSocket users at ~10 KB kernel state each is ~10 GB of connection memory, before your application
data. And each user is pinned to a specific server, so you need a way to route a message to
*whichever* server holds that user's connection — usually a Redis pub/sub layer or a connection
registry.

That routing problem is the heart of the [chat system](../12-case-studies/11-chat-system.md) design
question. → [Realtime Communication](../02-building-blocks/20-realtime-communication.md)

---

## Peer-to-peer

Every node is both client and server. There's no central authority.

```mermaid
flowchart LR
    A[Peer A] <--> B[Peer B]
    B <--> C[Peer C]
    A <--> C
    C <--> D[Peer D]
    A <--> D
```

**What it buys you:**

- **Bandwidth scales with users.** More peers = more upload capacity. This is the opposite of
  client–server, where more users = more cost for you. It's why BitTorrent can distribute a Linux
  ISO to a million people for free.
- **No single point of failure**, no central operator to shut down.
- **Lower latency** when peers are physically near each other.

**What it costs you:**

- **Discovery is hard.** How does a new peer find any other peer? You almost always need some
  central-ish bootstrap (trackers, DHT seed nodes, a signalling server) — so pure P2P is rare.
- **NAT traversal is genuinely painful.** Both peers are behind routers that block inbound
  connections. You need STUN (discover your public address), and when that fails, TURN (relay
  through a server — which reintroduces bandwidth cost for you). In WebRTC, typically 10–20% of
  connections end up relayed.
- **No trust.** Peers can lie, cheat, or serve corrupted data. You need content hashing, reputation,
  or cryptographic verification.
- **No global consistency.** There's no authoritative "current state."

**Where it's actually used:** BitTorrent, WebRTC media (video calls connect peer-to-peer where
possible), blockchain networks, IPFS, and some CDN-offload products that have browsers serve video
chunks to each other.

🚨 In an interview, proposing pure P2P for a consumer product is usually wrong unless bandwidth cost
is the dominant constraint (video distribution) or decentralization is an explicit requirement.
**But mentioning the hybrid — "peer-to-peer media with a central signalling server" — is a strong
answer for video calling.**

---

## Hybrid architectures — what real systems actually are

Almost nothing is purely one model:

- **WebRTC video call:** a central *signalling* server helps two peers find each other and exchange
  connection info; the media then flows peer-to-peer (or through a TURN relay if NAT blocks it).
  Group calls usually go through an SFU — a media server — because N² peer connections doesn't scale
  past a few people.
- **CDN:** client–server from the user's perspective, but the edge is a caching hierarchy that
  behaves like a distribution tree.
- **Blockchain wallets:** most users talk to a hosted node (client–server) that participates in a
  P2P network on their behalf.
- **Multiplayer games:** authoritative server for game state (you must not trust clients), but often
  peer-to-peer for voice chat.

The lesson: **pick the model per data path, not per system.** Control plane and data plane often
want different answers.

---

## The tiers

The other axis people mean by "architecture" is how many layers the server side has:

**Two-tier** — client talks directly to the database. Fine for a desktop tool on a LAN;
catastrophic on the internet (credentials in the client, no validation, no rate limiting).

**Three-tier** — the default, and the right starting answer for almost every design:

```mermaid
flowchart LR
    P[Presentation<br/>web / mobile] --> A[Application<br/>business logic, APIs]
    A --> D[(Data<br/>database, cache)]
```

**N-tier** — the application layer splits further into services, gateways, queues, and workers.
That's [microservices](../05-architecture-patterns/01-monolith-vs-microservices.md), and you should
only reach for it when the problem justifies it.

---

## Stateless vs stateful — the property that governs scaling

This distinction deserves its own emphasis because it decides whether horizontal scaling works at
all.

**Stateless server:** keeps no client data between requests. Every request carries everything
needed. Any instance can serve any request.
→ You can add or kill servers freely. A crash affects only the in-flight request.

**Stateful server:** holds session data, a WebSocket connection, an in-progress upload, or a game
room in memory.
→ That user must reach *that* server. A crash loses real state. Deploys are disruptive.

The standard move: **push state out of the app servers** into a shared store — sessions in Redis,
files in object storage, jobs in a queue. Then the app tier is stateless and trivially scalable, and
the hard state problem is concentrated in systems designed for it.

Where you genuinely can't (WebSocket connections must live somewhere), you accept stateful servers
and add: a connection registry so messages can be routed, graceful drain on deploy, and client
auto-reconnect logic. → [Scalability](./11-scalability.md)

---

## ⚖️ Trade-offs

| Model | Gain | Cost |
| --- | --- | --- |
| Client–server | Control, consistency, simplicity | You pay for all resources; single point of failure |
| Peer-to-peer | Bandwidth scales with users; censorship-resistant | Discovery, NAT traversal, trust, no consistency |
| Thin client | Instant updates, nothing to trust on the client | Higher server load, no offline, more round trips |
| Thick client | Offline, responsive, less server load | Version skew forever; must duplicate validation server-side |
| Polling | Trivial, stateless, works everywhere | Wasted requests, latency bounded by interval |
| Persistent connections | Instant delivery | Stateful servers, memory per connection, routing complexity |

---

## 🚨 Interview traps

- **Trusting the client.** "The app validates the amount before sending" — no. Validate server-side.
  This is an instant negative signal.
- **Forgetting the push problem.** If your design has real-time updates, say *how* the server
  reaches the client, and account for the connection cost.
- **Proposing WebSockets without sizing them.** A million persistent connections is a capacity
  question, not a checkbox.
- **Not mentioning stateless app servers** when discussing horizontal scaling. It's the enabling
  property; say it out loud.
- **Ignoring mobile version skew.** If the design involves a mobile app, old versions exist forever.

---

## 🎙️ Soundbites

- *"I'd keep the app tier stateless and push session state to Redis, so we can scale out and lose
  instances without affecting users."*
- *"For delivery I'd use WebSockets with long-polling fallback. That makes the connection layer
  stateful, so I'd add a registry mapping user → gateway node, and route messages through pub/sub."*
- *"Media goes peer-to-peer via WebRTC to save bandwidth and latency, but we still need a signalling
  server for discovery, and a TURN relay for the ~15% of users whose NAT blocks direct connections."*
- *"Whatever the client validates, the server re-validates. The client check is for UX, not
  security."*

---

## 🛠️ Try it

Build the same tiny feature — "show a live count of connected users" — three ways:

1. **Short polling:** client hits `GET /count` every 2 seconds.
2. **SSE:** server streams updates on `GET /count/stream`.
3. **WebSocket:** bidirectional connection, server pushes on change.

Open 50 browser tabs against each. Watch the request count in your server logs, and the memory used
by the process. The difference in server load between #1 and #3 — and the difference in *complexity*
— is the trade-off, made concrete.

---

## Check yourself

<details>
<summary>1. Why can't a server just open a connection to a mobile client when it has news?</summary>

The client almost certainly has no reachable public address — it's behind carrier NAT or a home
router that blocks inbound connections, its IP changes as it moves, and the OS may have suspended
the app entirely. So the client must initiate and keep a connection open (WebSocket/SSE/long poll),
or you go through a platform push service (APNs/FCM) that maintains one OS-level connection on
behalf of every app.
</details>

<details>
<summary>2. What's the real cost of choosing WebSockets over polling?</summary>

Statefulness. Each connection consumes memory and a file descriptor on a *specific* server, so:
capacity planning becomes connection-count-driven; you need a registry or pub/sub layer to route a
message to the right server; deploys must drain connections gracefully; and clients need reconnect
with backoff. You trade a simple stateless tier for instant delivery.
</details>

<details>
<summary>3. When is peer-to-peer actually the right answer?</summary>

When bandwidth is the dominant cost and content is identical for many users (video/file
distribution), when low latency between two specific users matters more than central control (video
calls), or when decentralization is itself a requirement. Otherwise the discovery, NAT traversal,
and trust costs outweigh the savings.
</details>

<details>
<summary>4. Your API adds a required field. Web works; mobile users report crashes. What went wrong?</summary>

Version skew. Web clients all got the new code on refresh; mobile clients are running builds from
months ago that don't send the new field, and many users will never update. Any API change must be
backward compatible: make new fields optional with sensible defaults, never repurpose existing
fields, and version the API when a breaking change is unavoidable.
</details>

<details>
<summary>5. Why is "stateless" the key enabler of horizontal scaling?</summary>

Because if a server holds no client-specific state, any request can go to any instance. That means
you can add capacity by adding machines, remove machines without draining anything, survive
instance death with no user-visible loss, and load balance freely. The moment a server holds state,
requests must be routed to a *specific* machine, and every one of those properties weakens.
</details>

---

## Further reading

- [Realtime Communication](../02-building-blocks/20-realtime-communication.md)
- [Scalability](./11-scalability.md)
- [Design a Chat System](../12-case-studies/11-chat-system.md)
