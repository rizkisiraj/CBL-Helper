---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# How does the database itself prevent overlapping stays? (exclusion constraint on a daterange vs one row per room-night with a unique key vs SELECT … FOR UPDATE)

**Status:** open
**Progress:** rule derived ([[interval-overlap-half-open]]); the race understood ([[check-then-act-race]], [[atomicity-vs-isolation]]); two tool families ([[db-constraints-vs-locks]]); options 1–2 explored ([[per-night-unique-rows]], [[postgres-exclusion-constraint]]). Pending: `SELECT … FOR UPDATE` (what does it lock when zero rows match?), then pick one and write the ADR.

_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
