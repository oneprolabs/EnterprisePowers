# Validation Integrity Reference

## Purpose

Use Validation Integrity to prevent an internally consistent system from proving only its own simulation.

## Authority-Bearing Action Detection

Identify every action whose meaning depends on who performed it, not only on the resulting object or status.

For each action record:

- required actor
- allowed delegate, if any
- prohibited simulator
- evidence of actor presence
- evidence of explicit intent
- system actions allowed before and after the authority act

Typical authority-bearing actions include executive decisions, human approval, legal sign-off, customer acceptance, security authorization, operator intervention, promotion to canonical, rejection, defer, and final business judgment.

## Non-Simulatable Checkpoints

When a workflow depends on human judgment, authority, consent, interpretation, or acceptance, identify checkpoints that fixtures cannot satisfy for operational acceptance.

Fixtures may test mechanics around these checkpoints. They may not satisfy the checkpoints themselves.

When a checkpoint has not occurred, use labels such as:

- Mechanically Validated
- Synthetic Flow Proven
- Awaiting Human Operational Validation

Do not use:

- Operationally Proven
- Authority Validated
- End-to-End Accepted

## Anti-Self-Attestation Check

Reject or downgrade a closed-loop validation when one system or agent performs all of these roles:

- implementer
- test input author
- authority actor or simulator
- evaluator
- release reporter

At least one release-critical evidence source must be independent from the implementation path.

Use an actor matrix:

| Role | Required Actor | Actual Actor | Independent | Finding |
|---|---|---|---|---|

## Claim-to-Proof Matrix

Map every release-critical statement to direct proof.

| Release Claim | Required Proof | Actual Proof | Evidence Class | Status |
|---|---|---|---|---|

If actual proof demonstrates only a weaker claim, downgrade the release statement.

Examples:

- A synthetic interaction object does not prove real user connectivity.
- A programmatic approval fixture does not prove executive authority exercise.
- Passing integration tests do not prove user-visible usefulness.
- A generated completion report does not prove operational acceptance.

## Proof-Chain Questions

For each material claim ask:

1. What exact event is claimed?
2. Who was required to perform it?
3. Who actually performed it?
4. How did the action enter the system?
5. Was explicit intent captured?
6. What persisted?
7. Was it read back independently or after restart?
8. Could a fixture or agent have generated the same evidence?
9. Who validated the result?
10. Is the validator independent?
11. What is the strongest evidence class?
12. Does the release label exceed that class?

## Release Calibration

Use precise maturity labels:

```text
Architecture Accepted
Runtime Implemented
Mechanically Validated
Synthetically Integrated
Human Operationally Validated
Repeatedly Operational
```

Do not collapse these states into a single `Complete` or `True` field.
