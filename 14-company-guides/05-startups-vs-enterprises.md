# Startups vs Enterprises

> Beyond geography and scale, the *kind* of company — a scrappy startup versus a large enterprise — changes
> what interviewers value and what the job is like day to day. This chapter helps you read that axis, tailor
> your interview approach, and choose environments that fit you.

**Prerequisites:** [Company Tiers](./01-company-tiers.md)
**Time to read:** ~11 minutes

---

## A different axis

Tiers measure *scale and formality*; this chapter measures *company stage and culture*, which cuts across
tiers. A startup and an enterprise can both be "Tier 2," but they interview and operate very differently. 🚨
**Knowing which you're facing lets you emphasize the right things.**

---

## What each values in the interview

```mermaid
flowchart LR
    S[Startup<br/>breadth, pragmatism, ship it] 
    E[Enterprise<br/>depth, rigor, reliability]
```

### Startups (early to growth stage)
🚨 **They value breadth, pragmatism, and the ability to ship.**
- **Practical, buildable design** over theoretical scale — "how would you build *this* feature *next
  week*," not "design Google." They often can't afford over-engineering.
- **Breadth / full-stack-ish** — you may touch frontend, backend, infra, DB. Show you can wear many hats.
- **Pragmatism & trade-offs toward simplicity** — 🚨 they *love* "start with a monolith and a managed DB;
  don't add Kafka until we need it." Over-engineering is a *negative* signal.
- **Ownership & speed** — can you take ambiguity and ship something that works?
- **Culture fit** — small teams; every hire matters.

### Enterprises (large, established companies)
🚨 **They value depth, rigor, reliability, and process.**
- **Robust, maintainable design** — reliability, security, compliance, long-term maintainability matter more
  than moving fast.
- **Depth in your specialty** — they hire for defined roles; deep expertise is valued.
- **Process awareness** — testing, CI/CD, code review, documentation, working within larger systems and
  teams.
- **Scale and stability** — existing large systems; designing for reliability and gradual evolution
  ([strangler fig](../05-architecture-patterns/10-strangler-fig.md), zero-downtime migrations).
- **Structured process** — more formal rounds, clearer role definitions.

---

## Tailoring your design approach

| In a design round… | At a startup, emphasize | At an enterprise, emphasize |
| --- | --- | --- |
| **Complexity** | The *simplest* thing that works; avoid over-engineering | Robustness, edge cases, maintainability |
| **Scale** | "Scale when we need to"; pragmatic staging | Designing for known large scale + reliability |
| **Tech choices** | Managed services, boring tech, ship fast | Proven, secure, compliant, maintainable choices |
| **Breadth vs depth** | Show breadth; you'll touch everything | Show depth in the relevant area |
| **Trade-offs** | Toward speed and simplicity | Toward reliability and long-term cost |

🚨 **The same question gets a different *emphasis*.** "Design a URL shortener" at a startup: "single service,
managed Postgres, add a cache when reads grow — ship it." At an enterprise: "here's the reliability story,
the failure handling, the security, the migration path." Read the room.

---

## Day-to-day (to choose what fits you)

- **Startup:** broad scope, fast iteration, high ownership and impact, ambiguity, wear many hats, less
  process, higher risk/variance, potentially high upside. Great for learning breadth fast.
- **Enterprise:** defined role, deeper specialization, more stability and structure, bigger existing
  systems, more process, clearer growth ladders, lower variance. Great for depth and stability.

Neither is better — 🚨 **it's a fit question.** Early-career, a startup can teach you a *lot* fast (you touch
everything); an enterprise can give strong fundamentals, mentorship, and stability. Know what you want and
signal accordingly.

---

## Signaling fit in interviews

- **For startups:** show pragmatism ("I'd start simple"), breadth, ownership, and enthusiasm for ambiguity
  and building. 🚨 Demonstrating you *won't* over-engineer is a strong signal.
- **For enterprises:** show rigor, depth, reliability-mindedness, awareness of testing/security/process, and
  ability to work within larger systems and teams.
- **Everywhere:** the [framework](../11-interview-framework/01-the-framework.md) still applies — you just
  dial the emphasis.

---

## 🚨 Common pitfalls

- **Over-engineering at a startup** — proposing microservices + Kafka + k8s for an MVP reads as poor
  judgment. Match complexity to stage.
- **Under-engineering at an enterprise** — hand-waving reliability, security, and maintainability where they
  matter most.
- **Ignoring the stage** — giving the same canned answer regardless of company culture.
- **Choosing on hype, not fit** — pick the environment that matches how you want to work and grow.

---

## 🛠️ Try it

**1. Redo one design for both audiences.** Take the URL shortener; give the startup pitch (simplest thing
that ships) and the enterprise pitch (reliability, security, migration). Feel how the emphasis shifts.

**2. Practice the "start simple, scale later" narrative.** For any design, be able to state the MVP version
*and* the scaling path. Startups want the former front-and-center; enterprises want the latter's rigor.

**3. Clarify your own fit.** Write down whether you want breadth+speed+ownership (startup) or
depth+stability+structure (enterprise) right now — and target accordingly.

---

## Further reading

- [Monolith vs Microservices](../05-architecture-patterns/01-monolith-vs-microservices.md) — the "don't over-engineer" lesson
- [Anti-Patterns](../05-architecture-patterns/12-anti-patterns.md) — over-engineering as a negative signal
- [Behavioral Round](./06-behavioral-round.md) — culture-fit signaling
