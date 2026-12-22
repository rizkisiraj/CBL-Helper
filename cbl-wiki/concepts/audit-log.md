---
type: concept
status: draft
tags: [system-design, database]
---

# Audit log vs reconciliation

*Explained to the user in session 8 (they asked); not yet tested.*

**Audit log** (FR-SE-18, NFR-SE-11): an append-only record of who changed money-related things and when: refunds, price changes, admin overrides. It's for disputes ("I was charged twice"): every money movement can be traced from booking to gateway event. It must **survive a failed main transaction**, so it's written in its **own** transaction (the brief's "Independent Audit Log Transaction").

**Reconciliation** (FR-SE-17): a nightly job compares *your* records with *PayLoka's* settlement report and lists every disagreement: paid but not confirmed, confirmed but not paid, amount differs, refund missing. It's the backstop for bugs and lost webhooks you didn't foresee. How it runs safely is in [[jobs-on-multiple-instances]].

**What neither one covers:** events where no money moves, such as a checkout that fails before PayLoka (`CHECKOUT_FAILED`, see [[idempotent-checkout-retry]]). Those matter for observability, not for audit.

**Answers:** [[reconciliation-mismatches]] (background only)
**Sources:** [[stayeasy-brief]]
**Related:** [[jobs-on-multiple-instances]] · [[dual-write-problem]] · [[idempotent-checkout-retry]]
