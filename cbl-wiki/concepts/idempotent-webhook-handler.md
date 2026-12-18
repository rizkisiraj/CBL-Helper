---
type: concept
status: answered
tags: [system-design]
---

# Idempotent webhook handler

Payment gateways deliver webhooks **at least once**: PayLoka sends 10% twice and some up to 20 minutes late. A handler that does "set CONFIRMED + send email" on every delivery sends the guest 3 emails for 3 deliveries.

The core idea (the user's diagnostic answer): **record each processed `eventId` and skip any event already seen.**

## Concurrent duplicates (resolved in session 4)
Two copies of `evt_77` hit two instances at once. With "SELECT processed? → process → INSERT processed", both process it (the user: check-then-act). Fix (the user): `UNIQUE (event_id)` on `processed_event`. Order matters (prompted): with the `INSERT` at the end, instance 2 has **already sent the email** before its insert fails. So **insert first, as the claim**, in the same transaction:

```
BEGIN
  INSERT processed_event('evt_77')   ← duplicate fails here → rollback → return 200 "already handled"
  UPDATE booking SET status = 'CONFIRMED'
  INSERT outbox(...)                  ← not "send email": see outbox-pattern
COMMIT
```

Originally open questions (session 1):
- Where the `eventId` is stored and *when*: in the same transaction as the state change? What if two duplicates arrive at the same moment (a [[check-then-act-race]] again)?
- How state-machine rules (never move backwards) also guard against late and out-of-order events.
- How long processed IDs are kept.

**Answers:** [[idempotency-key-storage]] (partially)
**Sources:** [[stayeasy-brief]]
**Related:** [[dual-write-problem]] · [[outbox-pattern]] · [[webhook-inbox]] (what to do when an event matches no booking yet) · [[atomic-claim]] · [[at-least-once-delivery]]
