# The Discord command center

**Status: deployed and reviewed (2026-12-09).**

## The problem

I wanted to run and watch my automation from Discord - give a command, answer an approval, see what needs me - without building a separate web app to secure, and without letting a chat message carry more authority than it should.

## How a command becomes an action

- Slash commands reach the bot, and the engine looks the sender up in an identity registry (identity, origin system and the responsible agent kept as separate fields; each area of the business has one AI agent responsible for it).
- A command that needs a person's input creates a request row - message, thread, responsible agent, text, state, due time - and posts one message in the right channel. Replies are captured from the thread, and the responsible agent answers there.
- A reply is an authenticated message and nothing more. Money, client, contract and production actions still need a separate confirmation outside the chat; a typed "approved" cannot perform them.
- Request states show as reactions on the message, so a status change adds no extra notification. Due times are 15 minutes for the most severe items and 2 hours otherwise.

## Approvals

Approvals are one message per item in the action channel, posted by the responsible agent, with buttons. The existing test and live rules and the separate confirmation step are unchanged.

## Review and cutover

- The change was reviewed against a written brief before cutover, and a rollback was kept ready (and not used).
- Five working channels plus a muted activity log; old channels were archived with no history deleted.
- A persistent outbound queue in the gate gives every outbound action an idempotency key, so a restart replays safely and an already-confirmed send is skipped.

## The engine's database role

The engine runs as its own database role, granted only what its job needs. The role was completed and checked with a probe that confirmed its guards held; the probe left no changes behind.

```mermaid
flowchart LR
    C[Discord command] --> E[Command engine]
    E --> ID[Identity lookup]
    E --> R[(Request row)]
    R --> M[One message and thread]
    M --> A[Reply in the thread]
    A --> E
    E --> W[n8n workflow]
    A -.->|money, contracts, production| X[Needs a separate confirmation]
```

## How it was tested

- Regression: **27 suites, 457 of 457 checks, exit 0**, run from the packaged release.
- The build was published and verified on its host.
- The database role probe above (guard intact, changes rolled back).

## What it showed

A command can drive real work while a typed message still cannot cross into money, contracts or production without the separate confirmation. The engine works under its own database role. The emergency alert path and the immutable ledger are covered on their own: see [host-independent-alerting](../host-independent-alerting/README.md) and [database-write-lockdown](../database-write-lockdown/README.md).

## Tools

n8n, the Discord bot API, PostgreSQL, a Python gateway, the vault service.

## Limits

The record covers the cutover tests listed above; load and long-running behaviour were not measured, and the approval buttons were not exercised against a real money or contract action.

## Skills shown

Bot and ops automation, access control, release process, regression testing, database roles, idempotent delivery.
