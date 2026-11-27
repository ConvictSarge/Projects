# Changelog

One entry per update, newest first. Versions track the phase reached (`v0.N` = phase N).

## [v0.3.0] - 2026-11-27

First public write-up. Covers phases 1 to 3.

### Phase 01 - Discovery
- Structured inventory from the paper runbook (54 documented locations) with source references.
- Contradictory VLAN and management-address records separated from missing ones.

### Phase 02 - Reconciliation
- Offline Windows CMD collector: read-only REST collection of VLANs, interfaces, LLDP, ARP and MAC tables; multi-generation API, session cookie and CSRF handling; one timestamped ZIP per run and a failed-export log. Latest run: 14 of 15 exports.
- First-pass cross-reference pipeline: endpoint evidence, VLAN summary and switch-path outputs.

### Phase 03 - Remediation
- Fixed VLAN membership and ingress PVID on a managed access switch. Live video restored; recording verification pending.

### Roadmap
- Phases 4 to 8 documented as planned / proposed work.
