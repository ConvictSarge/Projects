# One writer, read-only replicas: keeping a knowledge base consistent

**Status: complete (2026-12-11).**

## The problem

The same notes were being edited from several machines. Multiple writers on one folder means silent conflicts and lost edits, and nobody can say which copy is real.

## What I built

- A single-writer rule: one canonical host is the only place that accepts writes; every other machine is a read-only replica that syncs from it.
- Brought the sync notes up to date with the current layout, and marked the old historical rows instead of deleting them.
- A live infrastructure map (nodes, storage and backup status read from the virtualization API) and a dated addendum to an older health check, with backup storage re-verified as active.

```mermaid
flowchart LR
    W[Canonical writer] -- sync --> R1[Read-only replica A]
    W -- sync --> R2[Read-only replica B]
    R1 -. no writes .-> X[Rejected]
    R2 -. no writes .-> X
```

## How it was tested

- Verified the inventory with actual reads through the virtualization API (both nodes online, backup storage active again).
- Confirmed replicas are read-only and the historical rows are marked, not removed.

## What it showed

A clear ownership rule turns "which copy is right?" into "the writer is right, everyone else mirrors it." The map is now a real inventory rather than a remembered one.

## Tools

File sync, read-only replica policy, Proxmox API reads, markdown documentation.

## Limits

This is a documentation and policy record; it does not itself change the sync software.

## Skills shown

Configuration management, data consistency, virtualization inventory, documentation.
