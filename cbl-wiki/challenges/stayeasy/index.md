---
type: index
tags: [system-design, database]
challenge: stayeasy
---

# CBL Wiki — StayEasy (homestay booking backend)

**Mode:** Build (design-first) · **Phase:** Design, tutored
**Progress:** 0 / 10 questions answered (9 from the brief + 1 from tutoring) · skill map 42% (A. Design)

[[challenge|→ Challenge, Big Idea & Essential Question]] · [[session|→ Session journal + resume block]] · [[stayeasy-brief|→ Brief]]

## Concepts
**Concurrency & integrity:** [[interval-overlap-half-open]] · [[check-then-act-race]] · [[atomicity-vs-isolation]] · [[db-constraints-vs-locks]] · [[per-night-unique-rows]] · [[postgres-exclusion-constraint]] · [[select-for-update]] · [[lock-hold-time]]
**Async & side effects:** [[dual-write-problem]] · [[idempotent-webhook-handler]] _(draft)_
**Domain:** [[room-ownership-vs-money]]
**Estimation:** [[back-of-envelope-estimation]]

## Design questions (from the brief)
[[overlap-guard]] _(in progress)_ · [[holds-model]] · [[late-payment-after-expiry]] _(in progress)_ · [[price-lock]] · [[refund-rules]] · [[search-freshness]] · [[refund-webhook-ordering]] · [[reconciliation-mismatches]] · [[idempotency-key-storage]] _(in progress)_

## Questions from tutoring
[[checkout-transaction-boundaries]] _(open, next session)_

## Sources
[[stayeasy-brief]] · [[postgresql-docs]]

## Synthesis
_None yet._
