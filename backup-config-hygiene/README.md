# Backup and configuration hygiene

**Status: complete (2026-12-11 to 2026-12-12).**

## The problem

Backups and configs rot quietly. Duplicate and sync-conflict copies pile up, scheduled-task definitions go stale, exported workflow JSON is never checked, and canonical records go missing from the vault. Each is harmless alone; together they make the sentence "I have a backup" untrue.

## What I built

- **Audited the automation exports:** two export sets of 363 and 369 workflow JSON files, all of which parse, plus 25 SQL patches and the build-standards outputs. No SQL patch was executed.
- **Cleaned stale scheduled-task definitions** in the assistant's task store, keeping timestamped backups of the originals.
- **Archived 354 duplicate or sync-conflict copies** and re-pointed 7 link targets across 10 live files; ownership was made uniform.
- **Recovered five missing completion records**: located on the source machine, copied into the vault through the vault service, and hash-verified on arrival. The decision log was backfilled and the review queue refreshed.

```mermaid
flowchart LR
    D[354 duplicate and conflict copies] -->|moved out| AR[(Archive)]
    S[Stale task definitions] -->|cleaned, backups kept| M[Task store]
    E[Workflow exports] -->|all parse| B[Backup set]
    R[Missing records] -->|copied, hash-verified| V[(Canonical vault)]
```

## How it was tested

- Every exported JSON file was parsed; any failure would have been named.
- The task store was read back after the cleanup, with the backups kept.
- The 7 link targets were checked in the 10 live files that used them.
- The five recovered records were SHA-256 verified on the vault.

## What it showed

"Backed up" now means checked: the exports parse, the duplicate shadows are archived, stale definitions are gone, and the five missing records are back and verified rather than assumed.

## Tools

n8n export JSON, the assistant's scheduled-task store, file-sync conflict handling, SHA-256, the vault MCP service.

## Limits

The retained SQL patches were not applied - they are kept for reference, not run. Recovering the records needed the source machine, which held the originals.

## Skills shown

Backup verification, configuration hygiene, duplicate resolution, hash verification, documentation.
