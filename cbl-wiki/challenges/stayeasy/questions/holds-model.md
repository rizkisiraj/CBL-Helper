---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# Is a hold a booking row in status HELD, or a separate table? How does the expiry job find holds cheaply?

**Status:** open
**Progress:** the expiry job side is designed (session 7): conditional `UPDATE … WHERE status IN ('HELD','PENDING_PAYMENT')`, safe on two instances ([[jobs-on-multiple-instances]]); per-status margins, HELD + 0 and PENDING_PAYMENT + 25 min ([[expiry-grace-margin]]). Still open: hold as a booking row vs a separate table, and the index that makes the expiry query cheap.


_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
