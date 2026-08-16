# Migration Notes: architecture-governance v1.3 -> v1.4

## What Changes

v1.4 adds Reasoning-to-Execution Governance. It changes enforcement order and claim calibration, not architecture semantics.

Use v1.4 like v1.3 for architecture governance, but expect a required handoff gate before execution and stricter evidence-scope matching.

## New Handoff Gate

Before execution, confirm:

- AEF decision
- governance review scope
- execution owner layer
- existing governance coverage
- evidence required for the execution claim

## New Minimal Correction Principle

Before adding governance artifacts or layers:

```text
Check existing governance coverage
-> classify gap
-> apply smallest sufficient correction
```

## New Claim Scope Enforcement

Evidence scope must match claim scope:

- not found in workspace != does not exist globally
- missing evidence != missing capability
- local validation passed != production proven

## New Regression Cases

- Internal capability misclassified as external provider.
- Integration gap escalated into architecture change.
- Runtime existence confusion.
- Governance over-expansion.
- Validation scope overclaim.

## Compatibility

Existing v1.3 artifacts remain valid. No existing rules were removed.

## Prior Migration

For v1.2 -> v1.3 migration behavior, retain:

- Implementation Alignment Mode for frozen execution work.
- Freeze Enforcement Gate.
- Owner Layer Stability Rule.
- Reality-First Implementation Check.
- No Expansion Before Reality Check.

