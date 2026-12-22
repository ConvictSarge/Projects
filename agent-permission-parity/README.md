# Making two hosts enforce the same agent permissions

**Status: complete (2026-12-11). 70 of 70 measured cases pass on each host.**

## The problem

I run the same coding agent on two machines, and its permission rules had drifted apart. Measured against a fixed set of cases, each host passed 61 of 70. Nine cases that were supposed to be handled by policy were not - which means the agent could do something on one host that it could not on the other, or the reverse.

## What I built

I applied the necessary fixes to **both** hosts, each with a verified backup and a written rollback, then re-measured with the project's own runner. Every change tightens or holds the policy - none loosens it - and no model, session cap or access of mine was changed.

## How it was tested

- Re-ran the same 70-case runner on each host after the change: **70/70 pass on each** (was 61/70).
- The four tracked cases owned by another project were unchanged.
- Backups with `SHA256SUMS` and a `ROLLBACK.md` were written on both hosts first.

## What it showed

Permission drift is measurable, and it can be closed without loosening anything: the nine fixed cases are stricter-or-equal policy, and the cases that were already correct still pass. A rollback exists for each host.

## Tools

Agent permission settings (JSON), a verification runner, SHA-256 manifests, rollback runbooks.

## Limits

No isolated TEST instance of the agent service was available, so parity was measured by the runner rather than by live attack scenarios.

## Skills shown

Least privilege, security hardening, configuration management, verification, careful change control.
