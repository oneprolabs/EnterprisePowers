# Operational Contract Template

## Contents

- [Registration](#registration)
- [Architecture-to-Runtime-to-Portal Binding](#architecture-to-runtime-to-portal-binding)
- [Architecture-to-Operations Chain](#architecture-to-operations-chain)
- [Input Contract](#input-contract)
- [Output Contract](#output-contract)
- [Contract Lineage](#contract-lineage)
- [Execution Claim Boundary](#execution-claim-boundary)
- [Drift Controls](#drift-controls)
- [Final Decision](#final-decision)
- [Admission Rule](#admission-rule)

Use this template when a production capability needs registration, amendment, replacement, or claim validation.

```markdown
# Capability Exposure / Operational Contract — <Capability Name> <Version>

## Registration

capability_id:

capability identity:

owner:

version:

invocation contract:

lifecycle:

persistence:

provenance:

authority boundary:

evidence level:

## Architecture-to-Runtime-to-Portal Binding

Architecture Semantic Capability:

Runtime Capability Exposure Contract:

Portal Interaction Surface:

Architecture owner:

Runtime owner:

Portal consumer:

Architecture Capability Exists:

Runtime Exposure Exists:

Portal Consumption Exists:

Persistence Exists:

Evidence Exists:

## Architecture-to-Operations Chain

Architecture Semantics:

Architecture Contract / Capability Exposure Contract:

Operational Contract:

Runtime Implementation:

Runtime Binding:

Evidence Production:

Human Authority:

## Input Contract

Inputs:

Preconditions:

Allowed callers/actors:

Authority required before execution:

## Output Contract

Outputs:

Persisted records:

State transitions:

Evidence emitted:

Persistence records:

Provenance records:

Claims explicitly not proven:

## Contract Lineage

Baseline contract:

Amendments:

Replacements:

Version relationship:

Superseded contracts:

Authority status:

## Execution Claim Boundary

Capability executed:

Runtime binding verified:

Persisted evidence:

Correct lifecycle state:

Authority boundary respected:

Strongest defensible claim:

Evidence class:

Failure classification:

## Drift Controls

Orphan amendment check:

Session-only contract check:

Undocumented semantic drift check:

Product/runtime mutation check:

Runtime capability exposure gap check:

Portal integration gap check:

Evidence gap check:

Terminology check:

Regression checks:

- [ ] UI existence is not treated as capability existence
- [ ] Contract existence is not treated as runtime availability
- [ ] Runtime execution is not treated as accepted without persisted evidence

## Final Decision

- [ ] Registered
- [ ] Accepted amendment
- [ ] Accepted replacement
- [ ] Rejected
- [ ] Evidence downgraded
- [ ] Requires ACR
```

## Admission Rule

Use this as governance for production capability contracts. Do not treat it as a new architecture layer. If the contract changes frozen architecture semantics, require an ACR.
