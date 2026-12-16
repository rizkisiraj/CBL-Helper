---
type: concept
status: answered
tags: [system-design]
---

# Back-of-envelope estimation: estimate before you object

"Too many rows" or "too slow" is a feeling. Design decisions should rest on numbers derived from the scale assumptions.

StayEasy example (one row per room-night):

```
normal:   3,000 bookings/day × 2.5 nights × 365   ≈ 2.7M rows
Lebaran:  7,500 rows/day × 9 extra × 14 days      ≈ 0.95M rows   (10× means +9× on top)
                                                   ≈ 3.7M/year → ~18M over 5 years
```

Then compare against what the system can do. PostgreSQL routinely handles tens to hundreds of millions of rows. What matters is whether queries use an index ([[b-tree-index]]: O(log n), a handful of page reads). 18M small rows is roughly 1–2 GB, so it isn't a problem.

**Misconceptions logged:** "15M rows is too many" (it isn't); a multiplier "10×" means +9× extra, not +10× and not ignored.

**Answers:** —
**Sources:** [[stayeasy-brief]] · [[designing-data-intensive-applications]]
**Related:** [[per-night-unique-rows]] · [[database-index]] · [[tps]]
