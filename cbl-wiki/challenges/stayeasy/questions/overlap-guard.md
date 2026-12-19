---
type: question
status: answered
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# How does the database itself prevent overlapping stays? (exclusion constraint on a daterange vs one row per room-night with a unique key vs SELECT … FOR UPDATE)

**Status:** answered (session 6, ADR-001)
**Answer (ADR-001):** an exclusion constraint on a shared [[room-occupancy-table]] that both bookings and host blocks write into. The database guarantees no overlap across both without polluting either table. Every room-releasing transition deletes its occupancy row in the same transaction; ghost rows are caught by reconciliation. Options weighed: [[per-night-unique-rows]], [[postgres-exclusion-constraint]], BLOCKED rows in `booking`, [[select-for-update]] on the room row. ADR: `ProjectJava/docs/stayeasy/design/adr-001-overlap-guard.md`.

_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
