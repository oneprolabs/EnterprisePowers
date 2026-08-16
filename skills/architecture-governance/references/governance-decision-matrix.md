# Governance Decision Matrix

## Contents

- [Quick Decision Table](#quick-decision-table)
- [Implementation Alignment Mode Trigger](#implementation-alignment-mode-trigger)
- [State Separation](#state-separation)
- [Architecture-to-Runtime-to-Portal Decision Test](#architecture-to-runtime-to-portal-decision-test)
- [Freeze Claim State Matrix](#freeze-claim-state-matrix)

Use this matrix to decide whether a change reopens architecture or belongs to Product Build, Runtime, Operations, Integration, Maintenance, or Documentation.

## Quick Decision Table

| Proposed change | Owner | Reopen architecture? |
|---|---|---:|
| Add a new product page, dashboard, queue, filter, search, or notification | Product Build | No |
| Add a connector that follows existing intake contract | Product Build / Integration | No |
| Add a new intake lane that inherits shared intake boundary | Product Build + Operations | No |
| Tune priority, cadence, batch size, retry, freshness, or escalation thresholds | Production Operation | No |
| Register an operational contract that conforms to frozen architecture semantics | Operations / Runtime | No |
| Register a Capability Exposure Contract for an existing architecture semantic capability | Runtime / Operations | No |
| Add a Runtime Capability Binding that implements an existing Capability Exposure Contract | Runtime / Implementation | No |
| Connect a portal surface to an already exposed runtime capability | Product Build / Integration | No |
| Amend an operational contract without changing frozen architecture semantics | Operations / Runtime + Authority owner | No |
| Fix a bug in persistence, read-back, API binding, rendering, or workflow execution | Maintenance / Runtime | No |
| Fix a missing runtime exposure for an already defined architecture capability | Runtime / Integration | No, unless semantics change |
| Rename UI text without changing canonical meaning | Product Build / Documentation | No |
| Move or archive historical non-canonical artifacts | Repository Maintenance | No, but run freeze integrity check |
| Change owner responsibility between layers | Architecture | Yes |
| Change Observation, Learning, Intelligence, Decision Support, or Authority semantics | Architecture | Yes |
| Change canonical lifecycle meaning | Architecture | Yes |
| Remove or weaken lineage/provenance semantics | Architecture | Yes |
| Change who can approve, reject, supersede, or freeze | Architecture | Yes |
| Let runtime/product surface directly mutate canonical architecture or knowledge state | Architecture | Yes |
| Change persistence semantics for canonical records | Architecture | Yes |
| Replace an operational contract in a way that changes architecture semantics, authority, lifecycle, lineage, or persistence meaning | Architecture | Yes |
| Introduce a new owner layer responsibility | Architecture | Yes |
| Redefine an architecture semantic capability because runtime exposure is missing | Architecture | Yes |

## Implementation Alignment Mode Trigger

Switch automatically to Implementation Alignment Mode when:

```text
Architecture Status: Frozen
Semantic Contract Status: Frozen
Task Type: Implementation / Runtime / Portal Integration / Evidence / Binding
```

Allowed:

- mapping frozen semantics to implementation
- implementation verification
- runtime binding
- portal consumption binding
- validation and evidence read-back

Blocked unless explicitly reopened:

- semantic redesign
- architecture expansion
- new conceptual owner layers
- governance artifact creation before implementation reality is checked

Before any proposed expansion, run:

```text
Existing implementation check
Runtime artifact check
Callable entrypoint check
Persistence/state check
Evidence read-back check
```

If a current gap can be classified as contract definition, runtime exposure, portal integration, evidence, maintenance, or documentation, do not reopen architecture.

## State Separation

Do not collapse these states:

```text
Presentation State
Workflow State
Operational State
Runtime Binding State
Knowledge State
Authority State
Repository State
```

Examples:

- Page opened = presentation state only.
- Job queued = workflow/operational state only.
- Portal control exists = not runtime capability exposure.
- Contract exists = not runtime binding availability.
- Processing complete = not knowledge accepted.
- Button clicked = not authority event unless actor, intent, persistence, and read-back are present.
- Candidate created = not canonical.
- Runtime executed = not accepted claim unless persisted evidence, lifecycle, and authority boundary are shown.
- UI/API response = not runtime execution proof unless execution and persisted evidence are shown.
- Generated artifact = not accepted knowledge unless authority and lifecycle acceptance are shown.
- Runtime success = not lineage correctness unless provenance and lineage are verified.
- Validation artifact = not production artifact unless the production path and persistence target match.
- Missing evidence in one scope = not global absence until the relevant source scope is inspected.
- Integration gap = not architecture gap unless the semantic capability or owner boundary is proven wrong.

## Architecture-to-Runtime-to-Portal Decision Test

Use this test before reopening architecture for a runtime or portal failure:

```text
Architecture Semantic Capability: Exists?
Runtime Capability Exposure Contract: Exists?
Runtime Capability Binding: Exists?
Portal Interaction Surface: Exists?
Persisted Evidence: Exists?
```

Classify the first missing link:

| Missing link | Failure classification | Default owner |
|---|---|---|
| Architecture semantic capability | Architecture semantic gap | Architecture |
| Capability Exposure Contract | Contract definition gap | Architecture + Runtime owner |
| Runtime Capability Binding | Runtime capability exposure gap | Runtime / Implementation |
| Portal consumption | Portal integration gap | Product Build / Integration |
| Persisted proof | Evidence gap | Runtime / Operations |

Do not use "Runtime Provider" to imply an external provider when the capability belongs to the Intelligence Engine runtime layer. Prefer Intelligence Engine Runtime Capability, Runtime Capability Binding, or Capability Exposure Contract.

Owner layer stability rule:

```text
Once the first missing link is classified, keep the owner layer stable.
Escalate upward only if direct evidence proves that layer cannot resolve the issue.
```

## Freeze Claim State Matrix

Every architecture closure should include:

| State | Required values |
|---|---|
| Architecture Status | Draft / Review Pending / Accepted / Frozen / Superseded |
| Repository Status | Not Written / Written / Persisted / Rehydratable / Reconstructed |
| Authority Status | Pending Review / Human Accepted / Authorized / Superseded |
| Provenance Status | Original / Reconstructed / Derivative / Missing |
| Evidence Boundary | E1 / E2 / E3 / E4 / E5 |
| Operational Contract Status | Unregistered / Registered / Amended / Replaced / Superseded |
| Runtime Exposure Status | Missing / Contracted / Implemented / Bound / Evidence-Producing |
| Portal Consumption Status | Missing / Surface Only / Bound / Human-Operable |

Never report `Frozen` without repository, authority, provenance, and evidence status.
