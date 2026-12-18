---
type: question
status: answered
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# The hold expired and another guest booked the room, then the first guest's payment succeeds. What exactly happens?

**Status:** answered (session 5)
**Answer:** `EXPIRED → REFUND_PENDING`, never `CONFIRMED`; the room isn't theirs anymore. The side effects (outbox) are a refund request for the full amount (Idempotency-Key = eventId) and a "payment arrived after your hold expired, refunded" email. Even if the room is still free, still refund: the guest may have booked elsewhere and the brief requires it (a terminal state is a promise). See [[finite-state-machines]], [[room-ownership-vs-money]], [[webhook-inbox]].

_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
