# Validation Handoff Rules

## Purpose

Ensure reasoning and implementation handoffs do not become unsupported release claims.

## Handoff Sequence

```text
Accepted decision
-> execution scope
-> evidence produced
-> evidence scope checked
-> claim scope calibrated
-> residual risks separated
```

## Rules

- Evidence scope must match claim scope.
- Missing local evidence does not prove global absence.
- A model completion report is a claim, not independent proof.
- Risk identification does not automatically require remediation.
- Handoff should state what is validated, what is unvalidated, and what would be required for a stronger claim.

## Handoff Output

```markdown
## Validated
## Not Validated
## Evidence Scope
## Claim Scope
## Residual Risks
## Required Next Proof
```

