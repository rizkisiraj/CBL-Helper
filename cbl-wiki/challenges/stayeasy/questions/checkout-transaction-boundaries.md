---
type: question
status: open
category: Design
tags: [system-design, database]
challenge: stayeasy
---

# How should checkout be split into transactions so the room lock is held only briefly while still calling PayLoka and saving the intentId, and what can fail between the pieces?

**Status:** open
**Progress:** the problem with one long transaction is understood ([[lock-hold-time]]); the restructure hasn't been attempted yet.

_Category: Design · came up in tutoring · part of [[challenge]]_
