# Fixing a knowledge-base access gate that pointed at dead paths

**Status: complete (2026-12-10, feed corrected live 2026-12-18).**

## The problem

My notes and documents live in a vault served through a gate that checks an access-control list of path patterns. After a reorganization, **9 of the 11 patterns pointed at paths that no longer existed**. The result was quiet: agents could not read what they were supposed to, and appends to the decision log failed. Nothing crashed; things just silently did not happen.

## What I built

- Updated the access-control patterns to the current layout and confirmed each one resolves to a real path.
- Re-pointed the operations that depend on the layout: the decision-log write path, dashboard feeds and path-qualified links.
- Refreshed the vault map, home and index pages.
- Pointed the export guard at a single registry of restricted artifacts instead of scattered lists.
- Later: the status dashboard was changed to read the master status register **directly** on each refresh, with a short cache, instead of an obsolete derived file - and to report read/parse failures instead of showing stale cards.

```mermaid
flowchart LR
    A[Agent or tool] --> G{Vault gate: path pattern resolves?}
    G -->|yes| P[Read or scoped write]
    G -->|no| D[Denied]
    P --> V[(Vault)]
    DB[Status dashboard] -->|reads directly, short cache| REG[(Status register)]
    DB -.->|read fails| E[Shows the error, not old cards]
```

## How it was tested

- Every access-control pattern checked to resolve.
- Dashboard: 8/8 TEST cases, a validate-only parse pass, an independent non-author review (CLEAR), then a live check returning 200 and reading the cards back correctly.

## What it showed

A permissions problem can look like "the agent is dumb" when it is really "the agent is locked out." Fixing the paths restored reads and writes, and sourcing the dashboard from the canonical register removed a whole class of stale-information bugs.

## Tools

JSON access-control lists, an MCP-based vault service, n8n, markdown documentation.

## Limits

The dashboard's incident count is a separate issue (tracked elsewhere); this change fixed the register feed, not every counter.

## Skills shown

Access control, path and permission governance, documentation, monitoring, root-cause analysis.
