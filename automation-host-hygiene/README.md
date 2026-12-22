# Keeping an automation host from fighting itself

**Status: applied and read back (2026-12-10 to 2026-12-11).**

## The problem

A busy automation host accumulates trouble quietly: runs that overlap themselves, temp space with no ceiling, old test instances still around, and legacy schedules nobody watches. None of it is a single outage; together they are how a host slowly stops being trustworthy.

## What I built

- **Bounded the message poller** to one run at a time (overlap went from 11 to 1) and removed an orphaned node from the test copy.
- **Capped temp space** at 1 GB (a tmpfs), so a runaway job cannot fill the host's disk.
- **Retired an old test instance**: stopped cleanly, shut down gracefully, its data volume kept, and removed from active service.
- **Disabled scheduled inference on seven legacy agents** (validated and published) while keeping their workflows and tools intact.

```mermaid
flowchart LR
    H[Automation host] --> P[Message poller: one run at a time]
    H --> T[Temp space: 1 GB cap]
    H --> L[Legacy schedules: disabled]
    H --> X[Old test instance: retired, data kept]
```

## How it was tested

- Poller re-validated after the change: 80 and 79 runs on the two pollers, 0 errors, longest run 3.7 seconds.
- The temp cap confirmed live after a reboot.
- The retired instance live-checked as not running.
- The legacy schedules read back as disabled and published.

## What it showed

The host does less unneeded work and has less room to fail, and nothing was lost: workflows and tools stayed intact, and the retired instance's data was kept.

## Tools

n8n, Proxmox and LXC, Linux tmpfs, configuration patching.

## Limits

These are several small independent fixes rather than one system; the poller was measured over a short window, not a full day.

## Skills shown

Capacity hygiene, concurrency control, retirement with data retention, configuration change with read-back.
