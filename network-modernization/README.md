# Network Modernization

**Offline multi-vendor network reconciliation and configuration-as-code for IP video infrastructure.**

![Project](https://img.shields.io/badge/project-active-blue) ![Current phase](https://img.shields.io/badge/current%20phase-02%20reconciliation-orange) ![Phases complete](https://img.shields.io/badge/phases%20complete-1%20of%208-lightgrey) ![Version](https://img.shields.io/badge/version-v0.3.0-informational)

> **This is a living, multi-phase project.** The repo is updated as each phase moves forward. Phases 1 to 3 have real results. Phases 4 to 8 are the **roadmap, not finished features**. Every status below is backed by evidence or labelled as planned. See [ROADMAP.md](ROADMAP.md) and [CHANGELOG.md](CHANGELOG.md).

_Last updated: 2026-11-27_

## The problem

An isolated, mixed-vendor IP video network had drifted away from its documentation. The paper runbook contradicted itself, the live switch configurations didn't match it, and no single record could be trusted as the source of truth. Cameras dropped off and nobody could say with confidence which switch port, VLAN or management address each location was meant to have.

The goal: rebuild an evidence-based picture of the network, restore service, and replace tribal knowledge with a maintainable, repeatable workflow.

## Constraints

- **No internet.** The network is air-gapped. Everything runs from a Windows admin laptop.
- **No new tooling.** No PowerShell modules, no cloud services, no installs. Only `cmd`, `curl` and the archive utilities already on the machine.
- **Mixed vendors and firmware.** Several generations of switch APIs on one network.
- **Read-only collection.** Discovery must never change a device.

## Phases

```mermaid
flowchart LR
  P1["01 Discovery<br/>DONE"]:::done --> P2["02 Reconciliation<br/>IN PROGRESS"]:::active
  P2 --> P3["03 Remediation<br/>INITIAL FIX DONE"]:::active
  P3 --> P4["04 Standardization<br/>PLANNED"]:::planned
  P4 --> P5["05 Infrastructure as code<br/>PLANNED"]:::planned
  P5 --> P6["06 Camera replacement<br/>PLANNED"]:::planned
  P5 --> P7["07 Drift detection<br/>PLANNED"]:::planned
  P6 --> P8["08 Disaster recovery<br/>NOT STARTED"]:::planned
  P7 --> P8
  classDef done fill:#2e7d32,color:#fff
  classDef active fill:#ef6c00,color:#fff
  classDef planned fill:#9e9e9e,color:#fff
```

| # | Phase | Status | Write-up |
|---|---|---|---|
| 01 | Discovery | ✅ Done | [docs/phase-01-discovery](docs/phase-01-discovery/README.md) |
| 02 | Reconciliation | 🟠 First pass done; open items in progress | [docs/phase-02-reconciliation](docs/phase-02-reconciliation/README.md) |
| 03 | Remediation | 🟠 Initial fix done; recording not yet verified | [docs/phase-03-remediation](docs/phase-03-remediation/README.md) |
| 04 | Standardization | ⬜ Planned | [docs/phase-04-standardization](docs/phase-04-standardization/README.md) |
| 05 | Infrastructure as code | ⬜ Planned | [docs/phase-05-infrastructure-as-code](docs/phase-05-infrastructure-as-code/README.md) |
| 06 | Camera replacement | ⬜ Planned / proposed | [docs/phase-06-camera-replacement](docs/phase-06-camera-replacement/README.md) |
| 07 | Drift detection | ⬜ Planned | [docs/phase-07-drift-detection](docs/phase-07-drift-detection/README.md) |
| 08 | Disaster recovery | ⬜ Not started | [docs/phase-08-disaster-recovery](docs/phase-08-disaster-recovery/README.md) |

## Results so far

- **54 documented locations** transcribed from the paper runbook into a structured inventory. (Documented locations, not a verified device count.)
- **Offline read-only collector** (Windows CMD + `curl` over the switches' REST APIs). It copes with several API generations, per-device session cookies and CSRF, keeps going past unreachable devices, and writes one timestamped ZIP per run. Latest field run: **14 of 15** expected exports.
- **Cross-reference pipeline, first pass:** **1,234** MAC/VLAN observations (not a camera count), **46** VLAN summary records and **161** switch/port/VLAN relationships.
- **Live video restored** after correcting VLAN membership and ingress PVID on an access switch.

## Lessons so far

- **Service and management are different questions.** Some locations had working live video while their documented management address never appeared on the network.
- **A shared path isn't an access port.** A MAC seen behind an aggregation trunk tells you the direction, not the final port.
- **Flag, don't fix.** Location/identity/path mismatches are flagged for physical confirmation, never auto-reassigned.

## How this repo evolves

- Each phase has its own folder under `docs/` with the same sections: **Objective, Status, Done, In progress, Next, Exit criteria, Evidence, Limits**. New phases start from [docs/PHASE-TEMPLATE.md](docs/PHASE-TEMPLATE.md).
- A phase is marked done only when its exit criteria are met and the evidence is written down.
- Versions follow the phases: `v0.N` means work has reached phase N. `v1.0` is the full replacement workflow running end to end.
- Every update gets a [CHANGELOG](CHANGELOG.md) entry, and the badges, phase table and "Last updated" date above are refreshed.
- Code is added to `collectors/`, `parsers/`, `schemas/` and `configuration-generators/` only after it has been sanitized and approved for publication. Until then, those folders describe what is coming.

## Repository layout

```
network-modernization/
├── README.md
├── ROADMAP.md
├── CHANGELOG.md
├── docs/
│   ├── PHASE-TEMPLATE.md
│   ├── phase-01-discovery/
│   ├── phase-02-reconciliation/
│   ├── phase-03-remediation/
│   ├── phase-04-standardization/
│   ├── phase-05-infrastructure-as-code/
│   ├── phase-06-camera-replacement/
│   ├── phase-07-drift-detection/
│   └── phase-08-disaster-recovery/
├── collectors/                 # offline read-only collection scripts
├── parsers/                    # export normalization and cross-reference
├── schemas/                    # desired-state profile schema (planned)
├── configuration-generators/   # vendor adapters (planned)
├── tests/
└── examples/                   # sanitized, synthetic sample data only
```

## Sanitization and safety

- Published here: sanitized examples and approved code only. No site names, addresses, topology, credentials, authentication material, exact endpoints, camera names or raw exports.
- Collection is read-only.
- Only verified, approved profiles are eligible for deployment, and profiles never contain secrets.
- Every change needs a backup, a rollback path and the site's approved change procedure.
- No automatic remediation until it is separately authorized and validated.
