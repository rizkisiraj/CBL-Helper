---
type: concept
status: answered
tags: [database, concurrency, distributed-systems]
---

# Atomic claim (conditional UPDATE)

Do the check and the act in **one statement**, so no other transaction can slip in between them. It's the standard cure for a [[check-then-act-race]] on rows that **already exist**.

```sql
UPDATE webhook_event
SET    status = 'REFUNDING'
WHERE  id = :eventId
  AND  status = 'UNMATCHED';
```

```java
int rows = jdbc.update(sql);
if (rows == 1) { /* this instance won → do the work */ }
else           { /* another instance already claimed it → skip */ }
```

**Why the loser gets 0 rows** (the user's explanation): the `UPDATE` implicitly locks the row, so the second instance **waits for the first**. Once the first commits, the second re-checks its `WHERE` on the new version of the row, the status is no longer `UNMATCHED`, and it matches nothing.

## StayEasy use: the unmatched-payment refund job on 2 instances
- Without a claim, both instances read `UNMATCHED` and both refund → the guest is refunded twice. *(The user spotted this and named it check-then-act, with a hint.)*
- `SELECT … FOR UPDATE` **does** work here, unlike in the overlap case, because the event row already exists *(answered with a hint)*. But holding that lock across the PayLoka call breaks the [[lock-hold-time]] rule *(recalled unprompted)*.
- Final shape (the user's): **claim** `UNMATCHED → REFUNDING` (milliseconds) → call PayLoka with no transaction open → mark `REFUNDED`.
- Crash or slowness between claim and `REFUNDED` leaves rows stuck in `REFUNDING`. A retry is needed, and the retry can't tell "crashed" from "still running" *(the user noticed slowness, not just crashes)*. So the refund call carries an **Idempotency-Key = eventId**. See [[at-least-once-delivery]].

The same shape runs the hold-expiry job (`WHERE status IN ('HELD','PENDING_PAYMENT')`, side effects only when the row count is 1); the user recalled it **unprompted** in session 7. For whole-batch jobs with no row to claim, insert a claim row first instead. See [[jobs-on-multiple-instances]].

The same "claim first, then act" shape also dedupes webhooks (see [[idempotent-webhook-handler]]) and drives the [[outbox-pattern]] job.

**Answers:** [[refund-job-multiple-instances]]
**Sources:** [[postgresql-docs]] (ch. 13, UPDATE row locking under READ COMMITTED)
**Related:** [[jobs-on-multiple-instances]] · [[check-then-act-race]] · [[select-for-update]] · [[webhook-inbox]] · [[lock-hold-time]]
