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

## Session 3 — 2026-12-17 → 2026-12-18

**Covered**
- Spaced review: overlap rule applied to a host block. Recalled wrongly (containment only), then re-derived correctly → A3 lowered 4 → 3. See [[interval-overlap-half-open]].
- [[lock-hold-time]]: the user restructured checkout unprompted: tx1 (lock, check, INSERT HELD, commit) → PayLoka outside any transaction → tx2 (save intentId). The tutor explained what "tx1/tx2" means after the user asked.
- Gap B analysis, step by step: booking HELD with no intentId; the webhook matches nothing; at +15 min the hold expires while the guest has paid → "charged without a booking".
- `merchantRef = bookingId` (the user's idea) checked against the contract: the webhook doesn't return it.
- Immediate refund of unmatched payments (the user's idea) → devil's advocate showed a slow tx2 makes it refund a valid booking that then expires.
- [[webhook-inbox]]: "save it somewhere else" (the user) → events table; tx2 applies unmatched events (the user); a scheduled job refunds after the hold expires (the user); the tutor added hold + margin, the reconciliation backstop and the name "inbox".

**Skill map (last rendered)**
```
Topic: StayEasy — A. Design               overall: ████░░░░░░ 44%
-------------------------------------------------------------------
A1  Requirements → actors, context  ?  [██░░░░░░░░]  1/5
A2  Capacity estimation                [████░░░░░░]  2/5
A3  Data model & overlap invariant     [██████░░░░]  3/5
A4  Concurrency & transactions         [████████░░]  4/5   ✓ independent (was 3)
A5  State machines                     [████░░░░░░]  2/5
A6  Webhook idempotency                [██████░░░░]  3/5   (was 2: unmatched events, inbox)
A7  Outbox / reliable side effects     [████░░░░░░]  2/5
A8  Jobs on multiple instances      ?  [██░░░░░░░░]  1/5   ← next
A9  JWT rotation & ownership        ?  [██░░░░░░░░]  1/5
A10 Money & time correctness           [██████░░░░]  3/5
-------------------------------------------------------------------
```

**Misconceptions**
- Block-conflict rule recalled as containment only → re-derived via the "separate, then negate" method. Re-tested: **no** (A3 goes back to 4 after the next unprompted recall).
- Assumed `merchantRef` comes back in the webhook → checked the contract; it doesn't. Re-tested: **n/a**.
- Refund unmatched payments immediately → too early; store, match later, refund after hold + margin. Re-tested: **no**.
- "Booking gets cancelled because it was refunded" → nothing moves it; it just expires. Fixed by narrowing.

**Decisions so far:** checkout = tx1 / external call / tx2; webhooks are stored before processing (inbox); unmatched payments are refunded only after hold + margin by a job, with nightly reconciliation as backstop.

**Next:** open A8 question below (refund job on 2 instances → double refund?). Then gap A, A5 state machines, A7 outbox, and ADR-001 (overlap guard) + ADR-002 (checkout/webhook flow). Spaced review due: overlap rule (unprompted), FOR UPDATE zero-row trap.

## Session 4 — 2026-12-18 (continued after the Session 3 sync)

**Covered**
- [[atomic-claim]]: refund job on 2 instances → double refund (the user); named check-then-act (hint); `FOR UPDATE` works because the row exists (hint); "no slow calls inside the lock" recalled **unprompted**; restructured to claim → PayLoka → REFUNDED (the user); filled in the conditional-UPDATE skeleton and explained why the loser gets 0 rows (the user).
- Stuck `REFUNDING` + retry: the user noticed a *slow* PayLoka also triggers repeated refunds; fix = Idempotency-Key = eventId (the user).
- [[idempotent-webhook-handler]] (now answered): concurrent duplicate webhooks → `UNIQUE (event_id)` (the user); insert it **first**, as the claim (prompted).
- [[outbox-pattern]]: derived by the user ("insert an email row in an outbox table, job sends it"); duplicate email after a crash is acceptable because the brief says at-least-once (the user).
- [[at-least-once-delivery]]: no exactly-once across systems (taught); rule "who pays, how much, undoable?" (the user's SMS and payment-intent reasoning; condensed by the tutor).
- Started A5: open question below.

**Skill map (last rendered)**
```
Topic: StayEasy — A. Design               overall: █████░░░░░ 54%
-------------------------------------------------------------------
A1  Requirements → actors, context  ?  [██░░░░░░░░]  1/5
A2  Capacity estimation                [████░░░░░░]  2/5
A3  Data model & overlap invariant     [██████░░░░]  3/5
A4  Concurrency & transactions         [████████░░]  4/5   ✓ independent
A5  State machines                     [████░░░░░░]  2/5   ← next
A6  Webhook idempotency                [████████░░]  4/5   ✓ independent (was 3)
A7  Outbox / reliable side effects     [████████░░]  4/5   ✓ independent (was 2)
A8  Jobs on multiple instances         [██████░░░░]  3/5   (was 1)
A9  JWT rotation & ownership        ?  [██░░░░░░░░]  1/5
A10 Money & time correctness           [██████░░░░]  3/5
-------------------------------------------------------------------
```

**Misconceptions**
- Dedupe `INSERT` placed at the end of the handler → it must be the first step (the claim). Re-tested: **no**.
- Rule "if a duplicate costs money, use idempotency" → refined to "who pays, how much, can it be undone". Applied immediately to two cases; re-tested later: **no**.
- Needed hints for: naming check-then-act, seeing that `FOR UPDATE` works when the row exists. Re-tested: **no**.

**Decisions so far** (new)
- Refund job: atomic claim `UNMATCHED → REFUNDING`, PayLoka outside any transaction, then `REFUNDED`; stuck rows retried with **Idempotency-Key = eventId** (add the header to `fake-payloka`).
- Payment-intent creation is idempotent, keyed on booking ID.
- Webhook dedupe: `processed_event` with `UNIQUE (event_id)`, inserted first in the same transaction.
- Notifications go through an outbox, at-least-once; duplicate emails accepted.

**Next:** A5 open question (events out of HELD) → full booking state diagram → gap A → ADR-001 (overlap guard), ADR-002 (checkout/webhook/refund flow). Spaced review due: overlap rule (unprompted), FOR UPDATE zero-row trap, atomic claim (unprompted).

## Resume block

Paste after `/socratic-tutor` in a new session:

```
resume from:
topic: StayEasy (docs/specs/stayeasy.md) — Branch A Design. Branch B Build comes later.
levels: A1 req/context 1? · A2 capacity 2 · A3 overlap invariant 3 · A4 concurrency 4 ✓ · A5 state machines 2 (current)
        A6 webhooks 4 ✓ · A7 outbox 4 ✓ · A8 multi-instance jobs 3 · A9 JWT/ownership 1? · A10 money/time 3
        (? = untested) overall 54%, target 4/5 each
covered: overlap rule (missed once in review; hook "each starts before the other ends"); blocking statuses; check-then-act;
         atomicity vs isolation; constraints vs locks; per-night UNIQUE rows; exclusion constraint; dual-write;
         FOR UPDATE zero-row trap → lock room row; lock hold time → pool exhaustion; checkout tx1 / PayLoka / tx2;
         gap B → webhook inbox (store, tx2 matches, job refunds after hold + margin, nightly reconciliation);
         refund job on 2 instances → atomic claim UNMATCHED→REFUNDING (conditional UPDATE, rows==1), PayLoka outside tx,
         stuck REFUNDING retried with Idempotency-Key = eventId; concurrent duplicate webhooks → UNIQUE event_id
         inserted FIRST; outbox (derived by learner); at-least-once, no exactly-once; rule "who pays, how much,
         undoable?" (SMS ok, payment-intent needs idempotency keyed on booking id)
misconceptions: overlap rule (missed in review, not re-tested), transactions-stop-races (fixed), "15M rows too many"
                (told), 10x = +9x (told), "transaction is locked" (fixed), rollback-needed-to-unlock (told), immediate
                refund of unmatched payment (fixed), dedupe insert at end → first (prompted), "costs money" rule → refined
pending: devil's advocate on late payment after expiry (refund even if nobody booked?); gap A analysis
open question (re-ask verbatim):
  "A booking is in HELD. List every event that can move it out of HELD, and which state each event moves it to.
   Think about guests, PayLoka and your jobs."
next: A5 (all transitions, illegal ones, "never backwards") → state diagram deliverable → gap A → ADR-001, ADR-002.
      Spaced review: overlap rule, FOR UPDATE zero-row trap, atomic claim (all unprompted).
learner notes: little prior DB knowledge; teach mechanics inline in small steps. When stuck asks for a hint or
placeholder: give a skeleton with blanks. Answers tersely: probe for the missing half. Define shorthand before using it.
Reply in English.
```
