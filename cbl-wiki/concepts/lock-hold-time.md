---
type: concept
status: answered
tags: [database, system-design, concurrency]
---

# Lock hold time: no slow calls inside a transaction

A lock is held until the transaction ends, so **how long the transaction runs** becomes a design concern.

Bad checkout (one `@Transactional` method): lock the room → overlap check → insert HELD → **call PayLoka (~2 s, slower under load)** → save `intentId` → commit.

What happens at peak (demonstrated by the user):
1. Every other guest booking room R **waits** behind the 2-second call, and latency grows with the queue.
2. Each waiting request **holds a DB connection** while it waits. HikariCP's default pool is 10, so 10 guests waiting on room R **exhaust the pool**.
3. Then **every** request needing the database waits, including a search in a completely different city. A local slowdown becomes an app-wide outage.

**Rule:** never make a slow or external call (HTTP, SMTP, PayLoka) while holding a DB transaction, and especially not while holding a lock. Keep the locked section to milliseconds.

## The restructure (answered by the user, session 3)
`tx1` = lock room, check, INSERT HELD, COMMIT (lock released after milliseconds) → call PayLoka with **no transaction open** → `tx2` = save `intentId`, COMMIT. ("tx" just means one database transaction; in Spring, tx1 and tx2 are two separate `@Transactional` methods called from a non-transactional checkout method.)

Splitting creates **gaps** where a crash or delay can happen. Gap B (after PayLoka replies, before tx2) is analysed in [[webhook-inbox]]. Gap A (after tx1, before PayLoka) hasn't been analysed yet: a HELD booking with no intent, which most likely just expires harmlessly. See [[checkout-transaction-boundaries]].

**Answers:** [[checkout-transaction-boundaries]] (partially)
**Sources:** [[stayeasy-brief]]
**Related:** [[select-for-update]] · [[connection-pool-size]] · [[lock-contention]] · [[dual-write-problem]] · [[tail-latency-amplification]]
