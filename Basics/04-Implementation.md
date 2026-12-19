# Implementation

## Practical tips

- Choose a change small enough to demonstrate end to end in one session.
- Name the behavior that must stay intact. Include a specific example from the current app.

## Copy-ready prompt

Replace the bracketed fields with your details.

```text
Implement [feature] in [repository] so [user] can [outcome].
Preserve [existing behavior] and stay within [scope].
Read project instructions and inspect the relevant code and tests.
Reproduce the starting behavior, then implement the smallest complete change using existing conventions.
Include validation and recovery for [failure case].
Add regression coverage and run relevant checks plus the build.
Report changed files, commands, results and any unverified behavior.
Keep changes local unless explicitly authorized.
```
