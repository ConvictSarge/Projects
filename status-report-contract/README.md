# One input contract instead of five parsers

**Status: complete (2026-12-11).**

## The problem

My status-report pipeline passed a list of IDs from several tools into one consolidation step. Five different tools each parsed that list their own way, and one step cast free text straight to a text array. Live history showed the result: malformed arrays, invalid JSON, the literal string "null" where a number was expected, and bad references - repeated failures over several days.

## What I built

One canonical parser for JSON and PostgreSQL array input, wrapped once and used by every stand-down tool, then validated and published tool by tool.

```mermaid
sequenceDiagram
    participant L as Leader tool
    participant P as Shared parser
    participant R as Consolidated report
    L->>P: IDs (JSON or array, or null)
    P->>P: normalise to bigint[]
    P->>R: clean list
    Note over P: malformed input is rejected, not cast
```

## How it was tested

- Pinned deterministic cases for each input shape: JSON array, PostgreSQL array, empty, null, and malformed.
- Each tool was validated and published individually.

## What it showed

The failures were an interface problem, not five separate bugs: with one parser the same bad inputs are handled the same way everywhere. Pinning the cases makes a regression visible.

## Tools

PostgreSQL (array and JSON parsing), n8n, deterministic fixtures.

## Limits

The shared parser covers the six tools that feed this pipeline, validated individually.

## Skills shown

SQL, data contracts, input validation, debugging with live evidence, testing.
