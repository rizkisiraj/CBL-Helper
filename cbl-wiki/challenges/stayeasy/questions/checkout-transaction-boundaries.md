---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# How should checkout be split into transactions so the room lock is held only briefly while still calling PayLoka and saving the intentId, and what can fail between the pieces?

**Status:** open
**Progress:** the split was answered unprompted (tx1 / PayLoka outside any transaction / tx2, see [[lock-hold-time]]). Gap B failure worked through and fixed with [[webhook-inbox]]. Refund job safety resolved ([[refund-job-multiple-instances]]). Intent creation made idempotent on booking ID ([[at-least-once-delivery]]). Invariant added in session 7: `payRef` goes to the client only after tx2 commits, so a HELD booking can't be paid ([[expiry-grace-margin]]). Still open before an ADR: gap A analysis.

_Category: Design · came up in tutoring · part of [[challenge]]_
