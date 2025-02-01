# Schedulers, Cron, and Background Jobs

> Work that happens without a user waiting. Simple until you have more than one server, at which
> point "run this nightly" becomes a genuine distributed systems problem.

**Prerequisites:** [Message Queues](./10-message-queues.md), [Coordination Services](./18-coordination-services.md)
**Time to read:** ~20 minutes

---

## The problem

Two categories of work happen outside a request:

**1. Triggered work** — something happened, and follow-up is needed. A user signed up, so send a
welcome email. A video was uploaded, so transcode it. This is what
[message queues](./10-message-queues.md) handle.

**2. Scheduled work** — it's time. Every night at 2 a.m., generate invoices. Every 5 minutes, refresh
exchange rates. On the 1st of the month, charge subscriptions. Send this reminder at 9 a.m. on
Thursday.

The second category is where things get interesting, because "run this at 2 a.m." on a fleet of 20
identical servers means **all 20 run it**, and you've sent every customer 20 invoices.

---

## The naive approach and why it breaks

```bash
# crontab on the app server
0 2 * * * /usr/bin/php /app/generate_invoices.php
```

Works perfectly with one server. Then:

| Problem | What happens |
| --- | --- |
| **Multiple servers** | 🚨 All 20 run the job. 20× the emails, 20× the charges. |
| **Server dies** | The job silently doesn't run. Nobody notices until the finance team asks. |
| **No visibility** | Did it run? Did it succeed? How long did it take? `cron` emails root, which nobody reads. |
| **No retries** | It failed at 2 a.m. It'll try again in 24 hours. |
| **Overlapping runs** | The job takes 90 minutes but runs hourly. Now two copies run concurrently. |
| **Autoscaling** | The cron server got scaled down. The job is gone. |
| **Timezones and DST** | 2 a.m. happens twice in autumn and not at all in spring. Ask anyone who's run billing. |

That last one is not a joke — DST transitions have caused real duplicate-billing incidents.

---

## Ensuring a job runs exactly once

Four approaches, in increasing order of robustness.

### 1. A dedicated cron host

Designate one machine as the job runner.

✅ Trivially simple.
❌ **Single point of failure.** That machine dies, jobs stop. And it's a snowflake server that
doesn't fit an autoscaled, immutable-infrastructure world.

Fine for small systems. Say so honestly rather than pretending it's wrong — but pair it with an alert
if the job doesn't report completion.

### 2. Distributed lock

Every instance tries the job; only the lock holder proceeds.

```python
def run_nightly_invoices():
    lock = redis.set("lock:invoices:2026-07-22", instance_id, nx=True, ex=7200)
    if not lock:
        return                      # someone else is doing it
    try:
        generate_invoices()
    finally:
        redis.delete("lock:invoices:2026-07-22")
```

✅ No special host; any instance can run it.
❌ 🚨 **Distributed locks are unsafe on their own.** A GC pause longer than the TTL means the lock
expires while the holder is still working, a second instance starts, and you generate invoices
twice. → [Distributed Locking](../04-distributed-systems/12-distributed-locking.md)

**The mitigation that actually matters: make the job idempotent.** Then a duplicate run is harmless
and the lock is an optimization rather than a correctness requirement.

```python
# Idempotent: keyed on a stable business identifier
INSERT INTO invoices (customer_id, period, amount)
VALUES (42, '2026-07', 1500)
ON CONFLICT (customer_id, period) DO NOTHING;
```

🎙️ *"I'd use a lock to avoid duplicate work, but I'd rely on idempotency for correctness — the lock
can fail and I don't want that to double-charge anyone."*

### 3. A scheduler that enqueues, workers that execute

The pattern most production systems use, and the right answer in interviews.

```mermaid
flowchart LR
    S[Scheduler<br/>leader-elected, HA] -->|enqueues one message| Q[[Queue]]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
```

The **scheduler** is a small, highly-available service whose only job is deciding *when*. It enqueues
one message. **Workers** — a normal autoscaled fleet — do the actual work.

✅ Exactly-once *scheduling* (one message enqueued), with the queue giving you retries, DLQ, and
concurrency control for free.
✅ Workers scale independently and are stateless.
✅ Full visibility — queue depth, processing time, failures.

The scheduler itself is made HA via [leader election](../04-distributed-systems/04-leader-election.md):
several instances run, one is leader, the others stand by.

### 4. A managed scheduler

Let someone else run it: AWS EventBridge Scheduler, Google Cloud Scheduler, Kubernetes CronJobs,
Temporal, Airflow.

✅ Highly available, monitored, and someone else is on call for it.
❌ Cost, and less control.

