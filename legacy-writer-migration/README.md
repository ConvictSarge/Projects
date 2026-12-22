# Closing the last writer that bypassed the shared publish path

**Status: complete (2026-12-11).**

## The problem

Summaries were being written to the coordination log by more than one route. Some old automation inserted rows directly instead of going through the shared publish function, so a summary could skip the registration, formatting or checks that the shared path applies. That makes the log inconsistent and hard to trust.

## What I built

- An inventory of the automation estate (hundreds of workflows) plus the host scripts, to find every direct writer.
- Found that the legacy agents already used registered shared-workflow writers; the last direct insert (a disabled node) was changed to call the shared publish function, and its writer was registered.
- Confirmed the test clones are inactive and read-only.

```mermaid
flowchart LR
    A[Legacy automation] -- direct insert --> L[(Coordination log)]
    B[Shared publish] --> R[Registered writer] --> L
    A -->|migrated| B
    style A stroke-dasharray: 4 4
```

## How it was tested

- Workflow validated with 0 errors.
- Role test passed for the restricted writer identity.
- Re-ran the inventory so nothing else writes directly.

## What it showed

Every writer now goes through one registered path, which is what makes the log auditable. The inventory is the important part: the last bypass was found by looking, not by a failure.

## Tools

n8n, PostgreSQL, role-based access, scripted inventory.

## Limits

The inventory is a point-in-time record; the restricted writer role is the ongoing backstop.

## Skills shown

Data integrity, SQL, access control, inventory at scale, validation.
