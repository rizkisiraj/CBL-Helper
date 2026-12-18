---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# The hold expired and another guest booked the room, then the first guest's payment succeeds. What exactly happens?

**Status:** open
**Progress:** in the diagnostic the user answered: refund Guest 1, because the room belongs to Guest 2 (booking → REFUND_PENDING, never CONFIRMED). Open follow-up: should it still refund if nobody booked the room after expiry? See [[room-ownership-vs-money]]. Related timing case (payment before your own data catches up): [[webhook-inbox]].

_Category: Design · part of [[challenge]] · from [[stayeasy-brief]]_
