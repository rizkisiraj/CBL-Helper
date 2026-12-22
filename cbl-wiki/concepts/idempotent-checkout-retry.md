---
type: concept
status: answered
tags: [system-design, distributed-systems, database]
---

# Idempotent checkout retry (resume your own hold)

When a multi-step request dies halfway, the guest's natural move is to **retry**. If the first attempt left state behind, the retry must **continue** that state, not collide with it.

## StayEasy: gap A (after tx1 commits, before PayLoka replies)
The checkout split is tx1 (lock, check, INSERT HELD) → PayLoka → tx2 ([[lock-hold-time]]). If it fails in gap A:
- The booking is **HELD with no intent**, the guest gets an error, and no money can move because `payRef` only goes out after tx2 ([[expiry-grace-margin]]) *(the user)*.
- First answer: "expires harmlessly". **Not quite:** the guest clicks Book again, and the retry's tx1 hits **their own** HELD booking → **409** *(the user)*. They're locked out of the room for 15 minutes, and someone else can take it meanwhile.

Two places to fix it:

| Moment | Fix | Survives a crash? |
|---|---|---|
| 1. PayLoka returns an error | new transition `HELD → CHECKOUT_FAILED` + delete the `room_occupancy` row in the same transaction *(the user)* | **no**: no code runs after a crash *(the user)* |
| 2. The retry arrives | tx1 finds a HELD booking with the **same guest, room and dates** → **reuse it** instead of 409 *(the user, after a narrowing question)* | **yes** |

- **Why a new status, not EXPIRED:** EXPIRED says "the hold timed out" when really PayLoka failed *(the user)*. The honest status helps admins handling "I couldn't book" and lets you count PayLoka failures separately from abandoned carts (observability). *(The tutor first said "audit trail and reconciliation", then corrected it: no money moves here, so neither would see it.)*
- **Retry after an unknown outcome:** the crash may have happened after PayLoka created an intent. Intent creation is **idempotent, keyed on the booking ID**, so the retry gets the same intent back *(the user, recalled unprompted)*. Needs `Idempotency-Key` on intents in `fake-payloka`.
- **"Same guest" comes from the JWT,** because a `guestId` in the body can be spoofed *(the user)*.
- **Worst case:** the guest never retries, so the hold expires at margin 0. 15 minutes of blocked room, no money involved.

Recorded in ADR-002: `ProjectJava/docs/stayeasy/design/adr-002-checkout-payment-flow.md` (session 9).

**Answers:** [[checkout-transaction-boundaries]]
**Sources:** [[stayeasy-brief]]
**Related:** [[lock-hold-time]] · [[webhook-inbox]] · [[at-least-once-delivery]] · [[finite-state-machines]] · [[expiry-grace-margin]] · [[audit-log]]
