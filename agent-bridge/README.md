# A narrow, audited bridge between a chat assistant and my coding-agent sessions

**Status as of December 6, 2026: commissioned in TEST, not in operational use.** Everything up to the provider's tunnel boundary is proven on the exact path the assistant will use. The final leg, the assistant itself calling the bridge, is unproven: it waits on registering the tunnel and connector with the provider. Nothing below claims the assistant can use these tools today.

## The problem

I run long engineering sessions with a coding agent on a workstation at home. I wanted to check on those sessions and hand them an instruction from a chat assistant, and let it read and update my engineering notes, without giving it a shell, an unrestricted filesystem, or the ability to start anything new.

## Design

A small MCP server with thirteen tools in two groups.

| Group | Tools | Access |
|---|---|---|
| Sessions (7) | list sessions, session status, recent output, submit directive, directive status, list directives, health | five read, one writes a directive, one reports health |
| Notes vault (6) | list, search, read, file info, create folder, write | jailed to the notes vault; added the same day as a separate, separately tested unit |

There is no shell, terminal, delete, move, session-creation, model-switching or configuration tool. Unknown tools and methods are rejected.

```mermaid
flowchart LR
    A[Chat assistant] -. "not yet proven" .-> T[Provider tunnel]
    T -->|SSH forward| B[Bridge]
    B -->|listed sessions only| S[Coding session]
    B -->|vault folder only| V[Notes vault]
    B -.->|shell, delete, new session| X[Refused]
```

## Controls

- **Designation.** A directive can only go to sessions on an explicit list.
- **Containment.** Session reads and writes are refused unless the session lives inside one workspace. Vault tools are confined to the vault, with internal and sync-system folders denied.
- **Deny list.** Named sessions and directories are refused for status, output and directives.
- **Validation.** Strict patterns for identifiers and a length cap on directives.
- **Idempotency.** The directive ID is a primary key. Sending it twice returns the original record and submits nothing.
- **Audit.** Append-only logs in which each row carries a hash of the previous one, for directives and for vault writes. Tampering breaks the chain and the health check reports it.
- **Network.** Both ends listen on loopback only; the one cross-host hop is an existing SSH forward.
- **Single writer.** Vault writes go to the canonical copy, not to a replica, so the bridge cannot create a second source of truth.
- **Failures are visible.** A failed turn surfaces the provider's error text and the audit row moves to failed.

## Test evidence

- Sessions: 32/32 local tests, including refusals (denied session, session outside the workspace, unknown tool, duplicate directive, queue-when-busy, refuse-when-busy, audit tamper detection); 14/14 over the tunnel-side path; one end-to-end run from submitted directive to completed result.
- Notes vault: 20/20 tests, including path escapes refused and the write audit chain verified; writes confirmed through the tunnel-side entry point.
- An existing read-only connection to my notes was checked before and after and was not changed.

## What is not proven

- The assistant-to-tunnel leg (registration pending). Not simulated and not claimed.
- Sustained use. One designated session was used for commissioning.

## Skills shown

Python, Model Context Protocol, systemd user services, SSH forwarding, SQLite, least-privilege interface design, negative testing.
