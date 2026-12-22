# Recording a payment exactly once

**Status: applied and validated (2026-12-10). Live nightly run pending at the time of writing.**

## The problem

A payment webhook or reconciliation poll is not delivered exactly once. If the same paid invoice is processed twice, a naive handler records it twice - a duplicate ledger entry, or a second welcome email and account invitation. Money paths need idempotency, not hope.

## What I built

A reconciliation step that records a paid Square invoice **exactly once**:

- an `UPDATE` guarded by `square_paid_seen_at IS NULL` and by the CRM invoice actually being paid,
- a separate customer-facing branch: the welcome and the vault invitation run only on the *released* branch, so merely recording a payment sends nothing.

```sql
-- shape of the guard, sanitized
UPDATE ledger.invoices
SET    square_paid_seen_at = now()
WHERE  square_invoice_id   = $1
  AND  square_paid_seen_at IS NULL     -- first time only
  AND  crm_invoice_paid    = true;     -- never on an unpaid invoice
```

```mermaid
flowchart TD
    E[Paid invoice seen] --> U{Already recorded?}
    U -->|yes| N[No-op]
    U -->|no| P{CRM invoice exists and is paid?}
    P -->|no| N2[Nothing]
    P -->|yes| R[Record once]
    R --> B{Released by a person?}
    B -->|no| S[Nothing sent]
    B -->|yes| W[Welcome and invitation]
```

## How it was tested

- On an isolated TEST store: a paid invoice updates **once**; a second run is a **no-op**; an unpaid invoice and one with no CRM invoice do **nothing**.
- Checked against the live schema read-only.
- Both workflows validated with 0 errors.

## What it showed

Re-running the handler is safe, and recording a payment never triggers a customer message by itself. The one-time customer action stays on the branch that a human releases.

## Tools

PostgreSQL, the Square API, n8n.

## Limits

The logic was proven in TEST; the live nightly run was still pending when recorded.

## Skills shown

Idempotency, SQL guards, payment integration, separation of concerns, test design.
