# When a hand-off fails, someone has to own it

**Status: complete (2026-12-11).**

## The problem

Work is handed from one service to another. When a hand-off failed, the row was marked failed and then nothing happened: no retry, no reassignment, no escalation. Some failed rows - including high-priority work - simply sat there. Returns could also die the same way, with no one acknowledging them.

## What I built

In the existing dispatcher and reconciler:

- **bounded re-claim:** transient or provider-wide failures are re-queued with backoff,
- a **failed-reclaims** dispatcher step,
- **escalation after a bound:** after a time or attempt limit, one ledger task and, for high-priority work, one note to me,
- an **acknowledgement deadline** for returns.

```mermaid
stateDiagram-v2
    [*] --> Failed
    Failed --> Retry: transient, within bound
    Retry --> Done: succeeds
    Retry --> Failed: fails again
    Failed --> Escalated: bound reached
    Escalated --> [*]
    Return --> Acknowledged: deadline met
    Return --> Escalated: no acknowledgement
```

## How it was tested

- Ran fixtures covering re-queue, the bound, escalation and the return deadline; they passed.
- Dispositioned the existing failed rows.

## What it showed

A failed row can no longer disappear quietly: it is retried, and if that does not work it is escalated to a named place with an accountable person.

## Tools

n8n dispatcher and reconciler, PostgreSQL ledger, fixture testing.

## Limits

The bound is a policy choice (time or attempts) and can be tuned; the existing backlog was dispositioned once.

## Skills shown

Operations, workflow design, failure handling, SQL, testing.
