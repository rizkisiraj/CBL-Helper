---
type: concept
status: answered
tags: [system-design, database]
---

# Dual-write problem: side effects outside the transaction

A database transaction can only roll back **database** changes. An email, an HTTP call to PayLoka or a message sent from inside `@Transactional` can't be undone.

```java
@Transactional
public void confirm(Booking b) {
    b.setStatus(CONFIRMED); bookingRepo.save(b);   // UPDATE usually only queued by JPA
    emailClient.send(...);                          // email has left the server
}                                                   // flush + COMMIT here, can still fail
```

The commit happens **after** the method body, so it can still fail after the email has gone out: a constraint violation at flush, an optimistic-lock conflict (for example the expiry job changing the same booking), a deadlock or lock timeout, a dropped connection, or a crash.

| Order | Failure |
|---|---|
| email inside the transaction | email throws → rollback → paid booking not confirmed; or email sent → commit fails → guest told "confirmed" but it isn't |
| email after commit | commit OK → email fails or crash → confirmed, but the guest is never told |

Neither ordering is safe. The fix (derived by the user in session 4) is the [[outbox-pattern]]: write the "send email" intent as a row **in the same transaction**, and let a separate worker deliver it at least once.

**Answers:** —
**Sources:** [[stayeasy-brief]]
**Related:** [[atomicity-vs-isolation]] · [[idempotent-webhook-handler]] · [[message-queue]]
