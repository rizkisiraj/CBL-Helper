---
type: challenge
tags: [system-design, database, backend]
challenge: stayeasy
---

# Challenge

**Mode:** Build (design-first, then a 4-week Spring Boot build)

**Big Idea:** Correctness under concurrency: money and inventory that stay right when many things happen at once.

**Essential Question:** How do I design a booking system where a room is never sold twice and a guest is never charged without a booking, even when requests race and payment webhooks repeat, arrive late, or arrive out of order?

**Challenge:** Design and implement StayEasy, a homestay booking backend (Java 21, Spring Boot 3, PostgreSQL), from the requirements in [[stayeasy-brief]]. Produce the full design package (ERD, state diagrams, sequence diagrams, failure-mode table, ADRs) before coding, then build until every acceptance scenario passes.

## Map
- [[index]] · [[session]] · [[stayeasy-brief]]
