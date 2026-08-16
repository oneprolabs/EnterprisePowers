---
name: architecture-governance
description: "Use when a user needs to govern architecture decisions after or during review: deciding whether a change should reopen architecture, identifying authority and owner boundaries, protecting frozen architecture records, mapping implementation to architecture or operational contracts, validating production claims against evidence, or creating controlled amendments without adding unnecessary layers."
---

# Architecture Governance v1.4

Use this skill when architecture decisions must become protected, inspectable, traceable, and evolvable assets rather than temporary discussion outcomes.

This skill is generic. Treat source incidents as pattern sources only; do not encode a domain, company, product, runtime, portal, or AI-system as mandatory behavior.

v1.4 upgrades governance behavior from collaboration enforcement to Reasoning-to-Execution Governance. It does not change architecture semantics. It adds a handoff gate from architecture reasoning into execution, explicit minimal-correction discipline, claim scope enforcement, and regression cases discovered from the OnePro collaboration retrospective.

## Core Rule

Do not create a new architecture layer to solve a governance failure.

Frozen decisions are constraints, not references. Once architecture semantics or semantic contracts are frozen, they constrain all later implementation, runtime, portal, governance, and reporting work until an explicit Architecture Change Request reopens them.

Governance controls protect architecture decisions across their lifecycle:

```text
Architecture decision
→ Review
→ Acceptance
→ Canonical artifact
→ Operational contract
→ Reasoning-to-execution handoff
→ Implementation alignment
→ Freeze enforcement
→ Controlled change
→ Supersession / retirement
```

Runtime-capable architecture decisions must also pass the mandatory binding model:

```text
Architecture Semantic Capability
        ↓
Semantic Contract
        ↓
Execution Context
        ↓
Runtime Implementation
        ↓
Evidence
        ↓
Promotion
        ↓
Acceptance
```

For portal-facing runtime capabilities, preserve the existing boundary model:

```text
Architecture Semantic Capability
        ↓
Runtime Capability Exposure Contract
        ↓
Portal Interaction Surface
```

Architecture owns semantic capability meaning. Runtime exposes executable capability contracts. Portal consumes runtime capabilities and provides human interaction.

## When To Use

Use this skill for questions like:

- Should this change reopen architecture?
- Who owns this decision?
- Is this a product/runtime issue or an architecture issue?
- Is this freeze actually protected?
- Is this release claim supported by evidence?
- Is this production claim backed by execution, persistence, lifecycle, and authority evidence?
- Was an accepted architecture decision persisted, rehydratable, and governed?
- Did implementation silently change architecture semantics?
- Did operational contract drift occur without a baseline, amendment, or replacement?
- Does an architecture capability have a runtime exposure contract?
- Is a portal surface being mistaken for runtime capability availability?
- Is runtime execution being claimed without persisted evidence?
- Should an old architecture be superseded, amended, or retained?

Do not use it to design a product UI, implement runtime behavior, or re-argue an already frozen architecture unless a real owner, authority, lifecycle, lineage, abstraction, or persistence-semantic break is shown.

## Governance Workflow

Apply the smallest workflow that answers the request.

1. **Classify the change.** Determine whether it affects architecture semantics or only product surface, runtime implementation, operational policy, documentation hygiene, or maintenance.
2. **Run the Reasoning-to-Execution Handoff Gate.** Confirm the AEF decision, governance review scope, and execution boundary before implementation.
3. **Select enforcement mode.** If architecture is frozen, semantic contracts are frozen, and the task is implementation, runtime, or portal integration, switch automatically to Implementation Alignment Mode.
4. **Apply freeze gate.** Before proposing changes, ask whether the target is a frozen boundary, whether the issue is owned by another layer, and whether existing governance resolves it.
5. **Identify authority.** Record who can accept, freeze, amend, supersede, or retire the architecture decision.
6. **Locate the owner boundary.** Identify which owner layer owns the decision and whether a new layer is justified.
7. **Stabilize owner layer.** Once the owner layer is identified, do not escalate upward unless evidence proves that layer cannot resolve the issue.
8. **Apply Minimal Correction Principle.** Check existing governance coverage, classify the actual gap, then apply the smallest sufficient correction.
9. **Run reality-first implementation checks.** Before creating contracts, registries, governance artifacts, or frameworks, inspect existing implementation, runtime artifacts, callable entrypoints, persistence, and state.
10. **Check artifacts.** Verify canonical path, manifest, provenance, status, and rehydratability.
11. **Check runtime exposure.** For architecture semantic capabilities that must execute, verify a Runtime Capability Exposure Contract before validating portal consumption.
12. **Check operational contracts.** For production capabilities, verify registration, contract lineage, lifecycle, persistence, authority boundary, and evidence level.
13. **Check evidence.** Match each release, production, runtime, or freeze claim to E1-E5 proof.
14. **Enforce claim scope.** Evidence scope must match claim scope.
15. **Enforce freeze.** If frozen semantics are touched, block the change and require an Architecture Change Request (ACR).
16. **Preserve lifecycle.** Use baselines, amendments, versions, replacements, supersession, and retirement. Do not silently overwrite accepted records.
17. **Report with caveats.** State the strongest defensible claim and evidence class.

