---
type: concept
status: answered
tags: [database, concurrency]
---

# SELECT … FOR UPDATE: lock what always exists

`SELECT … FOR UPDATE` reads rows **and locks them**. Another transaction that wants to lock the **same rows** waits until the first one ends. **Both COMMIT and ROLLBACK release every lock** the transaction holds.

**The trap: you can't lock a row that doesn't exist yet.** Adding `FOR UPDATE` to the overlap query does nothing when the room is free: the query returns zero rows, so it locks zero rows, both transactions insert, and you still get a double booking. Rows that appear after your check are called **phantoms**.

**The fix: lock a parent row that always exists.** The `room` row exists from the moment the host creates it, so it works as a "one booker at a time per room" gate:

```
BEGIN
  SELECT * FROM room WHERE id = :roomId FOR UPDATE   -- T2 waits here while T1 holds it
  overlap SELECT (no FOR UPDATE needed)
  if overlap found → 409 (end transaction → lock released)
  INSERT booking (HELD)
COMMIT                                              -- lock released; T2 continues
```

Replay: T1 checks (none), inserts and commits. T2 wakes up, its overlap check now **sees T1's booking**, and it returns `409`.

Spring note: a `@Transactional` method that *returns* a 409 response without throwing **commits** rather than rolling back. That's harmless here, since nothing was written and the lock is released either way.

## Trade-offs vs constraints
- Correctness depends on **every** code path that writes bookings (checkout, host block, admin override) taking the same lock first. A constraint can't be forgotten. Using both is a valid belt-and-braces design.
- Lock waits cost latency and hold DB connections. See [[lock-hold-time]].

**When the rows do exist** (e.g. the unmatched-payment event in the refund job), `FOR UPDATE` works, and a waiting transaction re-checks the `WHERE` on the latest row version and skips the row if it no longer matches. A single conditional `UPDATE` ([[atomic-claim]]) does the same thing more simply.

**Answers:** [[overlap-guard]] (option 3 of 3)
**Sources:** [[postgresql-docs]] (ch. 13, explicit locking)
**Related:** [[db-constraints-vs-locks]] · [[check-then-act-race]] · [[lock-contention]] · [[postgres-exclusion-constraint]]
