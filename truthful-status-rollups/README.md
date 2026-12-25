# Truthful Status Rollups When the Roster Changes

## Problem
A daily status rollup across a team of automated "leaders" was built against an old roster. When the roster changed (fewer leaders, one explicitly exempt from a particular check), the rollup kept expecting the old count, got zero matches, and reported "no blockers, no risks" - which looked healthy but was actually silent failure: it had stopped measuring anything.

## Approach
I rewrote the consolidation logic against the current roster, added an explicit "exempt, with reason" state for the one leader that genuinely shouldn't report on this check, and made a missing input report as UNKNOWN rather than silently rolling up to zero. I proved it with rollback-tested cases rather than just reading the new code.

## Result
The rollup now reflects the real roster, distinguishes "nothing to report" from "didn't hear from this component," and no longer reports a clean bill of health when it actually received nothing.

## Lesson
A status rollup that can't tell the difference between "everything's fine" and "I got no data" will eventually tell you everything's fine right before an outage. Zero and unknown are different values, and conflating them is a silent-failure bug wearing a dashboard.
