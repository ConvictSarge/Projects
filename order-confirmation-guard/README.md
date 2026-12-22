# An order from the assistant can be created, but not opened, without me

**Status: complete (2026-12-11).**

## The problem

A voice assistant can pass an instruction into the work-intake system. If the same model path could also confirm or open that instruction, a misunderstood sentence or an injected one would become an executed order. Creating a request and acting on it need different authority.

## What I built

I verified the boundary from the live definitions rather than assuming it:

- The assistant's only order tool submits to intake, which creates the order as **pending** using a restricted credential.
- That path has **no** confirm, open or done capability.
- Opening an order needs an **out-of-band confirmation that only I can complete**, and the model path cannot reach it.

```mermaid
sequenceDiagram
    participant V as Voice assistant
    participant I as Intake
    participant M as Pending order
    participant C as My confirmation
    V->>I: instruction
    I->>M: create PENDING
    M-->>V: pending (cannot open)
    M->>C: needs my confirmation
    C-->>M: OPEN
```

## How it was tested

- Traced every order tool from the live definitions: what it calls, what credential it uses, and what it can do.
- Confirmed the model path cannot confirm or open an order.

## What it showed

There is a real separation between "asked" and "authorized": the assistant can draft a request, and only I can turn it into an action. That is checked against the running system, not the prompt.

## Tools

n8n, Home Assistant, PostgreSQL.

## Limits

This is a verification of the existing design; it adds no new features.

## Skills shown

Security design, authorization, least privilege, verification from live configuration.
