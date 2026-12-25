# A Fail-Closed, Multi-Agent Consensus Mechanism

## Problem
Several autonomous agents in a system occasionally need to agree on something (a proposal that affects more than one of them) without a human in the loop for every instance, but also without any single agent being able to just decide unilaterally and act.

## Approach
I built a small three-agent quorum mechanism: a proposal is opened, the relevant agents vote, and the action only proceeds on a real quorum. Crucially, the default on any ambiguity - a missing vote, a tie, a malformed proposal - is to not act, not to proceed. I verified the published mechanism matched what was actually running in each participating agent, not just what was checked into source.

## Result
The mechanism was deployed across three agents, and their active tool versions were verified against the approved implementation. Existing proposal records were preserved. A new live quorum decision had not yet been demonstrated at cutover.

## Lesson
A consensus mechanism is only as safe as its failure mode. The interesting design decision isn't "how do they agree" - it's "what happens when they don't," and that path needs to default to inaction, every time, by construction.
