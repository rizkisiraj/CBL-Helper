---
type: concept
status: answered
tags: [distributed-systems, system-design]
---

# At-least-once delivery, and when duplicates matter

**You can't get exactly-once delivery across two systems.** Between "the action happened" and "I recorded that it happened" there's always a gap where a crash leaves you unsure, so you retry and accept possible duplicates. *(Taught.)*

So for each side effect, decide whether a duplicate is tolerable or whether the receiver must be **idempotent** (recognize a repeat and return the original result).

**The rule** (the user's answers, condensed): *who pays for a duplicate, how much, and can it be undone?*
- Small, internal, recoverable → accept at-least-once.
- Lands on the customer or on correctness (money, double bookings, wrong state) → make the receiver idempotent.

| Side effect | Duplicate means | Decision |
|---|---|---|
| Confirmation email | annoying extra email | at-least-once OK (brief: "sent at least once") |
| Host SMS (Rp 300) | small cost **we** absorb | at-least-once OK *(the user)* |
| Refund `POST /v1/refunds` | guest refunded twice, host loses money | **Idempotency-Key = eventId** *(the user)* |
| `POST /v1/payment-intents` on retry | two intents, so the guest might **pay twice**; "our fault" | **idempotent, keyed on booking ID** *(the user; recalled unprompted in session 8 for the gap A retry, see [[idempotent-checkout-retry]])* |

**Misconception logged:** the first version of the rule was "if a duplicate costs money, use idempotency". Applying it showed the SMS case contradicts it and the payment-intent case isn't about money directly, so it was refined.

## Retrying with an idempotency key: same key or new key? (session 5)
- An idempotent endpoint **replays the original result**, so retrying an explicit `refund.failed` with the same key returns the same failure forever → use a **new key per attempt** after a **known failure** *(the user)*.
- After an **unknown outcome** (timeout, crash, no reply) → **same key**, because the first refund might have succeeded *(the user)*.
- Mixing them up means a stuck refund (same key after a known failure) or a double refund (new key after a timeout).

**Symmetry:** you dedupe PayLoka's webhooks by `eventId`, and PayLoka dedupes your requests by idempotency key. Each side protects itself from the other's retries.

**Answers:** [[idempotency-key-storage]] (partially)
**Sources:** [[stayeasy-brief]]
**Related:** [[outbox-pattern]] · [[atomic-claim]] · [[idempotent-webhook-handler]] · [[webhook-inbox]]
