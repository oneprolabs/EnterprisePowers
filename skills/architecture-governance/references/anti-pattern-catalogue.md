# Anti-Pattern Catalogue

## Contents

- [Freeze as Label](#1-freeze-as-label)
- [Report as Proof](#2-report-as-proof)
- [Object as Event](#3-object-as-event)
- [Simulated Authority](#4-simulated-authority)
- [Product Surface Mutates Core](#5-product-surface-mutates-core)
- [Runtime Redefines Architecture](#6-runtime-redefines-architecture)
- [New Layer From One Incident](#7-new-layer-from-one-incident)
- [Cleanup Destroys Authority](#8-cleanup-destroys-authority)
- [Original/Reconstructed Confusion](#9-originalreconstructed-confusion)
- [Evidence Class Inflation](#10-evidence-class-inflation)
- [UI/API Response as Runtime Execution](#11-uiapi-response-as-runtime-execution)
- [Amendment Without Baseline](#12-amendment-without-baseline)
- [Runtime Artifact Crosses Authority Boundary](#13-runtime-artifact-crosses-authority-boundary)
- [Product Surface Modifies Frozen Semantics](#14-product-surface-modifies-frozen-semantics)
- [Report Mistaken as Evidence](#15-report-mistaken-as-evidence)
- [Runtime Provider Misnomer](#16-runtime-provider-misnomer)
- [Portal Surface as Capability](#17-portal-surface-as-capability)
- [Contract as Runtime Availability](#18-contract-as-runtime-availability)
- [Runtime Execution Without Persisted Evidence](#19-runtime-execution-without-persisted-evidence)
- [Architecture Reopened for Exposure Gap](#20-architecture-reopened-for-exposure-gap)
- [Runtime Success as Lineage Correctness](#21-runtime-success-as-lineage-correctness)
- [Validation Artifact as Production Artifact](#22-validation-artifact-as-production-artifact)
- [Missing Evidence Scope as Global Absence](#23-missing-evidence-scope-as-global-absence)
- [Integration Gap as Architecture Gap](#24-integration-gap-as-architecture-gap)
- [Potential Improvement as Required Governance](#25-potential-improvement-as-required-governance)
- [Frozen Decision as Reference](#26-frozen-decision-as-reference)

Use this file when diagnosing governance drift.

## 1. Freeze as Label

Problem:

```text
Architecture status says Frozen, but artifacts are not persisted or rehydratable.
```

Fix:

Require semantic acceptance plus canonical artifact persistence plus rehydratability.

## 2. Report as Proof

Problem:

```text
Completion report says files were created, but no direct repository inspection occurs.
```

Fix:

Treat reports as claims. Inspect files, manifests, hashes, and read-back evidence.

## 3. Object as Event

Problem:

```text
An approval object exists, so the human approved it.
```

Fix:

Verify actor, explicit intent, timestamp, persistence, and read-back.

## 4. Simulated Authority

Problem:

```text
Fixture or agent creates reviewer="named human" and claims human authority.
```

Fix:

Classify as synthetic evidence only. Require real actor operation for E4.

## 5. Product Surface Mutates Core

Problem:

```text
UI button, workflow status, or product convenience directly changes canonical state.
```

Fix:

Route canonical change through runtime/authority path.

## 6. Runtime Redefines Architecture

Problem:

```text
Implementation changes owner, lifecycle, or evidence semantics without ACR.
```

Fix:

Block change and require Architecture Change Request.

## 7. New Layer From One Incident

Problem:

```text
A local failure creates a new architecture layer or engine.
```

Fix:

Identify owner layer first. Add governance controls before adding layers.

## 8. Cleanup Destroys Authority

Problem:

```text
Workspace cleanup deletes frozen records, audit records, or manifests.
```

Fix:

Run pre/post cleanup freeze validation. Keep frozen records outside disposable workspaces.

## 9. Original/Reconstructed Confusion

Problem:

```text
Reconstructed artifacts are presented as original records.
```

Fix:

Keep provenance explicit. Reconstructed records need authority acceptance.

## 10. Evidence Class Inflation

Problem:

```text
E1 contract or E3 synthetic integration is reported as E4/E5 operational proof.
```

Fix:

Downgrade claim to strongest defensible evidence class.

## 11. UI/API Response as Runtime Execution

Problem:

```text
A UI or API response is treated as proof that the production capability actually executed.
```

Fix:

Require execution evidence, persisted records, lifecycle state, and authority boundary checks.

## 12. Amendment Without Baseline

Problem:

```text
An operational or architecture contract amendment has no baseline contract or version relationship.
```

Fix:

Reject as an orphan amendment. Require baseline, amendment relationship, authority status, and evidence impact.

## 13. Runtime Artifact Crosses Authority Boundary

Problem:

```text
Runtime generates an artifact and presents it as authoritative without required human or owner authority.
```

Fix:

Classify the artifact as generated output until authority acceptance and lifecycle state are proven.

## 14. Product Surface Modifies Frozen Semantics

Problem:

```text
A product control, dashboard state, or workflow convenience changes frozen architecture meaning.
```

Fix:

Block the mutation path and require an ACR if frozen semantics must change.

## 15. Report Mistaken as Evidence

Problem:

```text
A report summarizes success and is treated as direct evidence of execution, persistence, or authority.
```

Fix:

Treat the report as a claim. Inspect the underlying execution, records, lifecycle state, and authority proof.

## 16. Runtime Provider Misnomer

Problem:

```text
An Intelligence Engine runtime capability is described as a Runtime Provider, causing reviewers to search for an external provider, endpoint, or owner.
```

Fix:

Classify the capability as an Intelligence Engine Runtime Capability unless architecture explicitly assigns ownership outside the Intelligence Engine runtime layer. Use Runtime Capability Binding or Capability Exposure Contract for the governance bridge.

## 17. Portal Surface as Capability

Problem:

```text
A portal button, page, queue, or status panel exists, so the underlying capability is treated as available.
```

Fix:

Verify Architecture Semantic Capability -> Runtime Capability Exposure Contract -> Runtime Capability Binding -> Portal Interaction Surface. UI existence is presentation evidence only.

## 18. Contract as Runtime Availability

Problem:

```text
A Capability Exposure Contract or operational contract exists, so runtime execution is treated as available.
```

Fix:

Check implementation conformance, runtime binding, invocation path, lifecycle state, and evidence production.

## 19. Runtime Execution Without Persisted Evidence

Problem:

```text
Runtime executed once or returned success, so the claim is accepted as production evidence.
```

Fix:

Require persisted evidence, provenance, lifecycle state, and read-back. Without persisted evidence, classify as an evidence gap.

## 20. Architecture Reopened for Exposure Gap

Problem:

```text
Runtime exposure or portal consumption is missing, so the team reopens architecture and creates new concepts.
```

Fix:

Classify the first missing link. If the architecture semantic capability already exists, keep architecture frozen and correct the contract definition, runtime exposure, portal integration, or evidence gap.

## 21. Runtime Success as Lineage Correctness

Problem:

```text
Runtime returns success, so lineage, provenance, and evidence inheritance are assumed correct.
```

Fix:

Verify lineage records, provenance, persistence target, lifecycle state, and read-back. Runtime success proves execution only at the observed evidence class.

## 22. Validation Artifact as Production Artifact

Problem:

```text
A validation output exists, so the production artifact or production path is treated as complete.
```

Fix:

Check whether the artifact came from the production path, persisted to the production state, and can be read back by the intended consumer.

## 23. Missing Evidence Scope as Global Absence

Problem:

```text
Evidence is missing from one inspected folder, report, or task, so the system concludes the evidence does not exist anywhere.
```

Fix:

Classify the inspected scope. Search or inspect the relevant source of truth before making a global absence claim.

## 24. Integration Gap as Architecture Gap

Problem:

```text
A portal button, runtime entrypoint, or binding is missing, so the team redesigns architecture.
```

Fix:

Keep the owner layer stable. Integration gaps are corrected in Product Build / Integration unless the semantic capability or owner boundary is proven wrong.

## 25. Potential Improvement as Required Governance

Problem:

```text
A model identifies a possible future improvement and creates a new contract, registry, or framework before the current gap is verified.
```

Fix:

Run the reality-first implementation check. Potential improvement is not sufficient reason to create architecture or governance artifacts.

## 26. Frozen Decision as Reference

Problem:

```text
Frozen architecture is treated as useful background rather than a binding constraint.
```

Fix:

Treat frozen decisions as constraints. Block semantic redesign, architecture expansion, and new conceptual layers unless an explicit Architecture Change Request reopens the boundary.
