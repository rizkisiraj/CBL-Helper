---
type: concept
status: answered
tags: [system-design]
---

# Date guards use the property's local time

Servers run in UTC, but StayEasy properties span WIB (UTC+7), WITA (UTC+8) and WIT (UTC+9). "Today" means **today at the property**.

**Worked example (the user):** check-in date 20 Jan, property in Bali (WITA). The host taps "check in" at **2026-01-19 17:30 UTC** = **01:30 on 20 Jan in Bali** → allow. A guard using the UTC date (still 19 Jan) would wrongly reject it.

**Design consequences**
- Store an IANA zone ID per property (`Asia/Jakarta`, `Asia/Makassar`, `Asia/Jayapura`), not just "WITA". *(tutor)*
- Every date guard uses it: check-in (`local date ≥ check_in`), completion and no-show jobs (`local date ≥ check_out`), and the cancellation policy, which also uses the policy **in force at booking time**.
- Stays stay half-open `[check_in, check_out)` as dates; only "what day is it now?" needs the zone. See [[interval-overlap-half-open]].

**Answers:** [[refund-rules]] (which clock decides)
**Sources:** [[stayeasy-brief]] (NFR dates, FR cancel)
**Related:** [[finite-state-machines]] · [[interval-overlap-half-open]]
