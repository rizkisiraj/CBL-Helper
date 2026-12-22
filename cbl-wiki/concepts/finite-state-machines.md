---
type: concept
status: answered
tags: [system-design, database]
---

# Finite state machines for business lifecycles

A lifecycle (booking, refund, order) is a set of **states** plus a table of **legal transitions**: *from state + event (+ guard) → to state + side effects*. **Anything not in the table is illegal**, and that one rule handles most late, duplicate and out-of-order events without any timestamp logic.

## Rules worked out on StayEasy
- **Find exits per state.** From `HELD`: tx2 saves `intentId` → `PENDING_PAYMENT`; hold expires → `EXPIRED`. From `PENDING_PAYMENT`: `payment.succeeded` → `CONFIRMED`, `payment.failed` → `PAYMENT_FAILED`, expiry → `EXPIRED`. *(The user; the first answer "guest pays → PENDING_PAYMENT" was fixed with a hint: PENDING_PAYMENT means "an intent exists, waiting for payment", recorded by tx2.)*
- **Terminal = no outgoing transition**, not "a final-looking status". `CONFIRMED`, `CHECKED_IN` and `REFUND_PENDING` are *not* terminal. *(The user corrected these after checking their own rows.)*
- **The state decides, not timestamps.** A late `payment.failed` after `CONFIRMED` is ignored because `CONFIRMED` has no such transition *(the user)*. Implement each transition as an [[atomic-claim]]: `UPDATE … SET status=:to WHERE id=:id AND status=:from`; 0 rows → stale. **Record and skip** (inbox status `IGNORED_STALE`), don't drop *(tutor)*.
- **A terminal state is a promise.** A late payment on an `EXPIRED` booking goes to `REFUND_PENDING`, never `CONFIRMED`, even if the room is still free. The guest was told it expired and may have **booked elsewhere**, and the brief says "refunded automatically and told why" *(the user)*; the locked price has also lapsed *(tutor)*. Re-checking availability would have been cheap (the exclusion constraint re-applies on the status change), so "too complex" wasn't the real reason. See [[room-ownership-vs-money]].
- **One machine per concern.** The booking stays `REFUND_PENDING` while a separate **Refund** record moves `REQUESTED → SENT → SUCCEEDED | FAILED` and retries *(the user: "stays REFUND_PENDING, the refund gets retried")*.
- **Guards** choose between transitions: guest cancel → `REFUND_PENDING` if the policy refund > 0, else `CANCELLED` (e.g. Strict) *(the user)*. Host cancel → always full refund, recorded against the host *(the user)*.
- **The brief can be incomplete.** A `CONFIRMED` booking whose guest never arrives would stay `CONFIRMED` forever. The user added `NO_SHOW` (doesn't own the room, terminal, no refund, set by a job after `check_out`) and recorded it as an assumption.
- **New state from gap A (session 8):** `HELD → CHECKOUT_FAILED` when the PayLoka call returns an error (terminal, doesn't own the room; releases it in the same transaction). Not `EXPIRED`, because the status should say what really happened *(the user)*. See [[idempotent-checkout-retry]]. Not yet added to the deliverable file.

Full table: `ProjectJava/docs/stayeasy/design/booking-state-machine.md` (the first design deliverable).

**Answers:** [[late-payment-after-expiry]] · [[refund-rules]] (partially)
**Sources:** [[stayeasy-brief]] (§04 lifecycles)
**Related:** [[atomic-claim]] · [[room-ownership-vs-money]] · [[outbox-pattern]] · [[property-local-time]] · [[at-least-once-delivery]]
