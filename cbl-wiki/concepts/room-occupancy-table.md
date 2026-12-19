---
type: concept
status: answered
tags: [database, system-design]
---

# Shared occupancy table: one constraint across bookings and blocks

**Problem.** A database constraint only compares rows **inside its own table**. An exclusion constraint on `booking` can't see `room_block`, so a host's renovation block and a guest's booking for the same nights can both commit. *(The user first said the constraint would stop it, then saw why it can't once asked which table each row goes into.)*

**Ways to close the gap** (the first two from the user, the third suggested by the tutor):

| Option | Guarantee | Cost |
|---|---|---|
| Lock the `room` row (`FOR UPDATE`) in **both** the booking and block paths | writers for a room take turns | every path must remember the lock |
| Store blocks as `BLOCKED` rows in `booking` | the existing constraint sees them | nullable `guest_id`/`total_price`; every "real bookings" query must filter out `BLOCKED` *(the user)* |
| **Shared `room_occupancy(room_id, period, booking_id \| block_id)` table** with the exclusion constraint | the database covers both, with no pollution | one extra write; must stay in sync |

**Decision for StayEasy (ADR-001, the user's):** an exclusion constraint on `room_occupancy`.

**Consequences (the user's answers):**
- Every transition that releases the room deletes its occupancy row **in the same transaction** as the status change.
- A missed delete means a **ghost occupancy**: the room stays blocked forever and the host silently loses bookings.
- A delete in a *separate* transaction isn't safe either: a crash in between leaves the ghost row. Changes that must happen together go in one transaction (atomicity).
- Mitigation *(tutor)*: a reconciliation check for occupancy rows whose booking no longer owns the room.

ADR: `ProjectJava/docs/stayeasy/design/adr-001-overlap-guard.md`

**Answers:** [[overlap-guard]]
**Sources:** [[stayeasy-brief]] · [[postgresql-docs]]
**Related:** [[postgres-exclusion-constraint]] · [[select-for-update]] · [[per-night-unique-rows]] · [[atomicity-vs-isolation]] · [[finite-state-machines]]
