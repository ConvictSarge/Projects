# An isolated test environment inside a production automation host

**Status: built and in use (2026-12-10).**

## The problem

My automation host ran production workflows only. Testing a change meant either risking production or testing by reading the code and hoping. I wanted a real, separate place to run a workflow end to end without touching production data or sends.

## What I built

- A separate **TEST data store** and a separate TEST configuration file, so TEST runs never read or write production state.
- A **TEST gate origin** on its own listener, forced to write to a TEST log instead of the production alert channel.
- An **inactive TEST workflow** with no schedule, so nothing runs by itself.
- The runner's environment made **config-driven**, with the production default unchanged - one switch chooses prod or TEST, nothing else.

```mermaid
flowchart TB
    CFG[One config switch] --> PR
    CFG --> TW
    subgraph Prod
        PR[Production workflow] --> PS[(Production store)]
        PR --> PA[Production alert channel]
    end
    subgraph Test
        TW[Inactive TEST workflow] --> TS[(TEST store)]
        TW --> TA[TEST log]
    end
```

## How it was tested

- Sent a probe through the TEST gate: it reached the TEST log (outbox count 15), not production.
- Confirmed the production runner defaults were unchanged.

## What it showed

A workflow can be exercised against real infrastructure while staying isolated: separate store, separate config, separate destination, no schedule. That is the difference between "it looks right" and "I ran it somewhere safe."

## Tools

Linux, n8n, environment-based configuration, service/port separation.

## Limits

The enforcement gateway was deferred by design; isolation here is by separate store, config and destination, not by a hard sandbox boundary.

## Skills shown

Test isolation, configuration management, service separation, safe operations.
