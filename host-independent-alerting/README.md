# Alerting that still works when the automation host is down

**Status: live (2026-12-09).**

## The problem

Almost all of my alerting runs through the automation host. If that host goes down, the alerts go down with it - exactly when I most need them. A monitor that shares a failure domain with the thing it watches is not a monitor.

## What I built

- **An off-box dead-man heartbeat:** a free external heartbeat service that my host pings on a schedule. If the pings stop - because the host is down - the alarm is raised from outside, not from the host that failed.
- **An emergency alert path that does not depend on the automation host**, so a critical notice can still go out when the host is unavailable.

```mermaid
flowchart TD
    H[Automation host] -->|heartbeat| E[External heartbeat]
    E -->|no ping: host down| A[Alert]
    H --> N[Normal alerts]
    N --> P[Phone]
    A --> P
    X[Emergency path] -->|not via host| P
```

## How it was tested

- The heartbeat is live and receiving pings, and the external service raises on missed pings.
- A test page was sent through the emergency path and recorded; the webhook reported delivered.

## What it showed

Two ways to be told about an outage that do not run through the automation host: silence detected from outside, and a direct emergency path.

## Tools

An external heartbeat service, a small pinger, webhook delivery, n8n for the normal path.

## Limits

No drill with the host actually taken offline has been run yet. The record proves server-side delivery; phone-side receipt of the test page was not confirmed. A second webhook for rate-limit isolation was deferred by choice.

## Skills shown

Monitoring design, failure-domain analysis, dead-man alerting, webhooks, verification.
