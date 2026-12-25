# Evidence Pointers Instead of Narrative Claims

## Problem
An independent reviewer (a separate "auditor" role in a multi-agent system) needed to verify a batch of completed engineering claims. The original handoff was a written summary of what had been done - easy to write, hard to verify, and exactly the kind of thing that lets an unverified claim slip through as "done."

## Approach
I replaced the narrative summary with an evidence index: one canonical, directly-checkable pointer per claim (an execution id, a log path, a before/after diff) instead of a sentence describing it. The reviewer's job became "open this pointer and confirm it shows what's claimed," not "decide whether to trust this description."

## Result
Every claim in the batch became independently checkable from a stable reference, with no step that depended on taking the implementer's word for it.

## Lesson
A completion report that can't be clicked through to primary evidence is a narrative, not a verification artifact. If an independent reviewer has to trust your sentence instead of checking a pointer, the review isn't actually independent yet.
