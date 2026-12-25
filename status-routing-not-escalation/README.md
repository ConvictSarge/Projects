# Routing Engineering Status to Its Owner Instead of the Human

## Problem
In a multi-agent operations setup, a routine "engineering status" signal from one component was being routed straight to the human owner's attention queue, the same channel used for things that actually needed a decision. That trains the human to tune out the queue, which defeats the purpose of having one.

## Approach
I added a routing rule and an intake guard: an engineering-status event now goes to the leader/owner of that subsystem by default. Only a signal that genuinely needs the human's decision is delivered to the human queue. I built before/after fixtures (a case that should stay internal, a case that should still escalate) to prove the change didn't also swallow genuine decisions.

## Result
Verified with fixtures: the routine case now stays internal, and the case that needs the human still escalates. No existing escalation was silently dropped.

## Lesson
"Status" and "decision needed" are different channels even when they come from the same component. If everything lands in the same inbox, the inbox stops being a decision queue and starts being noise - and the fix usually isn't a smarter filter on the human end, it's the right routing rule where the signal originates.
