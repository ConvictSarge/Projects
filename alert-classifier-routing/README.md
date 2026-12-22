# Routing routine alerts through a classifier instead of straight to me

**Status: complete (2026-12-12).**

## The problem

Every watchdog alert landed on me the same way, whether it was a routine operational notice or an emergency. That flattens urgency: if everything is a ping, nothing is.

## What I built

The alert intake now sends routed, non-urgent watchdog alerts through an operational classifier, which turns them into a structured task and a single decision item instead of a raw message. Urgent and emergency paths are untouched.

```mermaid
sequenceDiagram
    participant W as Watchdog
    participant I as Alert intake
    participant C as Classifier
    participant Q as Work queue
    participant M as Me
    W->>I: alert
    alt routine
        I->>C: OPERATIONAL (non-urgent)
        C->>Q: one task + one decision item
    else urgent or emergency
        I->>M: direct alert, path unchanged
    end
```

## How it was tested

- Took a backup and recorded a one-line diff before applying.
- Replayed a routed fixture in a rolled-back transaction with the real code: it produced one task, a summary marked operational, and one decision item - and nothing went to the test sink.
- Confirmed the intake cursor matched, so the fixture was genuinely the next item.

## What it showed

Routine alerts can become actionable structure without touching the urgent path. The change is one function body with an unchanged permission set, and the urgent and emergency routes are the same code as before.

## Tools

PostgreSQL functions, n8n, transactional testing, diff review.

## Limits

The classifier only handles the two watchdog sources I routed; other sources still take the direct path by design.

## Skills shown

Operations, SQL, alert design, careful production change with rollback, testing.
