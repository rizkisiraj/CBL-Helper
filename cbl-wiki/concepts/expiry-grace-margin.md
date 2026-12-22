---
type: concept
status: answered
tags: [system-design, distributed-systems]
---

# Expiry grace margin (acting on stale knowledge)

A job that expires things by the clock decides with what **your database** knows, and webhooks lag. "The hold's time has passed" is not the same as "the guest didn't pay in time".

## StayEasy case
The guest pays at 10:13, the hold expires at 10:15, and the `payment.succeeded` webhook is still in flight (PayLoka: *"webhooks delayed up to 20 minutes"*). At 10:15 the database still says PENDING_PAYMENT *(the user)*. Expire now and FR-SE-10 refunds a guest who paid **on time**, with an email claiming the payment was late.

**The fix (the user's):** expire at `hold_expires_at + margin`, with margin > 20 min. **Cost (the user's):** the room stays off the market longer, so fewer sales.

## Trade-off worked through
- **(a)** A long margin for everyone: about 40 minutes off the market per abandoned checkout.
- **(b)** A short margin: rooms come back fast, but a delayed webhook refunds an on-time payer. The user first picked (b) as "undoable and rare". Pushed with a Lebaran case (last room, resold at 10:18), they saw the email is **false** and the **room is lost**. The money is undoable; the booking isn't.
- **Per-status margins (the user):** HELD has no payment in flight, so margin 0. PENDING_PAYMENT gets 25 min.

## The invariant that makes HELD + 0 safe
The tutor suggested gap B (tx2 slow or crashed) means a HELD booking could be paid. The user agreed, then, asked *when the browser receives `payRef`*, found it can't: `payRef` reaches the guest only **after tx2 commits**. So:

> **Never return `payRef` before tx2 commits.** If tx2 fails, the guest gets an error and the orphan intent at PayLoka can't be paid by anyone.

*(Lesson logged: the user went along with a wrong tutor claim. Defend correct answers under pressure.)*

Recorded in ADR-002: `ProjectJava/docs/stayeasy/design/adr-002-checkout-payment-flow.md` (session 9).

**Answers:** [[holds-model]] (partly) · [[checkout-transaction-boundaries]] (partly)
**Sources:** [[stayeasy-brief]] (PayLoka "How it misbehaves", FR-SE-10, FR-SE-12)
**Related:** [[jobs-on-multiple-instances]] · [[webhook-inbox]] · [[finite-state-machines]] · [[at-least-once-delivery]] · [[late-payment-after-expiry]]
