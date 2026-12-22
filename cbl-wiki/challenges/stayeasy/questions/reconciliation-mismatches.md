---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# Which reconciliation mismatch types will you detect, and what does each one trigger?

**Status:** open
**Progress:** how the job runs is designed (session 7): claim with `reconciliation_run (run_date)` UNIQUE, misfire = fire now, or catch up every unreconciled date ([[jobs-on-multiple-instances]]). Background on what reconciliation is for: [[audit-log]]. Still open: the mismatch types and what each triggers.


_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
