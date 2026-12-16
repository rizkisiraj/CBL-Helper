---
type: concept
status: draft
tags: [system-design]
---

# Idempotent webhook handler

Payment gateways deliver webhooks **at least once**: PayLoka sends 10% twice and some up to 20 minutes late. A handler that does "set CONFIRMED + send email" on every delivery sends the guest 3 emails for 3 deliveries.

The core idea (the user's diagnostic answer): **record each processed `eventId` and skip any event already seen.**

Still to work out in the tutoring (why this note is `draft`):
- Where the `eventId` is stored and *when*: in the same transaction as the state change? What if two duplicates arrive at the same moment (a [[check-then-act-race]] again)?
- How state-machine rules (never move backwards) also guard against late and out-of-order events.
- How long processed IDs are kept.

**Answers:** [[idempotency-key-storage]] (partially)
**Sources:** [[stayeasy-brief]]
**Related:** [[dual-write-problem]] · [[outbox-pattern]]
