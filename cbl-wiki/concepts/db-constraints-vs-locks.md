---
type: concept
status: answered
tags: [database, concurrency]
---

# Two ways to make the database enforce a rule: constraints and locks

To beat a [[check-then-act-race]], the second of two conflicting transactions must **fail** or **wait**. Databases offer two families of tools:

1. **Constraints**: you declare a rule on the table (`UNIQUE`, `EXCLUDE`, `CHECK`, foreign keys). The database rejects any write that breaks it, whichever transaction it comes from and however the timing works out. Your code catches the error and maps it to `409`.
   StayEasy options: [[per-night-unique-rows]] and [[postgres-exclusion-constraint]].
2. **Locks**: a transaction claims something (for example rows with `SELECT … FOR UPDATE`), and other transactions wanting the same thing wait until it commits or rolls back. Correctness then depends on **every** code path taking the same lock. See [[select-for-update]].

Rule of thumb: a constraint is a guarantee the database keeps for you forever; a lock is a protocol your code has to follow every time.

**Answers:** [[overlap-guard]]
**Sources:** [[postgresql-docs]] · [[stayeasy-brief]]
**Related:** [[atomicity-vs-isolation]] · [[lock-contention]]
