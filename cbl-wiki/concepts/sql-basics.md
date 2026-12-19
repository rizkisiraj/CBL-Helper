---
type: concept
status: answered
tags: [database]
---

# SQL basics

SQL (Structured Query Language) is how you talk to a relational database. Four CRUD operations: SELECT (read), INSERT (add), UPDATE (change), DELETE (remove).

## PostgreSQL quoting (a slip from StayEasy)
Text values use **single quotes**: `'HELD'`, `'Yogyakarta'`. **Double quotes mean an identifier** (a column or table name), so `"HELD"` makes PostgreSQL look for a column called HELD and the query errors. An unquoted `CHECKED_IN` is also read as a column name. See [[interval-overlap-half-open]] for the query where this came up.

**Answers:** [[what-is-sql]]
**Sources:** [[sqlbolt]]
**Related:** [[tables-rows-columns]] · [[database-vs-file]]