## Reasoning-to-Execution Handoff Gate

Before execution, require:

```text
AEF decision
-> Governance review
-> Execution
```

Check:

- What decision was accepted?
- What scope was frozen or left open?
- Which owner layer executes?
- Which governance controls already exist?
- What evidence will prove execution without changing the architecture claim?

If the AEF decision is missing, ambiguous, or reopened without authority, pause execution and return to reasoning or decision clarification.

## Minimal Correction Principle

Before adding governance artifacts, contracts, registries, frameworks, or layers:

```text
Check existing governance coverage
-> classify gap
-> apply smallest sufficient correction
```

Gap classes:

- missing enforcement of existing rule
- missing runtime binding
- missing integration binding
- missing evidence read-back
- missing lifecycle/provenance metadata
- missing authority record
- true architecture semantic gap

Only a true architecture semantic gap justifies reopening architecture.

## Claim Scope Enforcement

Evidence scope must match claim scope.

Rules:

- `not found in workspace` does not mean `does not exist globally`
- `missing evidence` does not mean `missing capability`
- `local validation passed` does not mean `production proven`
- `synthetic actor completed flow` does not mean `human authority accepted`
- `runtime artifact exists` does not mean `runtime was invoked successfully`

When scope does not match, downgrade the claim instead of expanding the evidence.

## Enforcement Modes

### Implementation Alignment Mode

Switch to this mode automatically when all are true:

- architecture is frozen
- semantic contracts are frozen
- the task is implementation, runtime, execution, evidence, portal binding, or integration

Allowed actions:

- map existing semantics to implementation
- verify implementation conformance
- bind runtime entrypoints
- connect portal surfaces to existing runtime capability bindings
- validate persisted evidence and state
- downgrade unsupported claims

Blocked unless architecture is explicitly reopened:

- semantic redesign
- architecture expansion
- new conceptual layers
- reclassification of owner layers without evidence
- creation of governance artifacts before implementation reality is checked

Decision rule:

```text
If the gap is implementation/runtime/portal integration, fix the owning implementation layer.
Do not convert it into architecture redesign.
```

### Design Mode

Use only when architecture semantics, owner boundaries, or contracts are still legitimately open.

### Release / Freeze Mode

Use when closing or protecting a foundation. This mode may enforce locks, downgrade claims, or require an ACR. It must not add new architecture unless a frozen semantic boundary is proven invalid.

## Freeze Enforcement Gate

Before proposing any change, validate:

```text
Is this a frozen boundary?
Is the issue actually owned by another layer?
Can existing governance resolve it?
```

If yes, do not reopen architecture. Apply the minimum correction at the owning layer.

Frozen decisions constrain later work:

- Runtime may implement or expose frozen semantics, not redefine them.
- Portal may consume runtime bindings, not stand in for capability existence.
- Governance may enforce, register, validate, amend, or downgrade, not invent new architecture to describe missing implementation.

## Owner Layer Stability Rule

Once the problem owner layer is identified, keep it stable through the correction.

Do not escalate upward from Product Build, Runtime, Integration, Operations, Maintenance, Documentation, or Validation into Architecture unless evidence proves:

- the identified owner layer cannot resolve the issue
- the frozen semantic contract is internally inconsistent
- the owner boundary itself is wrong
- authority, lifecycle, lineage, or persistence semantics must change

Example:

```text
Integration gap -> Integration correction
Runtime binding gap -> Runtime / Implementation correction
Evidence gap -> Runtime / Operations correction
Architecture gap -> Architecture correction only when semantic capability is actually missing or wrong
```

