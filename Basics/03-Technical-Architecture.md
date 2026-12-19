# Technical Architecture

## Practical tips

- Give real constraints such as team size, expected traffic and hosting budget. Mark unknowns explicitly.
- Trace one action from input to storage and back. This often reveals missing ownership or error handling.

## Copy-ready prompt

Replace the bracketed fields with your details.

```text
Act as a software architect reviewing [brief] against [existing stack and constraints].
Inspect available code first.
Compare two viable approaches on cost, complexity, reliability and ease of change.
Recommend one and explain when to reconsider it.
Trace [key action] through components, permissions, validation, storage and failure recovery.
Include a concrete data model, example interface and migration plan.
List external dependencies and assumptions that need verification before implementation.
```
