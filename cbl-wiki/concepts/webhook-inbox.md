---
type: concept
status: answered
tags: [system-design, database]
---

# Webhook inbox: store first, match later

**Problem it solves.** Checkout is split into short transactions around the PayLoka call (see [[lock-hold-time]]):

```
tx1: lock room · check · INSERT booking HELD · COMMIT
     ── gap A ──
call PayLoka → intent pi_9
     ── gap B ──
tx2: UPDATE booking SET intent_id = 'pi_9' · COMMIT
```

The webhook handler finds the booking **by `intentId`**. If tx2 hasn't run yet, `payment.succeeded` for `pi_9` matches nothing:
- **Crash in gap B** (tx2 never runs): the booking stays HELD and expires at +15 min while the guest has paid. That breaks the "never charged without a booking" rule. *(Worked out by the user step by step.)*
- **Slow tx2** (it commits 2 s later): an immediate "no match → refund" would refund a **valid** booking. Nothing ever confirms it, because PayLoka never resends the webhook, so it expires. *(The user found this under a devil's-advocate challenge.)*

`merchantRef = bookingId` would solve it, but the brief's webhook payload doesn't carry `merchantRef` (real gateways usually do: Stripe `metadata`, Midtrans `order_id`). Check fixes against the actual contract.

**The pattern (the user's answers in bold, filled in by the tutor):**

```
webhook arrives → **store it first** in an events table (eventId, intentId, type, amount, status), return 200
  ├─ matches a booking now            → apply it
  ├─ no match yet                     → status UNMATCHED
  │    ├─ **tx2, after saving intentId** → applies any UNMATCHED event for that intent   (slow case)
  │    └─ **scheduled job**: still unmatched after hold time + margin → refund         (crash case)
  └─ nightly reconciliation           → final backstop
```

"Store first, process separately" is usually called the **inbox** pattern, the mirror image of the [[outbox-pattern]].

**Refund job on 2 instances (resolved, session 4):** claim `UNMATCHED → REFUNDING` with an [[atomic-claim]], call PayLoka outside any transaction with **Idempotency-Key = eventId**, then mark `REFUNDED`. A retry job re-sends stuck `REFUNDING` rows safely. See [[refund-job-multiple-instances]].

**Compared with handling webhooks directly (ADR-002, session 9, the user):** direct handling loses unmatched events (gap B → charged without a booking) and lets a duplicate send **two emails** (breaks AC-SE-04). The double *confirmation* is already blocked by the state machine's conditional UPDATE; side effects not gated on the row count are what leak *(tutor)*. The inbox costs an extra table plus matching and refund work *(the user)*.

**Answers:** [[checkout-transaction-boundaries]] · [[late-payment-after-expiry]] (related)
**Sources:** [[stayeasy-brief]]
**Related:** [[idempotent-webhook-handler]] · [[dual-write-problem]] · [[lock-hold-time]] · [[reconciliation-mismatches]]
