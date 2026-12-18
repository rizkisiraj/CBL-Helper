---
type: concept
status: answered
tags: [database, system-design, concurrency]
---

# Check-then-act race

A **check-then-act** flow (1. SELECT to check whether the room is free, 2. INSERT if it is) is broken under concurrency. Two requests can both run the check **before either writes**, both see "free", and both insert. The result is a double booking.

```
T1: SELECT → none          T2: SELECT → none
T1: INSERT, COMMIT ✓       T2: INSERT, COMMIT ✓   ← two bookings for the same nights
```

Making the SELECT logic *correct* (see [[interval-overlap-half-open]]) doesn't help: **correct logic and correct concurrency are separate problems.** The guarantee has to come from something that makes the second writer **fail** or **wait**; see [[db-constraints-vs-locks]].

This is why StayEasy's NFR-SE-01 says double booking must be "enforced by the database, not only by application code". The SELECT can stay as an early check that gives a friendlier error, but it is not the guarantee.

**Same race, other places in StayEasy:** a refund job on 2 instances (double refund) and duplicate webhooks on 2 instances (double confirm and email). For rows that already exist, the cure is an [[atomic-claim]]; for duplicate events, it's a `UNIQUE` constraint inserted first.

**Answers:** [[overlap-guard]] · [[lock-contention]] (background)
**Sources:** [[stayeasy-brief]]
**Related:** [[atomicity-vs-isolation]] · [[db-constraints-vs-locks]]
