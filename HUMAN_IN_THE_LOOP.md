# Human-in-the-Loop Policy: Cash Application Agent

## Purpose

This document says where a person must review or approve work in Cash Application Agent, and what the agent must never do on its own.

## Scope

The matching engine, Claude's exception recommendations, the independent review and the journal approval step.

## Decision authority

| Decision | Agent alone? | Human required |
|---|---|---|
| Match deposits to invoices by rule | Yes | None |
| Recommend a resolution for an exception | Yes, picks from engine options only | Approver reviews |
| Change an amount or add an option | No | Not possible by design |
| Post the journal or export to the ERP | No | Named approver |
| Approve a run | No | Named approver runs the approve command |

## What the agent must never do autonomously

1. Post anything before a named person approves.
2. Invent a resolution option or change a computed amount.
3. Approve its own run.
4. Skip the independent review.

## Human review checkpoints

- [ ] Before approving: read `summary.md` and `review.md`
- [ ] Before ERP import: confirm the journal fingerprint matches
- [ ] After any tolerance or policy change

## Data note

All data in this repo is synthetic. Before pointing this agent at real data, review `SECURITY.md` or `PRIVACY.md` where present, and confirm who owns approval for each decision above.

## Review

Review this policy whenever the agent gains a new capability, connects to an external system, or is scheduled to run unattended.
