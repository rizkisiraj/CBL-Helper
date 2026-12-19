---
type: concept
status: answered
tags: [database]
---

# PostgreSQL exclusion constraint on a date range

A generalization of `UNIQUE`: it rejects a new row if an existing row matches it on **all** the listed comparisons. This keeps one row per booking and still lets the database refuse overlaps.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;  -- lets the GiST index compare room_id with =
ALTER TABLE booking ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (
    room_id                              WITH =,
    daterange(check_in, check_out, '[)') WITH &&
  )
  WHERE (status IN ('HELD','PENDING_PAYMENT','CONFIRMED','CHECKED_IN'));
```

- `'[)'` is the half-open range from [[interval-overlap-half-open]].
- `&&` means "ranges overlap".
- `WHERE (status IN …)` makes only bookings that still own the room count. A cancelled booking moving to `REFUND_PENDING` releases the room immediately (see [[room-ownership-vs-money]]).

**Bug to remember:** changing `'[)'` to `'[]'` makes back-to-back stays (checkout on 12 Jan, next check-in on 12 Jan) collide, so the second guest gets `409` and the room sits empty for a night.

**Limit:** a constraint only compares rows within **its own table**, so it can't stop a booking overlapping a block stored in `room_block`. See [[room-occupancy-table]] for the fix chosen in ADR-001.

**Answers:** [[overlap-guard]] (option 1 of 3)
**Sources:** [[postgresql-docs]] · [[stayeasy-brief]]
**Related:** [[per-night-unique-rows]] · [[db-constraints-vs-locks]]
