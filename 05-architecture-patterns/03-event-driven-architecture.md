# Event-Driven Architecture

> Services announce what happened instead of telling each other what to do. It decouples systems
> beautifully and makes the overall behaviour much harder to see.

**Prerequisites:** [Message Queues](../02-building-blocks/10-message-queues.md), [Service Decomposition](./02-service-decomposition.md)
**Time to read:** ~26 minutes

---

## The problem

An order is placed. Five things must happen:

```python
def place_order(order):
    db.save(order)
    inventory_service.reserve(order.items)      # synchronous call
    payment_service.charge(order.total)         # synchronous call
    email_service.send_confirmation(order)      # synchronous call
    analytics_service.track(order)              # synchronous call
    loyalty_service.add_points(order)           # synchronous call
```

**Everything wrong with this:**

- 🚨 **The ordering service knows about five other services.** Adding a fraud check means changing
  ordering. Adding a partner integration means changing ordering. **Ordering becomes the bottleneck
  for every new feature that reacts to orders.**
- **Availability multiplies.** Five dependencies at 99.9% each → 99.5%. Analytics being down stops
  people buying things.
- **Latency adds.** Five sequential calls, and the user waits for all of them.
- **Partial failure is unmanaged.** Payment succeeds, email fails — now what?

**The event-driven inversion:**

```python
def place_order(order):
    db.save(order)
    publish("OrderPlaced", order)      # that's it
```

Ordering announces a fact. Whoever cares, reacts. **Adding a fraud service requires zero changes to
ordering.**

---

## Commands vs events

🚨 **A distinction that matters more than it appears**, and getting the vocabulary right signals real
understanding.

| | Command | Event |
| --- | --- | --- |
| Intent | "Do this" | "This happened" |
| Tense | Imperative — `ChargePayment` | **Past tense** — `PaymentCharged` |
| Recipients | One, named | Any number, unknown to the sender |
| Can be rejected | ✅ Yes | ❌ No — it already happened |
| Coupling | Sender knows the receiver | Publisher knows nothing about consumers |

**Naming events in the past tense is not a style preference.** It forces the right mental model: an
event is an immutable historical fact. `OrderPlaced` cannot be refused. If you find yourself wanting
to name an event `ProcessOrder`, you've written a command and disguised it as an event — and the
coupling comes back with it.

🚨 **The most common mistake in event-driven systems is publishing commands dressed as events**:
`SendEmailRequested` is a command with an event's grammar. The publisher still knows exactly what
should happen next, so nothing was decoupled.

---

## The three flavours of event

**1. Event notification** — minimal payload, just "something happened, go look."

```json
{"type": "OrderPlaced", "orderId": "ord_4821", "occurredAt": "2026-07-22T10:00:00Z"}
```

✅ Tiny messages, no stale data.
❌ 🚨 **Every consumer must call back to the producer**, which recreates the coupling and the load you
were avoiding — and now with an availability dependency in the *reverse* direction.

**2. Event-carried state transfer** — the event carries the data consumers need.

```json
{"type": "OrderPlaced", "orderId": "ord_4821", "customerId": "cus_7",
 "items": [{"sku": "SHOE-42", "qty": 2, "unitPriceCents": 4500}],
 "totalCents": 9000, "shippingAddress": {...}, "occurredAt": "..."}
```

✅ **Consumers need no callback.** They can build a local read model and serve queries without ever
calling the producer — so the producer being down doesn't affect them.
❌ Larger messages; the payload is a contract you must version; some duplication.

🚨 **This is usually the right default**, and it's what makes event-driven architecture genuinely
decoupling rather than just asynchronous.

**3. Event sourcing** — the event log *is* the source of truth; state is derived by replaying it.
A much bigger commitment. → [Event Sourcing](./05-event-sourcing.md)

---

## Choreography vs orchestration

Same distinction as in [sagas](../04-distributed-systems/10-saga-pattern.md), and it's the central
design choice here.

**Choreography** — each service reacts to events and emits its own. No coordinator.

```mermaid
flowchart LR
    O[Ordering] -->|OrderPlaced| I[Inventory]
    O -->|OrderPlaced| P[Payments]
    I -->|StockReserved| S[Shipping]
    P -->|PaymentCaptured| S
    P -->|PaymentCaptured| L[Loyalty]
```

✅ Maximum decoupling. Adding a consumer changes nothing.
❌ 🚨 **The business process exists nowhere.** To understand what happens when an order is placed you
must read every service and infer the flow from subscriptions. There is no artifact that describes
it, and no one can answer "where is order 4821 in the process?"

