---
type: concept
status: answered
tags: [system-design]
---

# Room ownership and money are separate concerns

In StayEasy, *who owns the room for these nights* and *where the guest's money is* follow separate lifecycles:

- When a confirmed booking is cancelled, it **releases the room immediately**, even though the refund is still `REFUND_PENDING`. A failed refund is fixed by **retrying the refund** (it has its own Refund state machine), not by giving the guest back a room they cancelled.
- When a payment arrives after the hold expired, the booking goes to `REFUND_PENDING`, never `CONFIRMED`. It never owned the room, so it must not block it.

So the blocking statuses for overlap checks are `HELD`, `PENDING_PAYMENT`, `CONFIRMED` and `CHECKED_IN`. The user defended this choice under a devil's-advocate challenge.

**Answers:** [[late-payment-after-expiry]] (partially) · [[overlap-guard]]
**Sources:** [[stayeasy-brief]]
**Related:** [[postgres-exclusion-constraint]] · [[interval-overlap-half-open]] · [[finite-state-machines]] (full state table, NO_SHOW, terminal-state promise)
