# Phase 02: Reconciliation

**Status:** In progress (first pass done)
**Last updated:** 2026-11-27

## Objective
Collect what the network is actually doing, read-only, and reconcile it against the documented records.

## Done
- **Offline collector** in Windows CMD using only the `curl` and archive tools already on the laptop. No PowerShell modules, no cloud.
  - Collects VLANs, interfaces, LLDP, ARP and MAC forwarding tables over each switch's REST API. Read-only requests only.
  - Handles several API generations, per-device session cookies, CSRF requirements and legacy resource paths.
  - Keeps going past unreachable devices, records failed exports, and writes one timestamped ZIP per run.
  - Latest field run: **14 of 15** expected exports from the connected aggregation switches. One MAC table was back-filled from an earlier snapshot.
- **Cross-reference pipeline (first pass):** ARP and MAC-table observations joined on normalized MAC + VLAN, then correlated with interfaces and LLDP and compared with documented candidates.
  - **1,234** unique MAC/VLAN observations
  - **46** VLAN summary records
  - **161** switch/port/VLAN relationships, with shared trunks kept apart from access-switch evidence

## In progress
- **Missing management records.** Some locations have working live video but their documented management address was never observed. Separating "service is up" from "device is manageable".
- **Relocated hardware detection (proposed, partial evidence).** Compare expected location with independent camera identity and observed path. Mismatches are flagged, never auto-reassigned.

## Next
- Second pass once the video-platform camera inventory is joined (phase 04).

## Exit criteria
- [x] Collector field tested across the API generations on site.
- [x] First-pass endpoint, VLAN and switch-path outputs produced.
- [ ] Each documented location resolved to confirmed, conflicting or missing, with evidence.
- [ ] Relocation flags physically confirmed or cleared.

## Limits
- 1,234 observations is not a camera or device count.
- Observed VLAN groups don't prove the intended configuration.
- A shared aggregation path doesn't establish the final camera access port; transit paths can create false positives.
- Authentication material and exact endpoints are not published.
