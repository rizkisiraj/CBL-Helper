---
type: concept
status: answered
tags: [database, system-design]
---

# One row per room-night with a unique key

One way to make the database reject double bookings: store each booked night as its own row.

```sql
CREATE TABLE room_night (
  room_id BIGINT, night DATE, booking_id BIGINT,
  UNIQUE (room_id, night)
);
```

A booking for 11–13 Jan inserts `(R, 11 Jan)` and `(R, 12 Jan)`. In a race, the second transaction's insert hits the unique constraint, and [[atomicity-vs-isolation|atomicity]] rolls back its whole booking.

## Trade-offs
- **Date changes** mean deleting and re-inserting several rows: more work and more room for bugs.
- **Blocked dates** must also be stored as night rows, or they aren't protected by the same constraint.
- **Row count is *not* a real problem.** 3,000 bookings/day × 2.5 nights ≈ 7.5k rows/day. With the Lebaran surge (10× for 2 weeks, i.e. +9× extra) that's ≈ 3.7M/year and ≈ 18M over 5 years. With the B-tree index that the unique constraint creates, that's a few page reads per lookup and roughly 1–2 GB of storage. See [[back-of-envelope-estimation]].
- Upside: the per-night table is also a ready-made availability calendar (FR "60-day calendar").

**Answers:** [[overlap-guard]] (option 2 of 3)
**Sources:** [[stayeasy-brief]]
**Related:** [[postgres-exclusion-constraint]] · [[b-tree-index]] · [[database-index]] · [[db-constraints-vs-locks]]
