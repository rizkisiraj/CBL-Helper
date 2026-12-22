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

## Session 6 — 2026-12-19 (A3 overlap invariant + ADR-001)

**Covered**
- Cold recall of the overlap rule inside a search query (SQL skeleton given at the user's request) → containment-only again. Recovered via a test case, then the method with a hint (see [[interval-overlap-half-open]]).
- Status list rebuilt from the States table (the user).
- SQL slips fixed by the tutor at the user's request: `FROM room r`, single vs double quotes, column names, the closing paren (noted in [[sql-basics]]).
- Blocked dates in search: a second `NOT EXISTS` (the user).
- Write-side guarantee: "the constraint stops a block overlapping a booking" (wrong) → constraints are table-local (the user, after a narrow question) → fixes: room-row lock in both paths, BLOCKED rows in booking with their trade-offs (the user); shared table (tutor). See [[room-occupancy-table]].
- **ADR-001 decided by the user:** exclusion constraint on `room_occupancy`. Consequences: same-transaction delete, ghost occupancy, crash between split transactions = atomicity (the user); reconciliation check (tutor).
- **Deliverable #2:** `ProjectJava/docs/stayeasy/design/adr-001-overlap-guard.md`, written by the tutor from the user's answers. Tutor-authored: the schema sketch and the reconciliation mitigation.

**Skill map (last rendered: unchanged this session)**
```
Topic: StayEasy — A. Design               overall: ██████░░░░ 62%
-------------------------------------------------------------------
A1  Requirements → actors, context  ?  [██░░░░░░░░]  1/5
A2  Capacity estimation                [████░░░░░░]  2/5
A3  Data model & overlap invariant     [██████░░░░]  3/5   (data modeling strong; formula recall fails cold)
A4  Concurrency & transactions         [████████░░]  4/5   ✓ independent
A5  State machines                     [████████░░]  4/5   ✓ independent
A6  Webhook idempotency                [████████░░]  4/5   ✓ (5 needs a teach-back)
A7  Outbox / reliable side effects     [████████░░]  4/5   ✓ independent
A8  Jobs on multiple instances         [██████░░░░]  3/5
A9  JWT rotation & ownership        ?  [██░░░░░░░░]  1/5
A10 Money & time correctness           [████████░░]  4/5   ✓ independent
-------------------------------------------------------------------
```

**Misconceptions**
- Overlap rule recalled as containment only (**third time**, same shape) → the method with a hint works. Re-tested: **no**. Next review: ask for the *method* first, then the formula.
- "The exclusion constraint on booking stops a block overlapping" → constraints only see their own table. Fixed: **yes**.
- Status list `HELD, COMPLETED` → `HELD, PENDING_PAYMENT, CONFIRMED, CHECKED_IN` (from the States table). Fixed: **yes**.
- Double quotes for text in SQL → single quotes; double quotes = identifiers. Told; re-tested: **no**.

**Decisions so far** (new): ADR-001: exclusion constraint on a shared `room_occupancy` table, with deletes in the same transaction as each room-releasing transition.

**Next:** the learner chooses: A8 (multi-instance jobs; needed for ADR-002) or the A6 teach-back. Then gap A, ADR-002, A9, A1/A2. A3 cold recall again later (method first).

## Session 7 — 2026-12-21 (A8 multi-instance jobs)

**Covered**
- Spaced review, overlap method asked first ([[interval-overlap-half-open]]): first answer "check-then-act" (wrong idea). Then solved the "before" case, wrote separate with a before/after skeleton (hint), named "negate it" and wrote the conflict condition. Explained OR → AND in words: "not before and not after".
- [[jobs-on-multiple-instances]]: expiry job on 2 instances is harmless only with a status condition (skeleton; first answer `status = 'PENDING_PAYMENT'` missed HELD, fixed to `IN ('HELD','PENDING_PAYMENT')`). Side effects only when the row count is 1 (**unprompted**). Expiry vs `payment.succeeded` race: the loser waits for the row lock, re-checks WHERE, gets 0 rows (**unprompted**); expiry winning → row 6.
- [[expiry-grace-margin]]: the job acts on stale knowledge, since the webhook can lag (the user). Margin > 20 min, cost = unsellable room time (the user). Picked a short margin first; the Lebaran case showed a false email and a lost room. Per-status margins: HELD 0, PENDING_PAYMENT 25 min (the user). Tutor's gap-B edge case was wrong; the user found the `payRef`-after-tx2 invariant when asked.
- Batch claim: `reconciliation_run (run_date)` UNIQUE, inserted first (the user, transferred from `processed_event`). Quartz clustering = convenience; JDBC store = misfire handling. Missed `@Scheduled` run is lost (the user). Misfire: expiry skip, reconciliation fire now (the user, after one narrowing question). Tutor added: reconcile every date without a run row.

**Skill map (last rendered)**
```
Topic: StayEasy — A. Design               overall: ██████░░░░ 64%
-------------------------------------------------------------------
A1  Requirements → actors, context  ?  [██░░░░░░░░]  1/5
A2  Capacity estimation                [████░░░░░░]  2/5
A3  Data model & overlap invariant     [██████░░░░]  3/5   (method works with a hint)
A4  Concurrency & transactions         [████████░░]  4/5   ✓ independent
A5  State machines                     [████████░░]  4/5   ✓ independent
A6  Webhook idempotency                [████████░░]  4/5   ✓ (5 needs a teach-back)
A7  Outbox / reliable side effects     [████████░░]  4/5   ✓ independent
A8  Jobs on multiple instances         [████████░░]  4/5   ✓ independent (was 3)
A9  JWT rotation & ownership        ?  [██░░░░░░░░]  1/5
A10 Money & time correctness           [████████░░]  4/5   ✓ independent
-------------------------------------------------------------------
```

**Misconceptions**
- Overlap method answered as "check-then-act" (confusing the race with the overlap test) → method recovered with a before/after hint. Re-tested: **no**.
- Expiry WHERE `status = 'PENDING_PAYMENT'` only → HELD never expires; `IN ('HELD','PENDING_PAYMENT')`. Fixed: **yes**.
- Short margin "undoable and rare" → money is undoable, the lost room and false email aren't. Fixed: **yes** (per-status margins).
- Went along with a wrong tutor claim (HELD can be paid) → `payRef` only after tx2. Self-corrected when asked: **yes**. Watch: defend correct answers under pressure.
- "Duplicate external calls" as clustering's benefit → the claim already prevents them. Told; re-tested: **no**.

**Decisions so far** (new, for ADR-002)
- Every job is safe to run twice: per-row jobs use a conditional UPDATE + row count; batch jobs insert `reconciliation_run` with `UNIQUE (run_date)` first.
- Expiry margins: HELD `hold_expires_at + 0`; PENDING_PAYMENT `hold_expires_at + 25 min`. Accepted cost: ~40 min off-market for guests who reached payment.
- Invariant: `payRef` is returned only after tx2 commits.
- Quartz: clustering for convenience, JDBC store for misfires. Misfire: expiry skip; reconciliation fire now (or catch up all unreconciled dates).

**Next:** the learner chooses: ADR-002 (checkout/webhook/refund/jobs; tutor transcribes) or the A6 teach-back. Then gap A, A9, A1/A2. Spaced review: overlap method (cold, method only), constraints are table-local, FOR UPDATE zero-row trap.

## Session 8 — 2026-12-22 (gap A)

**Covered**
- Gap A (after tx1, before PayLoka): HELD with no intent, guest gets an error, no money at risk (the user). "Expires harmlessly" → the retry hits the guest's **own** hold → 409 (the user, when asked to walk through tx1).
- Moment 1 (clean PayLoka error): "change status" → `CHECKOUT_FAILED` + delete `room_occupancy` in the same transaction (the user; first said EXPIRED, then saw it would misreport the cause). Doesn't run after a crash (the user).
- Moment 2 (retry): left blank first ("idk"); after a narrowing question: reuse the guest's own HELD booking instead of 409 (the user). See [[idempotent-checkout-retry]].
- Intent creation idempotent on booking ID: recalled **unprompted** (spaced review of [[at-least-once-delivery]]).
- "Same guest" from the JWT, because the body can be spoofed (the user). First A9 data point.
- The user asked what the audit log and reconciliation are for → explained ([[audit-log]]). The tutor corrected its own earlier claim that they'd notice `CHECKOUT_FAILED`: no money moves, so the reason is observability.

**Skill map**: unchanged (64%). Gap A applied A4, A5, A8, all already at 4. A9 has one good answer; not enough to raise it.

**Misconceptions**
- Gap A "expires harmlessly" → the guest's retry collides with their own hold. Fixed: **yes**.
- Reusing `EXPIRED` for a PayLoka failure → misreports the cause; new `CHECKOUT_FAILED`. Fixed: **yes**.
- Moment 2 left blank → needed "whose booking is it?" to see reuse. Re-tested: **no**.

**Decisions so far** (new, for ADR-002)
- New transition `HELD → CHECKOUT_FAILED` (terminal, doesn't own the room) on a clean PayLoka error, releasing `room_occupancy` in the same transaction. **Not yet added to** `booking-state-machine.md`.
- Checkout retry: tx1 reuses the guest's own HELD booking with the same room and dates; guest identity from the JWT.
- `Idempotency-Key` on payment intents (booking ID) in `fake-payloka`, as well as on refunds.

**Next:** ADR-002 (checkout, webhook inbox, refunds, jobs, expiry margins, gap A), with the tutor transcribing section by section. Then A9, A1/A2. Spaced review: overlap method (cold), constraints are table-local, FOR UPDATE zero-row trap.

## Session 9 — 2026-12-22 (ADR-002 + ADR-003, continued after the Session 8 sync)

**Covered**
- The user asked what an ADR is → explained (one decision: context, options, decision, consequences; never edited, superseded instead).
- **ADR-002 (checkout and payment flow)**, filled section by section from blanks: context (the two never-happens; the lock → **pool exhaustion, unrelated requests stall**, after a probe; duplicated / delayed / late webhooks); options (one tx → pool exhaustion; split → gaps; direct webhook handling → unmatched lost, duplicates send two emails; inbox → table + matching); decision rules recalled from cues (reuse own hold, inbox, payRef after tx2, margins 0 / 25 min); consequences (~40 min off market; inbox + matching to build). See [[webhook-inbox]], [[idempotent-checkout-retry]], [[expiry-grace-margin]].
- **ADR-003 (background jobs)** from blanks + hints: options costed (no coordination → double refund; clustering only → crash re-run refunds again; claims only → forgotten claim, wasted runs); decision rules filled **from vault notes (open-book)**; consequences (every new job needs a claim; `QRTZ_*` via Flyway). See [[jobs-on-multiple-instances]].
- `CHECKOUT_FAILED` added to `booking-state-machine.md` (row 14, States table, release list, Assumptions; tutor-transcribed).

**Skill map**: unchanged (64%). Writing up decisions already made; recall from cues and notes is practice, not a level check.

**Misconceptions**
- Duplicate webhooks "lost" under direct handling → they're *handled twice* (two emails); double confirmation is already blocked by the conditional UPDATE. Fixed: **yes**.
- Decision rules for ADR-003 not recalled; looked up in the vault. Re-test cold: **no** (refund job order, batch claim).

**Decisions so far** (new): ADR-002 and ADR-003 accepted. Open, for the failure-mode table: how long before a `REFUNDING` row counts as stuck.

**Next:** A9 (JWT rotation and ownership; untested, one good answer so far). Then A1/A2, A6 teach-back, A3 cold recall. Spaced review (no notes): refund job order, batch claim, overlap method, constraints are table-local.

## Resume block

Paste after `/socratic-tutor` in a new session:

```
resume from:
topic: StayEasy (docs/specs/stayeasy.md) — Branch A Design. Branch B Build comes later.
levels: A1 req/context 1? · A2 capacity 2 · A3 overlap invariant 3 (modeling strong; method needs a hint to start)
        A4 concurrency 4 ✓ · A5 state machines 4 ✓ · A6 webhooks 4 ✓ (5 needs teach-back) · A7 outbox 4 ✓
        A8 multi-instance jobs 4 ✓ · A9 JWT/ownership 1? (1 good answer: identity from JWT, not body) · A10 money/time 4 ✓
        (? = untested) overall 64%, target 4/5
covered: overlap rule (separate → negate); check-then-act; atomicity vs isolation; constraints vs locks; exclusion
         constraint (table-local!); dual-write; FOR UPDATE zero-row trap; lock hold time → pool exhaustion; checkout
         tx1/PayLoka/tx2; webhook inbox; atomic claim; outbox; at-least-once; booking state machine; room_occupancy;
         multi-instance jobs + misfires; expiry grace margin; gap A (CHECKOUT_FAILED, reuse own hold); audit log vs
         reconciliation (explained only); what an ADR is
deliverables (docs/stayeasy/design/, all partly tutor-transcribed with tutor parts marked; learner to review):
         booking-state-machine.md (now with row 14 CHECKOUT_FAILED) · adr-001-overlap-guard.md ·
         adr-002-checkout-payment-flow.md · adr-003-background-jobs.md
open design item: how long before a REFUNDING row counts as stuck (failure-mode table)
misconceptions: overlap method answered "check-then-act" (not re-tested); ADR-003 rules looked up in notes, not recalled
                (re-test cold); agrees with confident wrong claims (push back on purpose sometimes); SQL quotes (told)
pending: A6 teach-back; refund policy percentage table; remaining brief questions (holds model, price lock,
         search freshness, refund webhook ordering, reconciliation mismatch types, idempotency-key storage)
resources: DDIA, System Design Primer. Quartz docs Tutorial Lesson 4 (misfires) recommended, optional, not read.
pending reading: none awaiting an explain-back.
open question: none. Next step agreed: start A9 (JWT rotation & ownership).
next: A9 → A1/A2 → A6 teach-back → A3 cold recall. Spaced review (no notes, unprompted): refund job order
      (claim UNMATCHED → REFUNDING → PayLoka outside tx → REFUNDED), batch claim reconciliation_run UNIQUE(run_date),
      overlap METHOD (cold), constraints are table-local, FOR UPDATE zero-row trap.
learner notes: little prior DB knowledge; teach mechanics inline in small steps. Asks for placeholders/skeletons and
"hints" / "an example": give blanks plus one-word cues, or fill ONE line as a model. Answers tersely and often skips
the second half of a question: probe for it. Says "I have bad memory": reassure briefly, give cues, never the answer.
Weak SQL syntax, so don't penalize logic for it. Asks the tutor to transcribe deliverables once the answers are
given; mark tutor-authored parts. Reply in English.
```
