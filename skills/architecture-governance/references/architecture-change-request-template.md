# Architecture Change Request Template

## Contents

- [Request Summary](#request-summary)
- [Trigger](#trigger)
- [Affected Frozen Artifacts](#affected-frozen-artifacts)
- [Affected Semantics](#affected-semantics)
- [Owner Layer](#owner-layer)
- [Current Boundary](#current-boundary)
- [Proposed Boundary](#proposed-boundary)
- [Impact Analysis](#impact-analysis)
- [Alternatives Considered](#alternatives-considered)
- [Evidence](#evidence)
- [Migration / Compatibility](#migration--compatibility)
- [Rollback Plan](#rollback-plan)
- [Authority Review](#authority-review)
- [Final State](#final-state)
- [Admission Rule](#admission-rule)

Use this template when a proposed change affects frozen architecture semantics.

```markdown
# ACR-<ID> — <Title>

## Request Summary

<One paragraph describing the proposed change.>

## Trigger

Why is this requested now?

## Affected Frozen Artifacts

- <Artifact name/path>

## Affected Semantics

Check all that apply:

- [ ] Ownership
- [ ] Abstraction
- [ ] Authority
- [ ] Lifecycle
- [ ] Lineage
- [ ] Persistence semantics
- [ ] Canonical state meaning
- [ ] Other: <...>

## Owner Layer

Current owner:

Proposed owner:

Is a new owner-layer responsibility required?

## Current Boundary

Describe the frozen boundary.

## Proposed Boundary

Describe the requested change.

## Impact Analysis

Architecture impact:

Runtime impact:

Product surface impact:

Operational impact:

Repository/provenance impact:

## Alternatives Considered

Can this be handled as Product Build, Runtime, Integration, Operations, or Maintenance without reopening architecture?

## Evidence

Evidence class:

Direct evidence:

What is not proven:

## Migration / Compatibility

How will existing records, runtime, and product surfaces remain coherent?

## Rollback Plan

How can this change be reversed or superseded?

## Authority Review

Required authority:

Decision:

Reason:

Date:

## Final State

- [ ] Rejected
- [ ] Accepted as amendment
- [ ] Accepted as new version
- [ ] Deferred
- [ ] Superseded by another ACR
```

## Admission Rule

If the proposed change only adds a page, connector, queue, dashboard, operational threshold, parser, or implementation detail that conforms to existing contracts, do not admit an ACR. Route it to Product Build, Runtime, Operations, or Maintenance.
