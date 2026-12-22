---
type: concept
status: answered
tags: [system-design, distributed-systems, database]
---

# Scheduled jobs on multiple instances

When every app instance runs the same scheduler, each job fires once **per instance**. Safety comes from making each run a **claim**, not from hoping only one instance runs.

| Job shape | Claim | Loser |
|---|---|---|
| Per row (expiry, refund) | conditional `UPDATE … WHERE status IN (…)` ([[atomic-claim]]) | gets 0 rows → skips the side effects |
| Whole batch (nightly reconciliation) | insert a row first: `INSERT INTO reconciliation_run (run_date) VALUES ('2026-12-20')` with `UNIQUE (run_date)` | duplicate-key error → stops |

The batch version is the same idea as `processed_event` in [[idempotent-webhook-handler]]: the UNIQUE insert *is* the claim. *(The user transferred it unprompted, from a fill-in-the-blank skeleton.)*

## StayEasy: the hold-expiry job (FR-SE-12)
```sql
UPDATE booking
SET    status = 'EXPIRED'
WHERE  id = :id
  AND  status IN ('HELD', 'PENDING_PAYMENT');
```
- Running it twice is harmless only because of the status condition. A plain `WHERE id = :id` hits 1 row both times. *(The user's first answer was `status = 'PENDING_PAYMENT'` only, which never expires a HELD booking. Fixed after a narrow question.)*
- The `room_occupancy` delete and the outbox email run **only if the row count is 1** *(the user, unprompted)*.
- A concurrent `payment.succeeded` webhook racing the expiry: the second UPDATE waits for the row lock, re-checks its WHERE on the new row version, gets 0 rows *(the user, unprompted)*. If expiry wins, the payment goes through row 6 → REFUND_PENDING. Whether that's *fair* is [[expiry-grace-margin]].

## What Quartz clustering still buys
- **Clustering** (one instance per trigger) is a convenience: fewer wasted runs. The claims are the real safety.
- **The JDBC store** persists each trigger's next fire time. If every instance is down at 02:00, the next instance to start sees a **misfire** and applies the trigger's misfire instruction. Plain `@Scheduled` lives in memory: the missed run is just gone *(the user predicted this)*.

| Job | Misfire choice | Why (the user's) |
|---|---|---|
| Expire holds, every minute | skip | the query takes *all* overdue holds, so the next run catches up; nothing is lost |
| Reconciliation, 02:00 | fire once now | otherwise yesterday's payments are never checked |

**Stronger (tutor-suggested):** make reconciliation catch up by itself, reconciling **every date with no `reconciliation_run` row**, like the expiry query does. Then a missed night, or a week of downtime, doesn't depend on the misfire setting at all.

## Written up as ADR-003 (session 9)
Options the user costed: no coordination → double refund; **Quartz clustering only** → a crash mid-run makes Quartz re-run it elsewhere, which refunds again; claims only → a forgotten claim is unprotected, and every instance hits the DB every minute (wasted runs). Chosen: clustering + claims. Consequences (the user's): every new job needs a claim; the `QRTZ_*` tables come from a Flyway migration. Open: how long before a `REFUNDING` row counts as stuck. File: `ProjectJava/docs/stayeasy/design/adr-003-background-jobs.md`.

**Answers:** [[refund-job-multiple-instances]] · [[reconciliation-mismatches]] (partly: how it runs, not the mismatch types) · [[holds-model]] (partly)
**Sources:** [[quartz-docs]] (Tutorial Lesson 4, "More About Triggers", misfire instructions) · [[postgresql-docs]] (ch. 13, UPDATE under READ COMMITTED)
**Related:** [[atomic-claim]] · [[check-then-act-race]] · [[idempotent-webhook-handler]] · [[at-least-once-delivery]] · [[expiry-grace-margin]]
