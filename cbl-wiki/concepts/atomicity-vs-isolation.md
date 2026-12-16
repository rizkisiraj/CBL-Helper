---
type: concept
status: answered
tags: [database]
---

# Atomicity vs isolation (A and I in ACID)

- **Atomicity**: a transaction is **all-or-nothing**. Either every change commits or none does, so a crash halfway never leaves half a booking behind. It protects you from **partial failure**.
- **Isolation**: how much concurrent transactions can see of, and interfere with, each other. It protects you (to a configurable degree) from **interleaving**.

Wrapping a [[check-then-act-race]] in a transaction gives you atomicity but does **not** stop the race. Under PostgreSQL's default `READ COMMITTED` isolation, a plain SELECT takes no lock, so two transactions can both read "free" and both commit successfully.

Atomicity still matters for the fix. When a constraint rejects T2's insert, atomicity rolls back T2's whole transaction, including every row it already wrote.

**Answers:** [[what-is-a-transaction-acid]] (partially: A and I only; C and D not covered yet)
**Sources:** [[postgresql-docs]] (ch. 13, Concurrency Control)
**Related:** [[check-then-act-race]] · [[db-constraints-vs-locks]] · [[dual-write-problem]]
