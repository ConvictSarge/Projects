# Scoped Gateway for a Secondary AI Integration

## Problem
A second AI assistant needed access to parts of a multi-agent home-lab/automation stack (infrastructure status, a small set of vault notes) without getting the same trust level as the primary assistant that already runs the stack.

## Approach
Instead of handing the second assistant a broad credential, I used a scoped read-only adapter in front of the existing tool surface: it exposes a small, explicitly-allowed subset of tools (read-only infrastructure status, a handful of vault read tools) and nothing else. I verified the adapter's live reachability and read-only scope, including real infrastructure status and vault reads. Write paths and the full tool catalog stayed behind the gateway, unreachable from the new caller by construction, not by convention.

## Result
The second assistant can answer real questions about system status and documentation without ever holding write credentials or touching the full tool surface. Adding a second AI consumer did not add a second actor with production authority - a deliberate, named decision gated any future widening, rather than an implicit one made by wiring up the connector.

## Lesson
When you add a new AI client to an existing automation stack, the safe default is an allow-listed read-only adapter, not a copy of the primary credential. "It can see this" and "it can change that" should never be the same yes/no answer.