**Orchestration** — a coordinator explicitly drives the sequence and tracks state.

✅ The flow is explicit, testable, and observable.
❌ More coupling; another component.

🎙️ **The balanced answer:** *"Choreography for genuine fan-out — many independent consumers reacting
to a fact. Orchestration when there's a business process with a defined sequence and a state I need
to be able to query. Most systems need both, and using choreography for a multi-step workflow is how
you end up unable to explain your own system."*

---

## What you actually gain

**1. Extensibility without modification.** The strongest argument. A new consumer subscribes; nothing
upstream changes. Over time this is enormously valuable — the analytics team, the ML team, the fraud
team, and a partner integration all consume `OrderPlaced` and the ordering team never knew.

**2. Temporal decoupling.** The consumer can be down for an hour. Messages queue. Nothing is lost.

**3. Load levelling.** A traffic spike becomes a longer queue rather than a cascade of failures.
→ [Message Queues](../02-building-blocks/10-message-queues.md)

**4. Independent scaling and failure.** Each consumer scales to its own workload; a slow consumer
doesn't slow the producer.

**5. Auditability.** The event stream is a record of everything that happened.

**6. Replay.** With a durable log ([Kafka](../02-building-blocks/11-kafka.md)), fix a bug and
reprocess history. This is genuinely transformative for derived data.

---

## What it costs — honestly

⚖️ **Event-driven systems trade local clarity for global opacity.** That's the essential bargain.

**1. Eventual consistency, everywhere.** The order exists; the inventory isn't reserved yet. Your UI
must handle "processing" states, and users will refresh and see inconsistent things.

**2. The flow is invisible.** 🚨 No single place describes what happens when an order is placed. New
engineers cannot read the code and understand the system. This is the biggest practical cost and it
compounds over years.

**3. Debugging is genuinely hard.** "Why didn't this email send?" requires tracing across services
and time. **Distributed tracing with correlation IDs is mandatory, not optional.**
→ [Distributed Tracing](../08-observability/04-distributed-tracing.md)

**4. Duplicate delivery.** At-least-once means every consumer must be idempotent. Every one.
→ [Idempotency](../04-distributed-systems/11-idempotency.md) ⭐

**5. Ordering is only per-partition.** Events for different entities can be processed out of order.

**6. Schema evolution across many unknown consumers.** You can't coordinate a breaking change with
consumers you don't know about. → [Serialization](../01-foundations/16-serialization.md)

**7. The dual-write problem.** Saving to the database and publishing aren't atomic.
→ [Transactional outbox](../03-data-and-storage/11-change-data-capture.md)

**8. Accidental cycles.** Service A's event triggers B, which emits an event that triggers A. Infinite
loops that only appear under specific conditions.

---

## Designing events well

**Past tense, business language.** `OrderPlaced`, not `OrderTableRowInserted`. The event should be
meaningful to a domain expert, not describe your database.

**Include what consumers need**, not your entire internal model. 🚨 **An event is a public contract.**
Dumping your internal entity into it means you can never refactor it.

**Include metadata:**
```json
{
  "eventId": "evt_9f3a...",          // for idempotent consumers
  "eventType": "OrderPlaced",
  "eventVersion": "2",                // for schema evolution
  "occurredAt": "2026-07-22T10:00:00Z",
  "correlationId": "req_7c2b...",     // ties it back to the originating request
  "causationId": "evt_prior...",      // which event caused this one
  "data": { ... }
}
```

🚨 **`correlationId` and `causationId` are what make debugging possible.** Correlation groups
everything from one user action; causation forms the chain. Without them, an event-driven system is
genuinely opaque during an incident. **Add them from day one** — retrofitting is painful.

**Version from the start.** Add optional fields only; never repurpose one. Use a
[schema registry](../01-foundations/16-serialization.md) that rejects incompatible changes in CI.

**Right-size the granularity.** `OrderPlaced` is useful. `OrderFieldChanged` is a database changelog
pretending to be a domain event, and consumers can't do anything meaningful with it.

---

## Delivery guarantees and the outbox

🚨 **Two things every event-driven design must address:**

**At-least-once means duplicates.** Every consumer must be idempotent — dedupe on `eventId` in the
same transaction as the side effect. There is no way around this.
→ [Idempotency](../04-distributed-systems/11-idempotency.md)

**Publishing is not atomic with your database write.**

