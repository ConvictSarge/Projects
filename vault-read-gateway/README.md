# Replacing a shared vault-read service with a scoped, authenticated gateway

**Status: complete (2026-12-10).**

## The problem

An assistant's four tools for reading and writing a notes vault talked to one shared legacy service. A shared service is a broad door: anyone who can reach it gets whatever it allows, and a write is only as limited as the service, not as limited as the caller.

## What I built

- Replaced the four tools with **one MCP client tool** pointed at an authenticated gate dedicated to that assistant.
- Extended the gate's front end with **read-only list and search**, reusing its existing path-checking and read routines.
- Granted the assistant **write access only to its own inbox folder** - nothing wider.

```mermaid
flowchart LR
    A[Assistant] --> M[MCP client tool]
    M --> G{Authenticated gate}
    G -- read --> V[(Vault, read-only paths)]
    G -- write --> I[Its own inbox only]
    G -. other paths .-> X[Rejected: not a designated writer]
```

## How it was tested

- From the automation host, through the gate: search, list, read and write all worked.
- A write outside the allowed folder was **rejected** as not a designated writer.
- Access to a protected area was denied.

## What it showed

Access can be scoped to the caller instead of the service: the assistant reads what it should and writes only its inbox, and everything else is refused by the gate. Removing the shared service also removes a broad door.

## Tools

MCP client, authenticated HTTP gate, path ACLs, n8n.

## Limits

Read access is still broader than write access by design; the path policy is what separates them.

## Skills shown

Access control, least privilege, MCP, HTTP services, verification.
