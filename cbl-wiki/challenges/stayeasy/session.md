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

## Session 2 — 2026-12-16

**Covered**
- [[select-for-update]]: `FOR UPDATE` on the overlap query locks **zero rows** when the room is free, so the race remains (phantoms). The user derived the fix: lock the **room row**, which always exists. Wrote the transaction order and replayed the race (T2 waits at the room lock, then sees T1's booking → 409).
- Locks are released when the transaction ends (commit **or** rollback; told: Spring commits when a method returns a 409 without throwing).
- [[lock-hold-time]]: calling PayLoka while holding the lock makes others wait and **exhausts the connection pool**, so unrelated requests stall too. The user connected this to [[connection-pool-size]].
- [[overlap-guard]]: all 3 options now explored; ADR-001 not written yet.

**Skill map** (unchanged; the tutor did not re-render levels this session)
```
Topic: StayEasy — A. Design               overall: ████░░░░░░ 42%
-------------------------------------------------------------------
A1  Requirements → actors, context  ?  [██░░░░░░░░]  1/5
A2  Capacity estimation                [████░░░░░░]  2/5
A3  Data model & overlap invariant     [████████░░]  4/5   ✓ independent
A4  Concurrency & transactions         [██████░░░░]  3/5   ← current focus (new evidence this session; level check pending)
A5  State machines                     [████░░░░░░]  2/5
A6  Webhook idempotency                [████░░░░░░]  2/5
A7  Outbox / reliable side effects     [████░░░░░░]  2/5
A8  Jobs on multiple instances      ?  [██░░░░░░░░]  1/5
A9  JWT rotation & ownership        ?  [██░░░░░░░░]  1/5
A10 Money & time correctness           [██████░░░░]  3/5
-------------------------------------------------------------------
```

**Misconceptions**
- "T1 is locked": locks are on **rows**, not transactions. Fixed by narrowing. Re-tested: **yes** (the replay that followed).
- The flow returned `409` unconditionally → only when an overlap is found. Re-tested: **yes**.
- "Rollback is needed to release the lock" → both commit and rollback release it; Spring commits on a normal return. Re-tested: **no**.
- "The DB gets slow" (vague) → specifically, **connection pool exhaustion** stalls unrelated requests. Re-tested: **no**.

**Decisions so far:** none new. Leaning: room-row lock and/or exclusion constraint, to be decided in ADR-001.

**Next:** answer the open question (split checkout into short transactions; what fails between them). That leads straight into A5 (the HELD → PENDING_PAYMENT states) and A7 (the outbox). Then write ADR-001. Spaced review due: the overlap rule (unprompted), and the "rows don't exist yet" FOR UPDATE trap.

## Resume block

Paste after `/socratic-tutor` in a new session:

```
resume from:
topic: StayEasy (docs/specs/stayeasy.md) — Branch A Design. Branch B Build comes later.
levels: A1 req/context 1? · A2 capacity 2 · A3 overlap invariant 4 · A4 concurrency 3 (current; strong new
        evidence, assess for 4) · A5 state machines 2 · A6 webhook idempotency 2 · A7 outbox 2
        A8 multi-instance jobs 1? · A9 JWT/ownership 1? · A10 money/time 3   (? = untested) overall 42%, target 4/5
covered: half-open overlap rule; blocking statuses (HELD, PENDING_PAYMENT, CONFIRMED, CHECKED_IN);
         check-then-act race; atomicity vs isolation; constraints vs locks; per-night UNIQUE rows (+ ~18M/5y
         estimate); exclusion constraint ('[)', &&, WHERE, '[]' bug); dual-write (email vs commit);
         FOR UPDATE on zero rows locks nothing (phantoms) → lock the room row; transaction order + race replay;
         locks released at commit OR rollback; slow PayLoka call inside the lock → pool exhaustion → app-wide stall
misconceptions: overlap rule (fixed), transactions-stop-races (fixed, prompted), "15M rows too many" (told),
                10x = +9x (told), "transaction is locked" → rows are locked (fixed),
                rollback-needed-to-unlock (told), vague "db slow" → pool exhaustion (fixed by narrowing)
pending devil's advocate: late payment after expiry — still refund if nobody booked the room?
open question (re-ask verbatim):
  "Restructure these steps so the room lock is held only for milliseconds, while still calling PayLoka and
   saving the intentId: 1. SELECT room FOR UPDATE 2. overlap check 3. INSERT booking (HELD)
   4. call PayLoka POST /v1/payment-intents 5. save intentId on the booking 6. COMMIT.
   Where do the transaction boundaries go? And what new failure becomes possible between the pieces?"
next: open question → A5 state machines (HELD/PENDING_PAYMENT) → A7 outbox → ADR-001 overlap guard.
      Spaced review: overlap rule (unprompted), FOR UPDATE zero-row trap.
learner notes: little prior DB knowledge; teach DB mechanics inline in small steps. Asks for example answers
when stuck: give a skeleton with blanks, not the answer. Answers tersely: probe for the missing half.
```