```python
db.save(order)                        # ✅ committed
publish("OrderPlaced", order)         # ❌ broker unreachable
# The order exists. Nothing downstream knows. Silently, forever.
```

**Use the transactional outbox:** write the event to an `outbox` table in the same transaction, and
have a relay (or [CDC](../03-data-and-storage/11-change-data-capture.md)) publish it.

🎙️ *"Saving the order and publishing the event aren't atomic, so I'd use a transactional outbox —
the event goes in the same transaction as the order, and a relay publishes from there."*

---

## Making the flow visible

🚨 **The single biggest practical problem is that nobody can see the system.** Concrete mitigations
worth naming:

**Distributed tracing with correlation IDs** across every event hop.

**An event catalogue** — a registry documenting every event type, its schema, its producer, and its
known consumers. Tools like AsyncAPI and EventCatalog exist for this. Without one, nobody knows who
consumes what, and every schema change is a gamble.

**Process documentation** — an actual diagram of the flow, maintained. Yes, it can drift from reality;
having a stale diagram is still far better than having none.

**Orchestration for the flows that matter.** If you need to answer "where is this order?", make it
explicit rather than inferring it.

**Consumer-driven contract tests** — consumers publish what they expect; producers verify it in CI.
This is how you learn who depends on you before you break them.

---

## When *not* to use it

⚖️ Event-driven is not a default. Reasons to prefer a synchronous call:

- **The caller needs the result now.** "What's the price?" is a query, not an event.
- **You need strong consistency.** Inventory at checkout must be correct *now*.
- **The flow is genuinely simple** — two services, one interaction. Events add indirection for no
  benefit.
- **The team is small.** The operational and cognitive costs are real, and a team of five doesn't get
  the organizational benefit.
- **Debuggability matters more than decoupling** — early-stage products where you're still learning
  the domain.

🎙️ *"Queries stay synchronous — the caller needs an answer. State changes that others react to become
events. Making everything asynchronous would give us eventual consistency in places where we don't
need it and can't easily explain it to users."*

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Events over synchronous calls | Decoupling, extensibility, load levelling, availability | Eventual consistency; invisible flow; harder debugging |
| Event-carried state | Consumers are fully independent | Larger payloads; the schema is a contract; duplication |
| Event notification | Small messages; no stale data | Callbacks recreate coupling and load |
| Choreography | Maximum decoupling | The process exists nowhere |
| Orchestration | Visible, queryable flow | Coupling; another component |
| Durable log (Kafka) | Replay, many consumers, audit trail | Operational complexity |
| Transactional outbox | No lost events | An extra table and a relay |

---

## In the real world

- **Uber, Netflix, and LinkedIn** all run Kafka-backed event architectures where the ability to add a
  consumer without touching the producer is the load-bearing benefit — new ML models, new analytics,
  new features consuming existing streams.
- **The "we can't explain our own system" problem** is the most commonly reported downside in practice.
  It's why event catalogues, AsyncAPI, and tools like EventCatalog exist, and why teams increasingly
  reintroduce orchestration for core business flows.
- **Shopify's Black Friday architecture** relies heavily on events for load levelling: checkout
  commits fast and publishes, while fulfilment, email, and analytics drain at their own pace. The
  queue converts a spike that would break integrations into a temporary backlog.

---

## 🚨 Interview traps

- **Events that are commands.** `SendEmail` as an "event" — the coupling is still there.
- **No idempotency story.** At-least-once delivery means duplicates, always.
- **The dual-write problem.** Bring up the outbox unprompted.
- **No correlation IDs.** The system becomes undebuggable.
- **Choreography for a multi-step business process** without acknowledging the visibility cost.
- **Making everything asynchronous.** Queries should stay synchronous.
- **No schema evolution plan** for consumers you don't know about.

---

## 🎙️ Soundbites

- *"Ordering publishes `OrderPlaced` and doesn't know who consumes it. Adding a fraud check later
  means subscribing to an existing event, with zero changes to ordering — that extensibility is the
  main reason to do this."*
- *"I'd use event-carried state transfer so consumers can build local read models and never call
  back. Notification-only events just recreate the coupling in the other direction."*
- *"At-least-once delivery, so every consumer dedupes on the event ID in the same transaction as its
  side effect. And the producer uses a transactional outbox, since the database write and the publish
  aren't atomic."*
- *"Correlation and causation IDs on every event from day one. Without them, an event-driven system
  is genuinely opaque during an incident, and retrofitting them is painful."*
