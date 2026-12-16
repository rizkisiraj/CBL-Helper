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

How to split checkout into short transactions, and what can fail between the pieces, is the **open question** for the next session (see [[checkout-transaction-boundaries]]).

**Answers:** [[checkout-transaction-boundaries]] (partially)
**Sources:** [[stayeasy-brief]]
**Related:** [[select-for-update]] · [[connection-pool-size]] · [[lock-contention]] · [[dual-write-problem]] · [[tail-latency-amplification]]
