---
type: log
tags: [system-design, database]
challenge: stayeasy
---

# Session journal: StayEasy

**Started:** 2026-12-16
**Mode:** Build (design-first) · tutored with `socratic-tutor`
**Brief:** [[stayeasy-brief]] · **Code:** `~/Documents/ProjectsThatWeMade/ProjectJava`

Subskill tree, branch A (Design): A1 requirements → actors/context · A2 capacity estimation · A3 data model and overlap invariant · A4 concurrency and transactions · A5 state machines · A6 webhook idempotency · A7 outbox / reliable side effects · A8 jobs on multiple instances · A9 JWT rotation and ownership · A10 money and time correctness.
Branch B (Build, later): Spring Boot layering · JPA + Flyway · Spring Security · Testcontainers race tests · fake gateway.

## Session 1 — 2026-12-16

**Covered**
- Diagnostic (5 questions): overlap rule, check-then-act race, duplicate webhooks, late payment after hold expiry, email inside `@Transactional`
- [[interval-overlap-half-open]]: derived by negating "separate"; applied as SQL
- [[room-ownership-vs-money]]: which statuses block the room (defended under challenge)
- [[check-then-act-race]] → [[atomicity-vs-isolation]] → [[db-constraints-vs-locks]]
- [[per-night-unique-rows]] with trade-offs, and [[back-of-envelope-estimation]] of its row count
- [[postgres-exclusion-constraint]]: explained `'[)'`, `&&` and `WHERE`; predicted the `'[]'` bug
- [[dual-write-problem]]: why the commit can fail after the email has been sent
- [[idempotent-webhook-handler]] (diagnostic level only)

**Skill map (end of session)**
```
Topic: StayEasy — A. Design               overall: ████░░░░░░ 42%
-------------------------------------------------------------------
A1  Requirements → actors, context  ?  [██░░░░░░░░]  1/5
A2  Capacity estimation                [████░░░░░░]  2/5
A3  Data model & overlap invariant     [████████░░]  4/5   ✓ independent
A4  Concurrency & transactions         [██████░░░░]  3/5   ← current focus
A5  State machines                     [████░░░░░░]  2/5
A6  Webhook idempotency                [████░░░░░░]  2/5
A7  Outbox / reliable side effects     [████░░░░░░]  2/5
A8  Jobs on multiple instances      ?  [██░░░░░░░░]  1/5
A9  JWT rotation & ownership        ?  [██░░░░░░░░]  1/5
A10 Money & time correctness           [██████░░░░]  3/5
-------------------------------------------------------------------
```

**Misconceptions**
- Overlap rule `aStart < bStart AND aEnd < bEnd` → `aStart < bEnd AND bStart < aEnd`. Re-tested: **yes** (SQL, `'[]'` prediction).
- "Transactions stop races" → atomicity ≠ isolation. Re-tested: **yes**, prompted only; re-test unprompted.
- "~15M rows is too many for Postgres" → not with an index. Re-tested: **no**.
- Lebaran 10× counted as roughly +0 extra → it's +9× on top. Re-tested: **no**.

**Decisions so far:** blocking statuses = HELD, PENDING_PAYMENT, CONFIRMED, CHECKED_IN. Overlap guard not chosen yet.

**Next:** finish A4 with the open `SELECT … FOR UPDATE` question (below), compare the 3 options, write ADR-001 (overlap guard) into `ProjectJava/docs/stayeasy/design/`. Then A5 (state machines). Spaced review due: the overlap rule, unprompted.

## Resume block

Paste after `/socratic-tutor` in a new session:

```
resume from:
topic: StayEasy (docs/specs/stayeasy.md) — Branch A Design. Branch B Build comes later.
levels: A1 req/context 1? · A2 capacity 2 · A3 overlap invariant 4 · A4 concurrency 3 (current)
        A5 state machines 2 · A6 webhook idempotency 2 · A7 outbox 2 · A8 multi-instance jobs 1?
        A9 JWT/ownership 1? · A10 money/time 3   (? = untested, assumed)  overall 42%, target 4/5 each
covered: half-open overlap rule (derived + SQL), blocking statuses (HELD, PENDING_PAYMENT, CONFIRMED,
         CHECKED_IN; defended), check-then-act race, atomicity vs isolation, constraints vs locks,
         per-night UNIQUE rows + trade-offs + row estimate (~18M/5y fine), exclusion constraint
         ('[)', &&, WHERE; predicted '[]' bug), dual-write (commit after email can fail;
         email-after-commit loses email; outbox not yet taught)
misconceptions: overlap rule (fixed), transactions-stop-races (fixed, prompted only),
                "15M rows too many" (told, not re-tested), 10x surge = +9x extra (told, not re-tested)
pending devil's advocate: late payment after expiry — still refund if nobody booked the room?
open question (re-ask verbatim):
  "SELECT ... FOR UPDATE on the overlap query. Room R is free for 11–12 Jan and both guests run it
   at the same moment. What rows does each transaction lock, and does T2 wait for T1?"
next: finish A4 → compare 3 overlap options → ADR-001 → A5 state machines. Spaced review: overlap rule.
learner notes: little prior DB knowledge; teach DB mechanics inline in small steps. Asks for example
answers when stuck: give a skeleton with blanks, not the answer.
```
