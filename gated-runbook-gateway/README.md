# A runbook gateway with an explicit authority switch

**Status: gateway validated 11/11 (2026-12-10); runbook provisioned and TEST-proven (2026-12-11).**

## The problem

Maintenance actions - recovering a guest, applying updates - are powerful and easy to get wrong from an ad-hoc shell. I wanted them to run only through a gateway that validates each runbook and checks an explicit authority state on every run, so a single switch decides whether anything may execute.

## What I built

- A **Runbook Gateway** that holds the runbooks, routes a known runbook to its executor and refuses anything it does not know.
- An explicit **authority switch that only I can set**, read on **every** run.
- Two runbooks: **guest recovery** and **maintenance update**. Each carries its own guards: cluster quorum must be present, a backup must exist before an update, only permitted guests are in scope, and each guest has a 24-hour limit.
- An append-only audit log for every run, chained so a removed or edited row shows.
- No new credential was created for any of it.

```mermaid
flowchart TD
    C[Run request] --> K{Known runbook?}
    K -->|no| X[Refused]
    K -->|yes| S{Authority switch LIVE?}
    S -->|no| X
    S -->|yes| G{Guards: quorum, backup, scope, 24h limit}
    G -->|fail| X
    G -->|pass| E[Run, then health check]
    E --> A[(Append-only audit)]
```

## How it was tested

- The gateway validated **11/11** on 2026-12-10, with the authority switch read as LIVE in every run.
- In a TEST executor with simulated targets: lost quorum was refused, an update with no backup was refused, and an unknown runbook was refused.
- A recovery against a guest outside the permitted scope was refused by the platform's own permissions; the runbook then rolled back, escalated and wrote a valid audit chain.
- On three isolated test guests, the maintenance runbook took a snapshot, patched 89 packages and passed its health check. The test guests were removed afterwards.

## What it showed

The runbooks refuse unsafe states on their own: no quorum, no backup, wrong guest, unknown runbook. Recovery and patching can go through a governed, audited path instead of a raw shell, without a new credential.

## Tools

n8n, the runbook gateway, Proxmox, existing API tokens, an isolated TEST instance.

## Limits

The authority switch was only observed set to LIVE; refusal with the switch off is designed in but was not exercised in this record. Patching was qualified on isolated test guests, not on production guests.

## Skills shown

Access control, runbook design, least privilege, TEST validation, infrastructure operations.