🚨 **Kubernetes CronJobs are the common choice** and worth knowing precisely. Note the semantics:
they guarantee *at-least-once*, not exactly-once — a CronJob can create two Jobs under certain
failure conditions. `concurrencyPolicy: Forbid` prevents overlapping runs, and `startingDeadlineSeconds`
controls what happens after a missed schedule. Read these settings before relying on them.

---

## Job queues: the execution layer

Once a job is enqueued, the queue handles the hard parts.

**Retries with exponential backoff and jitter.** A failed job retries at 1s, 2s, 4s, 8s, then goes to
a dead-letter queue. Jitter prevents synchronized retry storms.
→ [Retries & Timeouts](../04-distributed-systems/14-retries-and-timeouts.md)

**Priority queues.** Password reset emails should not wait behind a 100,000-item marketing batch.
Either separate queues per priority (simple, and you control worker allocation), or a priority field
(more flexible, risks starving low-priority work).

🚨 **Separate queues by *latency requirement*, not just priority.** The classic failure: one queue
holds both "send OTP" (must be instant) and "generate monthly report" (takes 20 minutes). One long
job blocks the urgent one. **Separate queues, separate worker pools.**

**Concurrency limits.** 500 workers all calling a third-party API that allows 10 requests/second will
get you rate limited and possibly banned. Limit concurrency per job type, not just globally.

**Scheduled/delayed jobs.** "Run this in 3 days" — a reminder, a trial expiry, an abandoned-cart
email. Implemented with a sorted set (Redis `ZADD` with a timestamp score) or a database table
polled by due time.

**Long-running jobs.** A job taking 2 hours needs: heartbeating so the queue doesn't consider it dead
and redeliver it; checkpointing so a failure at 90 minutes doesn't restart from zero; and progress
reporting so someone can see it's alive.

**Tools:** Sidekiq (Ruby), Celery (Python), BullMQ (Node), Que/GoodJob (Postgres-backed), Temporal
(durable workflows), Quartz (Java), Hangfire (.NET).

