---
type: index
tags: [system-design, database]
challenge: stayeasy
---

# CBL Wiki — StayEasy (homestay booking backend)

**Mode:** Build (design-first) · **Phase:** Design, tutored
**Progress:** 4 / 11 questions answered (9 from the brief + 2 from tutoring) · skill map 64% (A. Design) · deliverables: booking state machine ✓ · ADR-001 overlap guard ✓ · ADR-002 checkout & payment flow ✓ · ADR-003 background jobs ✓

[[challenge|→ Challenge, Big Idea & Essential Question]] · [[session|→ Session journal + resume block]] · [[stayeasy-brief|→ Brief]]

## Concepts
**Concurrency & integrity:** [[interval-overlap-half-open]] · [[check-then-act-race]] · [[atomicity-vs-isolation]] · [[db-constraints-vs-locks]] · [[per-night-unique-rows]] · [[postgres-exclusion-constraint]] · [[select-for-update]] · [[lock-hold-time]] · [[atomic-claim]] · [[room-occupancy-table]]
**Jobs & time:** [[jobs-on-multiple-instances]] · [[expiry-grace-margin]]
**Async & side effects:** [[idempotent-checkout-retry]] · [[audit-log]] · [[dual-write-problem]] · [[idempotent-webhook-handler]] · [[webhook-inbox]] · [[outbox-pattern]] · [[at-least-once-delivery]]
**Domain & lifecycle:** [[room-ownership-vs-money]] · [[finite-state-machines]] · [[property-local-time]]
**Estimation:** [[back-of-envelope-estimation]]

## Design questions (from the brief)
[[overlap-guard]] _(answered: ADR-001)_ · [[holds-model]] _(in progress)_ · [[late-payment-after-expiry]] _(answered)_ · [[price-lock]] · [[refund-rules]] _(in progress)_ · [[search-freshness]] · [[refund-webhook-ordering]] · [[reconciliation-mismatches]] _(in progress)_ · [[idempotency-key-storage]] _(in progress)_

## Questions from tutoring
[[checkout-transaction-boundaries]] _(answered: ADR-002)_ · [[refund-job-multiple-instances]] _(answered: ADR-003)_

## Sources
[[stayeasy-brief]] · [[postgresql-docs]] · [[quartz-docs]]

## Synthesis
_None yet._
