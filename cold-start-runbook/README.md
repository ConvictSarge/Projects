# Recovering a whole lab in the right order

**Status: runbook written and start order applied (2026-12-11); not yet exercised end to end.**

## The problem

After a power loss everything tries to start at once. The storage array, the hypervisors and the services come up in a random order, so things that need quorum or a mounted share fail - and then look "broken" when they are only early.

## What I built

A cold-start runbook with an explicit dependency order, plus a startup policy (order and delay) applied to each guest so the platform starts them in sequence instead of all at once.

```mermaid
flowchart TD
    A[Network core] --> B[Storage array and its host]
    B --> C[Hypervisor nodes - quorum]
    C --> D[Shared mount, with retry]
    D --> E[DNS, hub, database, automation]
    E --> F[Home and customer services]
```

## How it was tested

- Applied the policy from a node shell with the authorized CLI and read every guest's startup order back.
- A few guests I want to keep off at boot stay off.

## What it showed

The intended order is now enforced by the platform, not by memory. A full cold start has not been rehearsed end to end, so I call it what it is: runbook written, policy live, whole sequence unproven.

## Tools

Proxmox startup policy (order, delay, onboot), runbook drafting, read-back verification.

## Limits

No end-to-end cold-start test. The order reflects the current inventory.

## Skills shown

Disaster recovery, dependency mapping, virtualization, documentation, verification.