🚨 **A Postgres-backed job queue is underrated.** `SELECT ... FOR UPDATE SKIP LOCKED` gives you a
correct, transactional job queue in the database you already run — and jobs can be enqueued in the
*same transaction* as your business data, which eliminates the
[dual-write problem](./10-message-queues.md#the-dual-write-problem) entirely. For anything under a
few thousand jobs/second, this is often the right choice.

```sql
-- Atomically claim a job without blocking other workers
SELECT * FROM jobs
WHERE status = 'pending' AND run_at <= now()
ORDER BY priority DESC, run_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

---

## Workflows: when jobs have steps

Some work is a sequence with dependencies, retries at each stage, and compensation on failure:

```
Order placed
  → charge card         (retry 3×; on permanent failure, cancel the order)
  → reserve inventory   (if this fails, refund the card)
  → notify warehouse
  → wait for shipment confirmation (could be days)
  → send tracking email
```

You can build this with chained queue messages, but you'll reinvent state tracking, timeouts,
compensation, and visibility — badly.

**Workflow engines** (Temporal, AWS Step Functions, Airflow, Cadence) handle it properly: durable
execution that survives process restarts, automatic retries per step, compensation on failure, and
long waits measured in days.

🚨 **Temporal's model is worth understanding** because it comes up: you write ordinary sequential
code, and the engine records every step's result. If the process dies, execution resumes from where
it left off by replaying the recorded history. Waiting three days for a webhook is just a line of
code.

**Airflow vs Temporal** — a distinction interviewers sometimes probe: Airflow is DAG-oriented and
built for *scheduled data pipelines* (ETL, batch analytics). Temporal is code-oriented and built for
*long-running business workflows* with complex state. Different problems.

→ [Saga Pattern](../04-distributed-systems/10-saga-pattern.md) — the compensation model behind this

---

## Designing jobs well

**Make them idempotent.** 🚨 The single most important rule. Jobs *will* run twice — retries,
duplicate delivery, a lock that expired, a human re-running it manually. Key every side effect on a
stable business identifier. → [Idempotency](../04-distributed-systems/11-idempotency.md)

**Make them resumable.** A job processing 10 million rows that fails at row 9 million should not
start over. Checkpoint progress:

```python
last_id = load_checkpoint(job_id) or 0
for batch in fetch_batches(after=last_id):
    process(batch)
    save_checkpoint(job_id, batch.last_id)   # commit progress as you go
```

**Make them observable.** Every job should emit: started, completed, duration, items processed, and
errors. 🚨 **And alert when a job *doesn't* run.** A silent failure is worse than a loud one — you
find out from an angry customer three days later. A "dead man's switch" (alert if no completion
signal within N hours) catches this.

**Bound them.** Batch limits, timeouts, and memory ceilings. A job that loads 50 million rows into
memory will find the OOM killer.

**Handle overlap explicitly.** If a job can take longer than its interval, decide: skip this run,
queue it, or run concurrently. Kubernetes calls this `concurrencyPolicy`; make the choice
deliberately rather than discovering it in production.

**Timezone discipline.** 🚨 Schedule in UTC and convert for display. "Every day at 2 a.m. local time"
across DST transitions means the job runs twice one night and zero times another. If business logic
genuinely requires local time (regulatory reporting deadlines), handle the DST cases explicitly and
make the job idempotent so the duplicate run is harmless.

---

## Batch vs streaming

A related decision worth knowing:

| | Batch | Streaming |
| --- | --- | --- |
| Runs | On a schedule | Continuously |
| Latency | Hours | Seconds |
| Efficiency | High (bulk operations) | Lower per item |
| Complexity | Low | Higher |
| Reprocessing | Easy — rerun it | Harder — need replay |
| Use for | Reports, billing, ETL, ML training | Fraud detection, live dashboards, alerts |

🎙️ **The pragmatic answer:** *"I'd start with a batch job every 15 minutes. If the business needs
sub-minute latency we can move to streaming, but batch is dramatically simpler to build, test, and
reprocess when something goes wrong."*

Many "we need real-time" requirements are satisfied by a job running every minute.
→ [Batch vs Stream](../03-data-and-storage/10-batch-vs-stream.md)

---

## ⚖️ Trade-offs

| Decision | Gain | Cost |
| --- | --- | --- |
| Dedicated cron host | Simple | SPOF; doesn't fit autoscaling |
| Distributed lock | Any instance can run it | Locks are unsafe alone; needs idempotency anyway |
| Scheduler + queue | HA, retries, visibility, independent scaling | More components |
| Managed scheduler | No ops burden | Cost, less control |
| DB-backed queue | One less system; transactional enqueue | Throughput ceiling; polling load |
| Workflow engine | Durable multi-step execution | Real learning curve; another platform |
| Batch over streaming | Simpler, cheaper, easy to rerun | Higher latency |

---

## In the real world

- **Kubernetes CronJobs** are the default for containerized workloads, and their at-least-once
  semantics catch people out — the docs are explicit that a job may be created twice, and the fix is
  idempotency, not configuration.
- **Temporal** (originating from Uber's Cadence) exists because Uber had hundreds of long-running,
  multi-step workflows — trip lifecycles, driver onboarding, payment reconciliation — and building
  each one on ad-hoc queue chaining was producing unreliable, unobservable systems.
- **Sidekiq and Celery** are so widely used that their failure modes are near-universal experiences:
  jobs silently failing without alerting, one slow job type starving a shared queue, and memory
  bloat from unbounded batches. All three are avoidable with the design rules above.

---

## 🚨 Interview traps

- **Not addressing the multi-server problem.** "We'll use cron" on a 20-server fleet means 20 runs.
- **Relying on a distributed lock for correctness** instead of idempotency.
- **One queue for everything.** A 20-minute report blocks an OTP email.
- **No alerting on jobs that didn't run.** Silent failure is the worst kind.
- **Jobs that aren't resumable.** Failing at 90% and restarting from zero.
- **Ignoring timezones and DST** in billing or reporting jobs.
- **Reaching for streaming** when a 5-minute batch would do.

---

## 🎙️ Soundbites

- *"With 20 app servers, plain cron runs the job 20 times. I'd use a leader-elected scheduler that
  enqueues a single message, and let the worker fleet execute it."*
- *"The job has to be idempotent regardless — locks expire, deliveries duplicate, and someone will
  re-run it manually. I'd key the invoice on (customer, period) with an upsert."*
- *"Separate queues by latency requirement, not just priority — OTP emails can't sit behind a batch
  of 100,000 marketing sends."*
- *"I'd alert if the nightly job hasn't reported completion by 4 a.m. A job that silently stops
  running is the failure mode you discover from a customer."*
- *"For long jobs, checkpoint progress so a failure at 90% resumes rather than restarts, and
  heartbeat so the queue doesn't redeliver work that's still running."*

---

## 🛠️ Try it

**1. Cause the duplicate-run problem.** Run three instances of a "job" that inserts a row. Watch three
rows appear. Then add a Redis lock and watch it become one. Then set the lock TTL to 2 seconds with a
job that takes 5, and watch duplicates return — that's the GC-pause failure mode, reproduced
deliberately.

**2. Build a Postgres job queue.** It's about 50 lines and genuinely useful:

```sql
CREATE TABLE jobs (
    id BIGSERIAL PRIMARY KEY,
    type TEXT NOT NULL,
    payload JSONB NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    attempts INT NOT NULL DEFAULT 0,
    run_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_jobs_pending ON jobs (run_at) WHERE status = 'pending';
```

Note the [partial index](./07-indexing.md) — it only covers pending jobs, so it stays tiny even as
the table grows. Then implement claiming with `FOR UPDATE SKIP LOCKED` and run several workers
concurrently. Confirm no job is processed twice.

**3. Make it idempotent, then prove it.** Add a unique constraint on a business key and run the same
job twice. Confirm the second run is a no-op rather than a duplicate.

**4. Try a Kubernetes CronJob** with `concurrencyPolicy: Forbid` and a job that runs longer than its
schedule. Watch runs get skipped. Then switch to `Allow` and watch them overlap.

---

## Check yourself

<details>
<summary>1. You have 20 app servers and need a nightly job to run once. What are your options?</summary>

(1) A dedicated cron host — simple but a SPOF and awkward with autoscaling. (2) All servers attempt
it with a distributed lock — no special host, but locks can expire under GC pauses, so the job must
be idempotent anyway. (3) **A leader-elected scheduler that enqueues one message, with the worker
fleet executing it** — the standard answer, giving you HA scheduling plus the queue's retries, DLQ,
and visibility. (4) A managed scheduler (EventBridge, Cloud Scheduler, Kubernetes CronJob) — note
these are at-least-once, so idempotency is still required. In every case, idempotency is the
correctness mechanism; the coordination is an optimization.
</details>

<details>
<summary>2. Why is idempotency more important than the lock?</summary>

Because the lock can fail in ways you can't prevent. A GC pause or CPU starvation longer than the
lock TTL means the lock expires while the holder is still working, and a second instance starts
legitimately. Network partitions, clock skew, and Redis failovers produce the same outcome. Also,
someone will eventually re-run the job manually during an incident. If correctness depends on the
lock, all of those become duplicate-charge incidents. If the job is idempotent — keyed on a stable
business identifier with an upsert or a uniqueness constraint — a duplicate run is a harmless no-op,
and the lock becomes a performance optimization rather than a correctness requirement.
</details>

<details>
<summary>3. Why separate queues by latency requirement?</summary>

Because a shared queue processes in order, so one long job blocks everything behind it. If "send
OTP" (must arrive in seconds) shares a queue with "generate monthly report" (20 minutes), a report
starting just before an OTP request delays the OTP by 20 minutes — and users can't log in. Separate
queues with separate worker pools mean the urgent path has dedicated capacity and predictable
latency. Priority fields within one queue help but don't fully solve it, since a job already in
progress can't be preempted.
</details>

<details>
<summary>4. How do you handle a job that takes 2 hours?</summary>

Four things. **Heartbeat** so the queue's visibility timeout doesn't expire and cause redelivery of
work that's still running (or extend the timeout progressively). **Checkpoint** progress so a failure
at 90 minutes resumes rather than restarts — save the last processed ID and commit it as you go.
**Bound memory** by processing in batches rather than loading everything. **Report progress** so
operators can see it's alive and estimate completion. Also: run it on a dedicated queue and worker
pool so it doesn't block short jobs, and make it idempotent so a resumed run doesn't reprocess
committed work.
</details>

<details>
<summary>5. What goes wrong with "run daily at 2 a.m. local time"?</summary>

Daylight saving transitions. In spring, the clock jumps from 1:59 to 3:00 — 2 a.m. never occurs and
the job doesn't run that day. In autumn, 2 a.m. occurs twice, so a naive scheduler runs the job
twice. For billing, that's duplicate charges. Additional problems: users across timezones expect
"their" 2 a.m.; timezone database updates change offsets; and "local time" is ambiguous for a
distributed fleet. The fix: schedule in UTC, convert only for display, and if business logic genuinely
requires local time (regulatory deadlines), handle the DST edge cases explicitly — and make the job
idempotent so the duplicate autumn run is harmless.
</details>

---

## Further reading

- [Realtime Communication](./20-realtime-communication.md) — next
- [Idempotency](../04-distributed-systems/11-idempotency.md) ⭐
- [Design a Job Scheduler](../12-case-studies/18-job-scheduler.md)
- [Saga Pattern](../04-distributed-systems/10-saga-pattern.md)
