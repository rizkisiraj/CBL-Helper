---
type: question
status: answered
category: Design
tags: [system-design, database, distributed-systems]
challenge: stayeasy
---

# Two app instances run the unmatched-payment refund job at the same minute. What happens to the guest's money, and how do you prevent it?

**Status:** answered (session 4, ready for an ADR)
**Answer:** without a claim, both instances refund → the guest is refunded twice (check-then-act). Fix: [[atomic-claim]] `UNMATCHED → REFUNDING` (UPDATE … WHERE status='UNMATCHED', rows == 1 wins) → PayLoka called outside any transaction → `REFUNDED`. Stuck `REFUNDING` rows are retried with **Idempotency-Key = eventId**, because a retry can't tell crashed from slow ([[at-least-once-delivery]]). Builds on [[webhook-inbox]]. Generalised to every StayEasy job in [[jobs-on-multiple-instances]].

**Written up:** ADR-003 (`ProjectJava/docs/stayeasy/design/`), session 9.

_Category: Design · came up in tutoring · part of [[challenge]]_
