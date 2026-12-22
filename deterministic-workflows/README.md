# Replacing model calls with plain code where a model adds nothing

**Status: ongoing reduction, latest changes live (2026-12-18).**

## The problem

A model call is slow, costs money, and can fail or wander. Several of my automation workflows were calling a model for jobs that have one correct answer - picking a static tip, formatting a line, choosing from a fixed list. That is a reliability and cost problem dressed up as a feature.

## What I built

- Classified **all 30 workflows that hold an AI credential** from a live read-only database scan: 11 use a native AI node, 19 make raw HTTP calls to a model. The deterministic ones were recorded.
- Disabled an orphaned AI pair in one workflow.
- Replaced model-generated tips with a deterministic code step in two workflows, updating the surrounding compose/plan nodes and keeping the existing fail-soft behaviour.

```js
// shape, sanitized: a deterministic replacement for a model call
const tip = tips[dayOfYear % tips.length];
return [{ json: { ...item, tip } }];
```

```mermaid
flowchart TD
    W[30 workflows with an AI credential] --> C{How do they call the model?}
    C -->|11| N[Native AI node]
    C -->|19| H[Raw HTTP call]
    N --> D{Needs judgement?}
    H --> D
    D -->|yes| K[Keep the model call]
    D -->|no| R[Replace with code, one at a time]
    R --> T[Test with no model call]
    T --> L[Live: 2 so far]
```

## How it was tested

- TEST executions of both changed workflows with **no model call**, and no sends or writes (recorded execution IDs).
- Independent review returned CLEAR after two conditions were fixed and re-checked.
- Both workflows validate with 0 errors and are live (active versions re-read after publish).

## What it showed

The same user-visible output with no model call: faster, free, and with one fewer failure mode. Classifying the whole estate first meant the change was aimed at real waste instead of guesses.

## Tools

n8n, JavaScript code nodes, PostgreSQL (read-only classification), TEST executions.

## Limits

This is a reduction, not an elimination: workflows that genuinely need judgement still call a model. Each replacement is tested individually.

## Skills shown

Automation, cost control, determinism, testing, workflow analysis.
