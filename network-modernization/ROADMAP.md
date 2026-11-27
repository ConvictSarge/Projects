# Roadmap

_Last updated: 2026-11-27 · Current version: v0.3.0_

This roadmap changes as the project moves. Items move right along the status ladder only with evidence:

**Proposed → Planned → In progress → First pass → Done → Verified**

Other labels: **Not tested** (designed, no test yet) · **Not started** (scope not yet defined).

## Milestones

| Version | Milestone | Status |
|---|---|---|
| v0.1 | Paper runbook digitized; conflicts separated from gaps | Done |
| v0.2 | Offline collector field tested; first-pass cross-reference | Done |
| v0.3 | First remediation; live video restored | Done (recording not verified) |
| v0.4 | Camera inventory joined; desired-state profile schema | Planned |
| v0.5 | Vendor config generators with capability checks | Planned |
| v0.6 | Replacement workflow tested offline | Planned |
| v0.7 | Drift reports from recurring snapshots | Planned |
| v0.8 | Disaster recovery procedure | Not started |
| v1.0 | Replacement workflow running end to end, runbook regenerated from approved profiles | Planned |

## Items by phase

| Phase | Item | Status | Notes |
|---|---|---|---|
| 01 Discovery | Digitize paper runbook | Done | 54 documented locations; not a verified device count |
| 01 Discovery | Conflict vs. missing-record separation | Done | No legacy document treated as authoritative |
| 02 Reconciliation | Offline read-only collector | Done, field tested | 14/15 exports in latest run |
| 02 Reconciliation | Multi-generation API / session / CSRF handling | Field tested | |
| 02 Reconciliation | MAC/VLAN cross-reference pipeline | First pass | 1,234 observations, 46 VLANs, 161 switch/port/VLAN links |
| 02 Reconciliation | Missing management records | In progress | Video works where the management address was never seen |
| 02 Reconciliation | Relocated-hardware detection | Proposed (partial evidence) | Needs physical confirmation; transit paths cause false positives |
| 03 Remediation | VLAN membership + PVID fix | Done | Live video restored; recording not verified |
| 04 Standardization | Video-platform inventory join | Planned | Raw names/addresses stay internal |
| 04 Standardization | Canonical JSON desired-state profiles | Planned | Versioned, vendor-neutral, no secrets |
| 05 Infrastructure as code | Vendor-specific config generators | Planned | Validate capability and port mapping first |
| 06 Camera replacement | Offline staging + verification workflow | Planned | Backup, rollback, approved change procedure |
| 06 Camera replacement | DHCP Option 82 / port-based addressing | Proposed | Needs compatible switch/relay, DHCP policy and DHCP-capable cameras |
| 06 Camera replacement | Same-IP replacement in the video platform | Not tested | Same IP doesn't guarantee the platform accepts the device |
| 07 Drift detection | Snapshot vs. desired-state reports | Planned | Report only; no auto-remediation |
| 08 Disaster recovery | Config backup / restore procedure | Not started | Scope to be defined |