- *"Choreography for fan-out, orchestration for the order lifecycle — I need to be able to answer
  'where is order 4821?' and with pure choreography that answer doesn't exist anywhere."*

---

## 🛠️ Try it

**1. Convert a synchronous flow.** Take an endpoint making three synchronous downstream calls.
Replace them with a published event and three consumers. Measure the endpoint's p99 before and after.
Then kill one consumer and confirm the endpoint still works — **that's the availability benefit,
demonstrated.**

**2. Cause the dual-write bug.** Save to the database, then publish — with the broker stopped. The
record exists and no consumer knows. Then implement an outbox table and a relay, and confirm the
event is eventually published even if the broker was down at commit time.

**3. Build the debugging problem, then fix it.** Chain four services via events, with no correlation
IDs. Now try to trace one request through the logs. It's genuinely hard. Add a correlation ID
propagated through every event and try again.

**4. Create an accidental cycle.** Service A emits an event that B consumes; B emits one that A
consumes. Watch it loop. Then add cycle detection via `causationId` chains and see how you'd catch it.

---

## Check yourself

<details>
<summary>1. What's the difference between a command and an event, and why does the naming matter?</summary>

A **command** expresses intent — "do this" — is directed at a specific known recipient, and can be
rejected. An **event** states a fact — "this happened" — is published without knowing who consumes it,
and cannot be refused because it's already true. The naming (past tense: `OrderPlaced`, not
`ProcessOrder`) matters because it enforces the mental model. If you publish `SendEmailRequested`,
the publisher still knows exactly what should happen next and who should do it — you've written a
command with an event's grammar, and none of the decoupling benefit exists. Past-tense naming makes
that mistake visible.
</details>

<details>
<summary>2. What is event-carried state transfer and why is it usually preferred?</summary>

The event carries the data consumers need, rather than just an identifier. With notification-only
events (`{"orderId": "ord_4821"}`), every consumer must call back to the producer to fetch details —
which recreates the coupling you were removing, adds load to the producer proportional to the number
of consumers, and creates an availability dependency in the reverse direction. With state transfer,
consumers can maintain their own local read model and serve queries entirely independently; the
producer being down doesn't affect them. The costs are larger messages, some data duplication, and
the fact that the payload becomes a versioned public contract.
</details>

<details>
<summary>3. What's the biggest practical downside of event-driven architecture?</summary>

That the business process exists nowhere. In a synchronous design you can read one function and see
exactly what happens when an order is placed. In a choreographed event system, that behaviour is the
emergent result of subscriptions scattered across many services — there's no artifact describing it,
no way to answer "what happens next?" without reading every consumer, and no way to answer "where is
order 4821 in the process?" at all. This compounds over years as consumers are added by teams who've
since moved on. Mitigations: distributed tracing with correlation IDs, an event catalogue documenting
producers and consumers, maintained process documentation, and using orchestration for flows where
visibility matters.
</details>

<details>
<summary>4. Why must every event consumer be idempotent?</summary>

Because message delivery is at-least-once, and exactly-once is impossible — an acknowledgment can be
lost after successful processing, and the broker cannot distinguish that from a crashed consumer, so
it redelivers. Consumers also reprocess on restart, on rebalance, and during replay after a bug fix.
So every consumer will see duplicates, and must produce the same end state regardless: dedupe on the
event ID, ideally recorded in the same transaction as the side effect, or use naturally idempotent
operations (upserts, set semantics, absolute rather than relative values). A consumer that increments
a counter on each event will silently produce wrong numbers.
</details>

<details>
<summary>5. When should an interaction stay synchronous?</summary>

When the caller needs the result to proceed — queries ("what's the current price?", "is this user
authorized?") are requests for information, not announcements of facts, and making them asynchronous
just adds indirection and latency. Also when strong consistency is required at that moment: checking
inventory at checkout must reflect reality *now*, not eventually, because overselling has real cost.
And when the interaction is simple — two services, one call — events add operational and cognitive
overhead for no decoupling benefit. The general rule: **synchronous for queries, asynchronous for
state changes that others react to.**
</details>

---

## Further reading

- [CQRS](./04-cqrs.md) — next
- [Event Sourcing](./05-event-sourcing.md)
- [Saga Pattern](../04-distributed-systems/10-saga-pattern.md)
- [Kafka](../02-building-blocks/11-kafka.md)
- Martin Fowler, ["What do you mean by Event-Driven?"](https://martinfowler.com/articles/201701-event-driven.html) — the source of the three-flavours distinction
