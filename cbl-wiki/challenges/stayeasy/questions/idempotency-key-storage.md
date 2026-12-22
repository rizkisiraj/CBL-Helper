---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# Where are idempotency keys stored, what do they return on repeat, and when are they deleted?

**Status:** open
**Progress:** for webhooks, dedupe on PayLoka's `eventId` ([[idempotent-webhook-handler]], diagnostic level). Concurrent duplicates handled: `UNIQUE (event_id)` inserted first ([[idempotent-webhook-handler]], answered). Outbound keys decided: refunds keyed on `eventId`, payment intents keyed on booking ID ([[at-least-once-delivery]]). Checkout retry after a gap-A crash: tx1 reuses the guest's own HELD booking (same room and dates, guest from the JWT), a natural key instead of an explicit one ([[idempotent-checkout-retry]], ADR-002). Still open: whether the guest-facing checkout also needs an explicit `Idempotency-Key`, and if so its storage, response replay and TTL.

_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
