# Making an outage detector tell the truth

**Status: root cause fixed and verified live (2026-12-12); pause mechanism proven in an isolated rig.**

## The problem

An agent-outage watchdog could report "agents unreadable" when the real situation was different: a health query returned nothing, and the handler turned that into a null that was labelled as unreadable. The label pointed at the wrong cause, so whoever read it would look in the wrong place.

## What I built

- Fixed the health handler so a missing agent list is no longer reported as "unreadable".
- The watchdog now reports the **measured** reason - no successful leader dispatch within 24 hours - and stays DEGRADED until a dispatch succeeds again.
- Built a pause-and-restore package for leader schedules, so a failing leader can be paused cleanly and restored later. It is proven in an isolated test instance, not yet used live.

```mermaid
flowchart TD
    Q[Health query returns nothing] -. "old: labelled agents unreadable (removed)" .-> X[Wrong cause shown]
    Q --> M[Measure the last successful leader dispatch]
    M --> C{Success in the last 24 hours?}
    C -->|no| DG[DEGRADED, with the measured reason]
    C -->|yes| OK[Healthy]
    DG -->|a dispatch succeeds| OK
```

## How it was tested

- A live watchdog run recorded the corrected degraded reason after the fix.
- The pause/restore package was exercised in an isolated test instance of the automation platform across many cases (normal pause, restore and rollback; renamed-draft refusal; a newer schedule edit preserved; lost-response retry with no republish; rejected publish; read-back recovery), with an independent review returning PASS.

## What it showed

The detector now says what it actually measured. That matters more than the wording: a truthful reason sends you to the real problem, and the DEGRADED state clears only when the underlying dispatch succeeds.

## Tools

n8n, a PostgreSQL SECURITY DEFINER health function, an isolated n8n test instance, Proxmox and LXC.

## Limits

The pause/restore mechanism was proven in the isolated rig, not cut over in this record. The detector fix addresses the reason shown, not the availability of the leaders themselves.

## Skills shown

Root-cause analysis, monitoring design, database functions, isolated testing, independent review, honest reporting.
