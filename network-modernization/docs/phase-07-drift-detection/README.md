# Phase 07: Drift detection

**Status:** Planned
**Last updated:** 2026-11-27

## Objective
Catch configuration drift before it causes an outage, and keep the runbook accurate.

## Planned
- Compare recurring read-only snapshots with the approved desired-state profiles.
- Produce exception reports and regenerate the human-readable runbook from the profiles.

## Exit criteria
- [ ] Drift report produced from a real snapshot run.
- [ ] Runbook regenerated from approved profiles.

## Limits
- Report only. No automatic remediation until it is separately authorized and validated.
