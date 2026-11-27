# Phase 06: Camera replacement

**Status:** Planned / proposed
**Last updated:** 2026-11-27

## Objective
Make swapping a failed camera or switch a predictable, checked procedure.

## Planned
- Stage replacement hardware offline, review the generated configuration, block duplicate management addresses, verify connectivity, video and recording, then update the hardware inventory.

## Proposed
- **DHCP Option 82** or an equivalent port-based method, so an authorized replacement camera gets its location's designated address.

## Not tested
- Whether keeping the same IP preserves or simplifies the video platform's device association, credentials, licensing and recording setup.

## Exit criteria
- [ ] Workflow tested end to end on staged hardware.
- [ ] Option 82 approach confirmed or rejected with evidence.

## Limits
- Option 82 needs a compatible switch/relay, DHCP server policy and DHCP-capable cameras. It is not ordinary MAC port locking.
- The same IP does not guarantee the video platform accepts the device automatically.
- Requires backup, rollback and the approved change procedure.
