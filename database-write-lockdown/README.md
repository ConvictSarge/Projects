# Locking down privileged database writes and the ledger

**Status: applied and validated (2026-12-08 to 2026-12-10).**

## The problem

Two ways a database could be changed without anyone meaning it: privileged functions that the default PUBLIC role could execute, so any caller could reach them; and a ledger that could be edited in place with no row hash, so a history could be rewritten silently.

## What I built

- **Closed PUBLIC execute on the privileged functions** in the CRM database. None remains executable by PUBLIC.
- **Made the ledger immutable:** in-place edits are prevented and rows carry a hash, so a rewritten row is detectable.

```mermaid
flowchart LR
    P[Any role, by default] -.->|EXECUTE revoked from PUBLIC| F[Privileged functions]
    G[Roles granted explicitly] --> F
    F --> D[(CRM data)]
    U[In-place ledger edit] -.->|prevented| L[(Ledger)]
    L --> H[Row hash makes a rewrite visible]
```

## How it was tested

- Checked that zero privileged functions remain PUBLIC-executable in the CRM database.
- The ledger immutability was implemented and validated against the in-place-edit case.

## What it showed

A caller can no longer reach those functions by default, and a ledger row cannot be quietly rewritten: the hash makes a change visible.

## Tools

PostgreSQL, roles and grants, SECURITY DEFINER functions, row hashing.

## Limits

These guards cover the CRM database and its ledger. They do not stop someone who holds full database-owner rights.

## Skills shown

Database security, least privilege, data integrity, verification.
