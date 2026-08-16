# Context Preservation Rules

## Purpose

Prevent long-running collaboration from drifting after context shifts, summaries, implementation loops, or validation passes.

## Rules

1. Preserve prior decisions unless explicitly reopened.
2. Preserve accepted terminology unless the Human changes it.
3. Preserve owner-layer assignments unless new evidence proves the assignment is wrong.
4. Preserve frozen constraints as execution inputs.
5. Preserve the current objective; do not replace it with adjacent opportunities.
6. Preserve risk/action separation.

## Context Recovery

When context is incomplete, reconstruct only the minimum needed:

```text
Known decision
-> accepted scope
-> freeze status
-> owner layer
-> current objective
-> evidence limits
```

If a decision cannot be confirmed, mark it as uncertain instead of silently reopening it.

