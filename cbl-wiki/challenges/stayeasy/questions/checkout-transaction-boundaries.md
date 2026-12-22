---
type: question
status: answered
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# How should checkout be split into transactions so the room lock is held only briefly while still calling PayLoka and saving the intentId, and what can fail between the pieces?

**Status:** answered (session 8, ready for ADR-002)
**Progress:** the split was answered unprompted (tx1 / PayLoka outside any transaction / tx2, see [[lock-hold-time]]). Gap B failure worked through and fixed with [[webhook-inbox]]. Refund job safety resolved ([[refund-job-multiple-instances]]). Intent creation made idempotent on booking ID ([[at-least-once-delivery]]). Invariant added in session 7: `payRef` goes to the client only after tx2 commits, so a HELD booking can't be paid ([[expiry-grace-margin]]). Gap A closed in session 8: `HELD → CHECKOUT_FAILED` on a clean PayLoka error; on a crash, the retry reuses the guest's own HELD booking (guest from the JWT) and intent creation stays idempotent on booking ID ([[idempotent-checkout-retry]]).

**Written up:** ADR-002 (`ProjectJava/docs/stayeasy/design/`), session 9.

_Category: Design · came up in tutoring · part of [[challenge]]_
