# Taking alert credentials out of every sender

**Status: complete (2026-12-12), live.**

## The problem

Alerts were sent by dozens of separate automation workflows, and each one held the credential needed to post to the alert channel. That is dozens of copies of a secret, dozens of places it can leak, and a rotation that has to touch everything. A single front door is easier to defend.

## What I built

- An **Alert In** entry point behind a reverse proxy. Senders post to the proxy; the proxy forwards to the alert endpoint.
- The proxy enforces an **IP allowlist** for who may post.
- The main Alert In workflow now holds **no credential** of its own - the secret lives in one place, at the proxy.
- Repointed **39 active senders** to the proxy; inactive workflows and one held sender were deliberately left alone.

```caddy
# shape of the proxy, sanitized
:port {
    @allowed remote_ip <allowlist>
    handle @allowed {
        reverse_proxy <alert-upstream>
    }
    respond 403
}
```

```mermaid
flowchart LR
    S[Senders] --> P[Reverse proxy]
    P -->|allowlisted| E[Alert endpoint]
    P -.->|not allowlisted| X[403 refused]
    S -. "direct post (removed)" .-> E
```

## How it was tested

- The cutover ran in three phases and was completed in a maintenance window.
- Re-verified afterward: the proxy config hash matched the recorded final version and the proxy service was active; the Alert In workflow had no credential and carried the allowlist; the mail sender posted through the proxy successfully.

## What it showed

The credential was consolidated to a single point and senders still deliver. One real failure-and-retry was **not** exercised - delivery was proven, retry behaviour was not - and I left that written down rather than implied.

## Tools

Caddy reverse proxy, n8n, secret handling, network allowlists.

## Limits

Retry-after-failure remains unproven.

## Skills shown

Reverse proxy, secrets reduction, network segmentation, staged cutover, verification.
