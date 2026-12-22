# Keeping test data out of real operational numbers

**Status: complete (2026-12-11).**

## The problem

My automation ran against a database that mixes live data and test data. Several operational counts did not filter test rows, so the nightly "overdue invoices" figure was entirely test data - 22 of 22 - and dozens of test-titled alerts reached me as if they were real. Two coordination workflows were also running in the production path while labelled as test.

## What I built

- Added an "is test" exclusion to the receivables sub-queries and to every other operational count in that workflow, auditing it end to end.
- Verified the feed's test fence (test rows route to a test sink, and a real route is null for them).
- Renamed the two coordination workflows so their labels matched what they actually do.

```mermaid
flowchart LR
    L[(Live data)] --> C[Operational counts]
    T[(Test data)] --> F{Test fence}
    F -- test --> S[Test sink]
    F -- live --> C
    C --> A[Alerts to me]
```

## How it was tested

- Re-read the counts after the change: they now reflect live data only.
- Feed fence check: 22 of 22 cases correct, test route null.

## What it showed

Numbers are only useful if test rows cannot inflate them. After the fix, the count reflects real work, and test alerts stay in the test sink instead of my inbox.

## Tools

PostgreSQL (SQL predicates), n8n, Discord alerting.

## Limits

The fix covers the counts I audited in that workflow; any new count has to add the same predicate.

## Skills shown

SQL, data hygiene, alerting, auditing, workflow labelling.
