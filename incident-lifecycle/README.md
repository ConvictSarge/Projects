# Making an incident log tell the truth

**Status: complete (2026-12-11).**

## The problem

My monitoring wrote an incident row every time a check failed, so the same problem appeared many times (one SSL check alone wrote its row up to three times). Nothing resolved rows automatically. The backlog grew to 254 unresolved rows, some from weeks earlier - which means the log was noisy enough to be ignored, and an ignored alert is worse than none.

## What I built

- **Deduplication** in the incident guard: an identical unresolved row (same writer, kind, target and detail hash) is dropped.
- **Auto-resolve** wired into the SSL and backup report workflows (and the duplicate check beside them).
- A **daily triage** job: a renewal record per stale high-severity item, one aggregate note to me at 72 hours, published through the normal summary path.
- A **one-time backlog disposition** of 53 stale rows - marked, none deleted.

```sql
-- shape of the dedupe, sanitized
IF EXISTS (
  SELECT 1 FROM ops.incident_log
  WHERE resolved_at IS NULL
    AND writer = $1 AND kind = $2 AND target = $3
    AND detail_hash = $4
) THEN RETURN NULL;   -- drop the duplicate
END IF;
```

```mermaid
flowchart TD
    F[A check fails] --> Q{Same problem already open?}
    Q -->|yes| D[Duplicate dropped]
    Q -->|no| O[One open row]
    O -->|check clears| R[Closes itself: SSL and backup checks]
    O -->|still open at 72h| N[Daily triage sends me one combined note]
```

## How it was tested

- Dedupe in a rolled-back transaction: 3 identical rows in -> 1 row kept.
- Triage fixture: 419/420 cases as expected.
- Backlog disposition counted; unresolved went **254 -> 201**.

## What it showed

One problem now produces one open row, resolved ones close themselves, and the remaining backlog is smaller and honest. I recorded what was *not* done rather than implying full coverage: auto-resolve is not yet in every writer.

## Tools

PostgreSQL, n8n, transactional SQL testing.

## Limits

Auto-resolve was added to two report workflows, not to the self-heal and uptime writers. A few old rows were left for evidence.

## Skills shown

Operations, incident management, SQL, automation, data hygiene, honest reporting.
