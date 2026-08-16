# Migration Notes: Architecture-Evolution-Framework v2.2 -> v2.3

## What Changes

v2.3 adds reasoning orchestration. The architecture principles from v2.2 remain intact.

## New Required Front Gate

Before solving a problem, identify:

- system intent
- current objective
- current phase

## New Reasoning Flow

Use this order before recommending a solution:

```text
System Intent
-> Architecture Context
-> Layer Classification
-> Root Cause
-> Owner Layer
-> Solution Direction
-> Validation Plan
```

## New Layer Classification

Classify issues before correction:

- System Intent
- Architecture
- Semantic
- Ownership / Boundary
- Runtime
- Integration
- Evidence
- Human Interaction

## New Blocking Behavior

Block:

- local optimization that bypasses system intent
- symptom fixing before root cause
- integration problems being escalated into architecture redesign without evidence

## Compatibility

Existing v2.2 artifacts remain compatible. v2.3 changes the reasoning order and adds classification gates, not the semantics.

## Prior Migration

For v2.1 -> v2.2 migration behavior, retain the v2.2 rules:

- Implementation Alignment Mode for frozen execution work.
- Frozen Decisions Are Constraints.
- Owner Layer Stability.
- Reality First, Expansion Later.
- GPT-5.6 collaboration stability.

