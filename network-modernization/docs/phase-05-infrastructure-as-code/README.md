# Phase 05: Infrastructure as code

**Status:** Planned
**Last updated:** 2026-11-27

## Objective
Generate model-specific switch configuration from the approved profiles instead of configuring by hand.

## Planned
- Vendor adapters in `configuration-generators/` that translate a JSON profile into each switch model's configuration.
- Check hardware capability and port mapping before anything is provisioned.

## Exit criteria
- [ ] Generators produce reviewable configs for each switch model on site.
- [ ] Tests in `tests/` cover capability checks and port mapping.

## Limits
- JSON is the source format, not something switches import. Each vendor needs its own adapter.