## Reality-First Implementation Check

Before creating a new contract, registry, governance artifact, framework, layer, or abstraction, require:

```text
Existing implementation check
Runtime artifact check
Callable entrypoint check
Persistence/state check
Evidence read-back check
```

No expansion before reality check:

```text
Potential improvement is not sufficient reason to create new architecture or governance artifacts.
Identify current gap -> classify gap -> apply minimum correction.
```

## GPT-5.6 Collaboration Stability Rules

When collaborating with high-reasoning models, enforce these controls:

- preserve prior decisions unless the user explicitly reopens them
- avoid reopening frozen discussions
- avoid over-completion beyond the current objective
- avoid solving hypothetical future problems before the current objective is complete
- distinguish risk identification from required action
- convert "possible improvement" into "defer" unless it is necessary to close the current gap
- prefer the smallest allowed correction under the current mode

## Governance Capabilities

### 1. Decision Governance

Protect the authority behind architecture acceptance.

Check:

- decision owner
- accepted scope
- rationale
- approval boundary
- whether the authority act was real or simulated
- whether the acceptance is semantic only, repository-backed, or operationally proven

### 2. Ownership Governance

Prevent local problems from becoming new layers.

Ask:

```text
Does this require a new owner responsibility?
Or does it belong to Product Build, Runtime, Integration, Operations, Maintenance, or Documentation?
```

Reopen architecture only for:

- ownership change
- abstraction break
- authority semantics change
- lifecycle semantics change
- lineage semantics break
- persistence semantics change
- canonical-state meaning change

### 3. Artifact Governance

Protect canonical architecture records.

Require:

- canonical path
- artifact index
- provenance manifest
- version/status fields
- original/reconstructed/derivative/missing distinction
- fresh-process readability
- explicit authority status

### 4. Freeze Enforcement

Freeze is not a label. It is an enforced state.

A defensible freeze requires:

```text
Semantic Acceptance
+ Canonical Artifact Persistence
+ Rehydratability
+ Provenance Integrity
+ Authority Visibility
+ Mutation Control
```

Frozen artifacts must not live inside disposable product, runtime, or experiment workspaces without protection.

### 5. Change Governance

Frozen means controlled evolution, not permanent immobility.

If frozen semantics must change, require an ACR:

```text
Need change
→ impact analysis
→ authority review
→ amendment
→ new version or supersession
```

### 6. Implementation Alignment

Implementation must conform to architecture contracts. It must not silently redefine them.

Correct dependency direction:

```text
Architecture Semantic Capability
→ Semantic Contract
→ Execution Context
→ Runtime Implementation
→ Evidence
→ Promotion
→ Acceptance
```

Incorrect:

```text
Product surface or runtime
→ silent architecture mutation
```

Detect gaps at every handoff:

- contract exists but implementation does not conform
- implementation exists but runtime binding is unavailable
- runtime binding executes but evidence is not persisted
- portal surface exists but does not consume the runtime capability
- validation artifact exists but production artifact is missing
- evidence scope is missing but cannot be treated as global absence without source inspection

Implementation Alignment Mode must verify the current reality before creating new governance artifacts:

- existing code or workflow
- runtime artifacts
- callable entrypoints
- persistence and state records
- evidence production and read-back

### 7. Architecture-to-Runtime-to-Portal Binding Governance

Govern runtime-capable architecture decisions through this boundary model:

```text
Architecture Semantic Capability
        ↓
Runtime Capability Exposure Contract
        ↓
Portal Interaction Surface
```

Rules:

- Architecture owns semantic capability meaning and must not be redefined by runtime or portal convenience.
- Runtime exposes executable capability contracts that bind semantic capability to callable behavior.
- Portal consumes runtime capabilities and provides human interaction, visibility, and intervention surfaces.
- Portal must not be used as proof that the capability exists.
- A contract must not be used as proof that runtime is available.
- Runtime execution must not be accepted without persisted evidence.

Required audit checks:

```text
Architecture Capability: Exists?
Runtime Exposure: Exists?
Portal Consumption: Exists?
Persistence: Exists?
Evidence: Exists?
```

Failure classification:

- architecture semantic gap
- contract definition gap
- runtime capability exposure gap
- portal integration gap
- evidence gap

Terminology correction:

```text
"Runtime Provider" terminology should not imply an external provider when the capability belongs to the Intelligence Engine runtime layer.
```

Preferred terms:

