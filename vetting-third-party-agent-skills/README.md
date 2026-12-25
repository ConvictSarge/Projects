# Vetting Third-Party Repositories Before Giving an Agent New Capabilities

## Problem
An AI assistant's capability set can be extended with "skills" pulled from third-party repositories, which is an easy way to get a lot of functionality fast - and an easy way to inherit a license you can't use or a dependency you didn't mean to take on.

## Approach
I evaluated a batch of candidate repositories for quality and license compatibility before touching the assistant's configuration. Several had no license at all, so instead of copying their text, I wrote the equivalent capability fresh, using them only as a reference for the idea. Every added capability went through a deterministic test suite before being treated as live, and the change set was independently reviewed before publishing.

## Result
Four new capabilities (meeting preparation, follow-up tracking, task triage, document summarization) were published with a deterministic test pass and independent review, with no unlicensed text carried into the final result and no change to the assistant's underlying model, credentials, or budget. Live conversational validation remained separate from the deterministic tests.

## Lesson
"It's open source" isn't the same question as "can I use this text." When a repository has no license, the safe move is to treat it as an idea you re-implement, not a source you copy from - and that check belongs before integration, not after.
