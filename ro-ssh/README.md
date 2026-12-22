# ro-ssh: a read-only SSH wrapper

**Status: built and verified (2026-12-13). The read-only wrapper is in use; the portable build was verified against it, not against a second live host.**

## The problem

Automation and coding agents often need to look at a remote machine - check a service, read a log, confirm a config - and the easy answer is to hand them a shell. A shell is also write access, delete access and everything else. I wanted diagnostics without that authority.

## What I built

`ro-ssh`, a wrapper around SSH that:

- permits only an **allowlist** of read-only commands,
- **filters** their output and **redacts** sensitive fields,
- refuses anything not on the list, rather than trying to block bad commands after the fact.

I also built a **portable** variant so the same policy works under a second agent runtime that does not share the first one's tooling. One secret it reads (a disk-health key) is read **in place** from a fixed list of folders - there is no environment variable or argument that can point it somewhere else, and an unsafe folder is refused rather than used.

```bash
# shape of the policy, sanitized
ALLOW=( "systemctl status <unit>" "journalctl -u <unit> --no-pager" "df -h" "uptime" )
deny_unless_allowlisted "$@"      # default deny
redact_stream                    # masks keys, tokens, paths
```

```mermaid
flowchart LR
    C[Command] --> A{Allowlisted?}
    A -->|no| R[Refused]
    A -->|yes| X[Run over SSH]
    X --> F[Filter output]
    F --> M[Redact fields]
    M --> O[Return to caller]
```

## How it was tested

- A **parity test** ran the same 33 cases against the original v3 wrapper and the portable build through a stub SSH, with **0 differences** in allow, deny, filter and redaction.
- Each copied file's SHA-256 was checked on the master against its original.

## What it showed

The same read-only behaviour can be reproduced on a runtime that lacks the original tooling, without copying any secret out of its home folder. The policy is enforced by default-deny, so a missing rule fails closed.

## Tools

Bash, SSH, allowlists and output filters, redaction, SHA-256 verification.

## Limits

Parity was proven with a stub SSH, not a second live host. The allowlist covers the diagnostic commands I actually use; extending it is a deliberate edit, not a config toggle.

## Skills shown

Least privilege, shell scripting, SSH, secrets handling, portability across runtimes, negative testing.
