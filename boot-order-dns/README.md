# A boot-order race that took down DNS, egress and alerts

**Status: complete (2026-12-11).**

## The problem

After a host reboot, the DNS resolver came up before the network was ready. Name resolution failed, so everything that depends on it failed quietly: outbound traffic, the heartbeat, and alert delivery. The services looked "up" while the machine was effectively offline.

## What I built

I changed the boot order so the resolver starts only after the network is up, then verified the whole chain instead of just restarting the service.

```mermaid
flowchart TD
    A[Host boots] --> B{Network ready?}
    B -- no --> C[Resolver starts early]
    C --> D[DNS lookups fail]
    D --> E[No egress; heartbeat and alerts stop]
    B -- yes --> F[Network up]
    F --> G[Resolver starts after network]
    G --> H[DNS resolves]
    H --> I[Egress, heartbeat and alerts resume]
```

## How it was tested

- Applied the ordering fix and watched the resolver start after the interface was up.
- Verified outbound connectivity and that the heartbeat and alert messages were delivered again.
- Confirmed no execution errors after recovery, and re-checked the live state later.

## What it showed

The failure was an ordering race, not a broken resolver: fixing *when* it starts fixed everything downstream. I confirmed the production recovery myself after the live check.

## Tools

Linux boot ordering (service dependencies), DNS resolver configuration, alerting.

## Limits

The fix is specific to this host's boot sequence; other hosts were not changed.

## Skills shown

Networking, DNS, root-cause analysis, service dependencies, live verification.
