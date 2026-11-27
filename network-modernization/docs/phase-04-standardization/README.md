# Phase 04: Standardization

**Status:** Planned
**Last updated:** 2026-11-27

## Objective
Define one approved, vendor-neutral desired state per location.

## Planned
- Join the authorized video-platform camera inventory with the observed IP/MAC evidence to confirm camera identity and location.
- **Canonical JSON profiles**, versioned and keyed by location: management settings, VLAN membership, PVID, uplink/access role, PoE requirement.

## Exit criteria
- [ ] JSON schema published in `schemas/` with sanitized examples.
- [ ] Profiles exist for every confirmed location and are reviewed and approved.

## Limits
- Only verified, approved profiles become eligible for deployment.
- Profiles never contain secrets. Raw camera names, addresses and locations stay internal.
