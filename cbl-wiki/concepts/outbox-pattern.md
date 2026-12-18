---
type: concept
status: answered
tags: [system-design, database, distributed-systems]
---

# Outbox pattern

**Requirement:** the email is sent **if and only if** the booking confirmation commits, and an email (SMTP) outage must never block confirmations.

**Derived by the user:** inside the transaction, don't *send* the email. **Insert a row describing it into an outbox table**, and let a job send it.

```
BEGIN
  INSERT processed_event('evt_77')                -- dedupe claim (see idempotent-webhook-handler)
  UPDATE booking SET status = 'CONFIRMED'
  INSERT outbox(type='BOOKING_CONFIRMED', booking_id=42, status='PENDING')
COMMIT
-- outbox job: atomic claim → send email → mark SENT
```

- The outbox row commits or rolls back **with** the confirmation, so there's no email for a rolled-back booking and no confirmed booking without its email. This solves the [[dual-write-problem]].
- SMTP down → rows wait and the job retries, while confirmations keep working.
- Crash after sending but before marking `SENT` → the email goes out again. **At-least-once**, and the user judged it acceptable because the brief says "sent at least once". See [[at-least-once-delivery]].

Why email *inside* the transaction fails (the user's answer): the email fails → the whole transaction rolls back, including `processed_event`, so during an SMTP outage **no booking can be confirmed** *(the outage consequence was added by the tutor)*.

**Mirror pattern:** the [[webhook-inbox]] (store incoming events first, process later).

**Answers:** —
**Sources:** [[stayeasy-brief]] (FR Notify, coverage table "Outbox Pattern")
**Related:** [[dual-write-problem]] · [[atomic-claim]] · [[message-queue]] · [[idempotent-webhook-handler]]