- Intelligence Engine Runtime Capability
- Runtime Capability Binding
- Capability Exposure Contract

Use these terms when governing Intelligence Engine-owned runtime capabilities. Do not turn an internal runtime capability into an external-provider search unless the architecture explicitly assigns ownership outside the Intelligence Engine runtime layer.

### 8. Capability Exposure Contract Governance

Every executable architecture capability requires a Capability Exposure Contract with:

- capability identity
- owner
- invocation contract
- input contract
- output contract
- lifecycle contract
- persistence contract
- evidence contract
- provenance

The contract is a governance bridge, not a new architecture layer. It must preserve existing architecture semantics while making runtime capability exposure inspectable.

### 9. Operational Contract Governance

Govern the chain from architecture semantics to real production operation without creating a new architecture layer.

Required chain:

```text
Architecture Semantics
→ Capability Exposure Contract
→ Operational Contract
→ Runtime Implementation
→ Runtime Binding
→ Evidence Production
→ Human Authority
```

Every production capability requires registration:

- `capability_id`
- owner
- version
- invocation contract
- input contract
- output contract
- lifecycle
- persistence
- provenance
- authority boundary
- evidence level

Require contract lineage:

```text
baseline contract
→ amendments
→ replacements
```

Each amendment or replacement must identify its baseline, version relationship, authority status, and evidence impact.

Prevent:

- orphan amendments
- session-only contracts
- undocumented semantic drift

Execution claim boundary:

```text
Artifact exists ≠ Production complete
UI exists ≠ capability exists
Contract exists ≠ runtime available
UI/API response ≠ runtime execution proof
Runtime execution ≠ accepted claim without persisted evidence
Generated artifact ≠ accepted knowledge
Runtime success ≠ lineage correctness
Validation artifact ≠ production artifact
Missing evidence scope ≠ global absence
Integration gap ≠ architecture gap
Not found in workspace ≠ does not exist globally
Missing evidence ≠ missing capability
```

Production claims require:

- capability executed
- persisted evidence
- correct lifecycle state
- authority boundary respected
- runtime binding verified

### 10. Validation Governance

Separate claims from proof.

Evidence classes:

- `E1` Architecture contract evidence
- `E2` Mechanical/unit evidence
- `E3` Synthetic integration evidence
- `E4` Real actor operational evidence
- `E5` Repeated live operation evidence

Hard rules:

```text
Object exists ≠ event happened
Report says pass ≠ direct proof
Generated approval ≠ human authority
Current-task read-back ≠ cross-task persistence
UI exists ≠ capability exists
Contract exists ≠ runtime available
UI/API response ≠ runtime execution proof
Runtime execution ≠ accepted claim without persisted evidence
Generated artifact ≠ accepted knowledge
Runtime success ≠ lineage correctness
Validation artifact ≠ production artifact
Missing evidence scope ≠ global absence
Integration gap ≠ architecture gap
Not found in workspace ≠ does not exist globally
Missing evidence ≠ missing capability
```

## v1.4 Regression Cases

Use these to detect reasoning-to-execution governance failure:

- Internal capability misclassified as external provider.
- Integration gap escalated into architecture change.
- Runtime existence confusion.
- Governance over-expansion.
- Validation scope overclaim.

### 11. Lifecycle Governance

Never erase architecture history.

Use:

- amendment
- versioning
- supersession
- retirement
- provenance
- historical preservation

Do not edit frozen artifacts directly to make history look clean.

## References

Load these only when needed:

- [Review Checklist](references/review-checklist.md): use for architecture governance review passes.
- [Governance Decision Matrix](references/governance-decision-matrix.md): use to classify changes and decide whether architecture must reopen.
- [Freeze Enforcement Checklist](references/freeze-enforcement-checklist.md): use before/after freeze, cleanup, migration, or repository restructure.
- [Architecture Change Request Template](references/architecture-change-request-template.md): use when a frozen architecture semantic change is proposed.
- [Operational Contract Template](references/operational-contract-template.md): use when registering, amending, replacing, or validating a production capability contract.
- [Final Freeze Validation Template](references/final-freeze-validation-template.md): use before declaring final architecture freeze.
- [Anti-Pattern Catalogue](references/anti-pattern-catalogue.md): use when diagnosing governance drift or overclaiming.
- [Example Workflow](references/example-workflow.md): use as a generic end-to-end workflow for applying this skill.
