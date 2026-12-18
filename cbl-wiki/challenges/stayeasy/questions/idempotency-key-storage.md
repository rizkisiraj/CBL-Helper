---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# Where are idempotency keys stored, what do they return on repeat, and when are they deleted?

**Status:** open
**Progress:** for webhooks, dedupe on PayLoka's `eventId` ([[idempotent-webhook-handler]], diagnostic level). Concurrent duplicates handled: `UNIQUE (event_id)` inserted first ([[idempotent-webhook-handler]], answered). Outbound keys decided: refunds keyed on `eventId`, payment intents keyed on booking ID ([[at-least-once-delivery]]). Still open: storage, response replay and TTL for the guest-facing checkout `Idempotency-Key`.

_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
