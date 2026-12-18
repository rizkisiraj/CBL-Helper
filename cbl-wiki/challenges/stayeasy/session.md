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

## Session 5 — 2026-12-18 (A5 state machines)

**Covered**
- [[finite-state-machines]]: exits from HELD (first answer wrong → fixed with a hint) and PENDING_PAYMENT (all three correct, unprompted); late payment on EXPIRED → REFUND_PENDING (recalled); PM devil's advocate ("just confirm if the room is free") → refund anyway: the guest may have booked elsewhere and the brief requires it; out-of-order `payment.failed` after CONFIRMED → ignored because the state decides.
- States table: terminal vs owns-the-room, self-corrected after narrow questions.
- Cancellations: Strict 0 → CANCELLED, else REFUND_PENDING; host cancel → full refund, recorded against the host.
- [[property-local-time]]: check-in guard; 17:30 UTC = 01:30 next day in Bali → allow (the user). A10 → 4.
- `NO_SHOW` state proposed by the user (not in the brief).
- [[at-least-once-delivery]]: refund retry keys. Known failure → new key; unknown outcome (timeout) → same key (both by the user; edge case).
- **Deliverable #1:** `ProjectJava/docs/stayeasy/design/booking-state-machine.md`. The user filled in the States table and rows 1–6; the tutor transcribed the rest from the user's answers at the user's request. Tutor-authored and to be reviewed: audit rows, the answers to the four questions, row 1 inbox side effect, row 10a early-checkout release, `IGNORED_STALE`.

**Skill map (last rendered)**
```
Topic: StayEasy — A. Design               overall: ██████░░░░ 62%
-------------------------------------------------------------------
A1  Requirements → actors, context  ?  [██░░░░░░░░]  1/5
A2  Capacity estimation                [████░░░░░░]  2/5
A3  Data model & overlap invariant     [██████░░░░]  3/5
A4  Concurrency & transactions         [████████░░]  4/5   ✓ independent
A5  State machines                     [████████░░]  4/5   ✓ independent (was 2)
A6  Webhook idempotency                [████████░░]  4/5   ✓ (5 needs a teach-back)
A7  Outbox / reliable side effects     [████████░░]  4/5   ✓ independent
A8  Jobs on multiple instances         [██████░░░░]  3/5
A9  JWT rotation & ownership        ?  [██░░░░░░░░]  1/5
A10 Money & time correctness           [████████░░]  4/5   ✓ independent (was 3)
-------------------------------------------------------------------
```

**Misconceptions**
- "Guest pays → PENDING_PAYMENT" → PENDING_PAYMENT starts when tx2 records the intent; payment → CONFIRMED. Re-tested: **no**.
- "Don't confirm a late payment because re-checking is too complex" → the constraint makes it cheap; the real reasons are the promise to the guest and the brief. Re-tested: **no**.
- Terminal = "final-looking" (CONFIRMED, CHECKED_IN, REFUND_PENDING marked terminal) → terminal = no outgoing transition. Self-corrected: **yes**.
- COMPLETED marked as owning the room (contradicting the session-1 list) → no. Fixed: **yes**.
- Row 6 "release the room" for an EXPIRED booking, and the refund missing → nothing to release; refund via outbox. Fixed: **yes**.

**Decisions so far** (new): `NO_SHOW` state (terminal, no refund, job after `check_out` local); per-property IANA time zone; illegal transitions recorded as `IGNORED_STALE`; refund retries use a new key after a known failure and the same key after an unknown outcome.

**Next:** the learner chooses: A8 (multi-instance jobs, 3/5) or A3 (overlap rule, waiting for an unprompted recall). Then the A6 teach-back for 5/5, gap A, ADR-001/002, A9 and A1/A2 (untested).

## Resume block

Paste after `/socratic-tutor` in a new session:

```
resume from:
topic: StayEasy (docs/specs/stayeasy.md) — Branch A Design. Branch B Build comes later.
levels: A1 req/context 1? · A2 capacity 2 · A3 overlap invariant 3 · A4 concurrency 4 ✓ · A5 state machines 4 ✓
        A6 webhooks 4 ✓ (5 needs teach-back) · A7 outbox 4 ✓ · A8 multi-instance jobs 3 · A9 JWT/ownership 1?
        A10 money/time 4 ✓   (? = untested) overall 62%, target 4/5 each
covered: overlap rule (missed once in review; hook "each starts before the other ends"); blocking statuses; check-then-act;
         atomicity vs isolation; constraints vs locks; per-night rows; exclusion constraint; dual-write; FOR UPDATE zero-row
         trap → lock room row; lock hold time; checkout tx1/PayLoka/tx2; webhook inbox; atomic claim (refund job);
         UNIQUE event_id inserted first; outbox (derived); at-least-once rule "who pays, how much, undoable?";
         booking state machine: exits per state, terminal = no outgoing transition, state decides (not timestamps),
         terminal state is a promise (late payment refunded even if room free), guards on cancel (Strict 0 → CANCELLED),
         host cancel full refund, NO_SHOW added, property-local date guards (17:30 UTC = 01:30 Bali),
         refund retry keys: known failure → new key, unknown outcome → same key
deliverables: docs/stayeasy/design/booking-state-machine.md (done; tutor-written parts still to be reviewed by the learner)
misconceptions: overlap rule (missed in review, not re-tested); "guest pays → PENDING_PAYMENT" (fixed, not re-tested);
                "too complex to re-check" as the reason not to confirm late payments (fixed, not re-tested);
                terminal = final-looking (fixed); COMPLETED owns room (fixed); plus earlier ones (see session.md)
pending: gap A analysis; A6 teach-back (explain idempotency keys to a junior); refund policy percentage table
open question: none. The learner was choosing what's next: A8 (multi-instance jobs) or A3 (overlap rule, unprompted recall).
next: learner's choice → A8 or A3 → A6 teach-back → gap A → ADR-001 (overlap guard), ADR-002 (checkout/webhook/refund).
      Spaced review: overlap rule, FOR UPDATE zero-row trap, atomic claim, PENDING_PAYMENT meaning (all unprompted).
learner notes: little prior DB knowledge; teach mechanics inline in small steps. When stuck asks for a hint or placeholder:
give a skeleton with blanks. Answers tersely: probe for the missing half. Define shorthand before using it. May ask the tutor
to transcribe deliverables once the answers are given; mark tutor-authored parts. Reply in English.
```
