---
type: concept
status: answered
tags: [database, system-design, dsa]
---

# Interval overlap with half-open ranges

A stay is a **half-open range** `[check_in, check_out)`: it includes the check-in night and excludes the checkout day. That's why a checkout on 12 Jan and the next check-in on 12 Jan **don't** conflict.

Two stays A and B on the same room **overlap** exactly when:

```
aStart < bEnd  AND  bStart < aEnd
```

**How to derive it** (easier than listing every overlap shape): two stays are *separate* only if one ends before the other starts, `aEnd <= bStart OR bEnd <= aStart`. Overlap is NOT that; apply De Morgan's law and the rule above falls out.

**Always test a rule against known cases:**

| A | B | overlap? |
|---|---|---|
| [10,12) | [12,14) | no (back-to-back) |
| [11,12) | [10,14) | yes (A inside B) |

As SQL, finding the bookings that block a request:

```sql
WHERE room_id = :roomId
  AND check_in < :checkOut AND :checkIn < check_out
  AND status IN ('HELD','PENDING_PAYMENT','CONFIRMED','CHECKED_IN')
```

**Misconception logged:** `aStart < bStart AND aEnd < bEnd` says [10,12) and [12,14) overlap, and it misses containment. It was caught by testing it against a case that was already solved.

**Spaced review (2026-12-17):** applied to a host block, the user wrote `check_in < blockStart AND blockEnd < check_out`, which only catches a block sitting *inside* a booking. After testing it on [10,13) vs [12,15), they re-derived the correct `check_in < blockEnd AND blockStart < check_out`. Memory hook: **"each one starts before the other one ends."**

**Spaced review #2 (2026-12-19, search query):** the user wrote `b.check_in < :checkIn AND :checkOut < b.check_out`, the same containment-only shape (a search inside a booking). They recovered by testing [10,13) vs [12,15), then derived it via the method with a hint: separate = `b.check_out <= :checkIn OR :checkOut <= b.check_in` → negate → `:checkIn < b.check_out AND b.check_in < :checkOut`. **Pattern:** the formula and the hook don't come back cold, but the *separate → negate* method works. Practise the method, not the formula.

**Spaced review #3 (2026-12-21, method first):** asked for the *method* for a host block, the user first answered "check-then-act" (a race, not the overlap test). Given a concrete booking, they solved the "before" case; with a before/after skeleton they wrote separate = `bEnd <= blkStart OR bStart >= blkEnd`, then named the step ("negate it") and wrote `bStart < blkEnd AND bEnd > blkStart` themselves. Why OR became AND: first "the rules of negating OR", then in words: a conflict means **not before AND not after**. Method still needs a hint to start; next review: method only, cold.

Search use (the user's logic):
```sql
SELECT r.* FROM room r
WHERE r.city = 'Yogyakarta'
  AND NOT EXISTS (SELECT 1 FROM booking b WHERE b.room_id = r.id
        AND :checkIn < b.check_out AND b.check_in < :checkOut
        AND b.status IN ('HELD','PENDING_PAYMENT','CONFIRMED','CHECKED_IN'))
  AND NOT EXISTS (SELECT 1 FROM room_block k WHERE k.room_id = r.id
        AND :checkIn < k.block_end AND k.block_start < :checkOut);
```
(With [[room-occupancy-table]], this becomes a single `NOT EXISTS` against `room_occupancy`.)

## Under the hood (DSA)
This is the classic interval-overlap check used in meeting-room and merge-intervals problems. The same `<` vs `<=` choice decides whether touching intervals count.

**Answers:** [[overlap-guard]]
**Sources:** [[stayeasy-brief]]
**Related:** [[postgres-exclusion-constraint]] · [[check-then-act-race]]
