# Catching tests that pass for the wrong reason

**Status: complete (2026-12-08 to 2026-12-10).**

## The problem

A passing test is only worth what it actually checked. I hit three places where "pass" could mean nothing: a provider path that was mocked instead of real; a qualification where a denied permission must count as a pass, not a failure; and an evidence review that labelled empty evidence as OK because it trusted the request body and never computed a hash.

## What I built

- **Retired the mock-only / false-pass transport class** by proving a real-transport production journey instead of a simulated one.
- **Ran a deterministic qualification** across five agents: 41 drills, 38 pass, 0 fail, 3 observations, **zero model calls**, and every database write drill rolled back.
- **Rebuilt the evidence review to fail closed**: each evidence item's hash is verified with SHA-256; missing, empty or unreadable evidence returns UNKNOWN with an escalation and never a healthy result; injected findings/verdict fields are ignored; and a verdict is accepted only if it matches a strict schema and the set of verdicts the evidence allows.

```mermaid
flowchart TD
    T[A test passes] --> Q{What did it really check?}
    Q -->|a mock| M[Prove the real path instead]
    Q -->|a permission| P[Pass only if the action is denied]
    Q -->|evidence| E{Hash computed and matched?}
    E -->|no| U[UNKNOWN, escalate]
    E -->|yes| V[Verdict checked against a strict schema]
```

## How it was tested

- The real-transport journey was verified in production.
- The 41 drills were recorded per agent with a reproducing SQL harness; a denial counted as a pass (two agents denied a privileged action, one authorized as intended).
- The evidence review passed **39 of 39 assertions**, including: empty object, non-array and missing-digest evidence all fail closed; a body spoofing hash/verdict/findings still yields UNKNOWN with no injected escalation; a valid ACCEPT is accepted; an absent verdict waits for judgment.

## What it showed

Each "pass" now stands for something specific: the transport was real, a denial was the expected result, and evidence was hashed and checked rather than trusted. The dangerous case - an empty submission being labelled healthy - can no longer happen.

## Tools

n8n, PostgreSQL, JavaScript and Python, JSON schema validation, SHA-256.

## Limits

The 21 model-dependent drills were resource-blocked to a later window. The evidence review builds and validates the verdict machinery; the verdict itself still comes from independent judgment.

## Skills shown

Test integrity, security review, SQL permission testing, hashing, schema validation, fail-closed design.
