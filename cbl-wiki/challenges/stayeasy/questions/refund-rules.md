---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# What are the refund rules for Flexible, Moderate and Strict, and which clock and time zone decide which rule applies?

**Status:** open
**Progress:** clock decided: the policy in force **at booking time**, on the **property's local time** ([[property-local-time]]). Guest cancel → REFUND_PENDING if refund > 0, else CANCELLED; host cancel → always full refund ([[finite-state-machines]]). Still to write: the actual Flexible/Moderate/Strict percentage table.


_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
