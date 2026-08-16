# Review Checklist

## Contents

- [Mode Selection](#0-mode-selection)
- [Change Classification](#1-change-classification)
- [Authority](#2-authority)
- [Ownership and Boundary](#3-ownership-and-boundary)
- [Artifact and Repository](#4-artifact-and-repository)
- [Freeze Integrity](#5-freeze-integrity)
- [Implementation Alignment](#6-implementation-alignment)
- [Architecture-to-Runtime-to-Portal Binding](#7-architecture-to-runtime-to-portal-binding)
- [Capability Exposure Contract](#8-capability-exposure-contract)
- [Contract Execution Chain Governance](#9-contract-execution-chain-governance)
- [Operational Contract Governance](#10-operational-contract-governance)
- [Validation Integrity](#11-validation-integrity)
- [Lifecycle](#12-lifecycle)
- [Output](#output)

Use this checklist when reviewing an architecture governance situation. Answer with the strongest defensible claim, not the most optimistic one.

## 0. Mode Selection

- Is architecture frozen?
- Are semantic contracts frozen?
- Is the task implementation, runtime, execution, evidence, portal binding, or integration?
- If yes to all, has Implementation Alignment Mode been activated?
- Are only mapping, implementation verification, runtime binding, portal binding, and validation being performed?
- Is semantic redesign, architecture expansion, or new conceptual-layer creation blocked unless explicitly reopened?

## 1. Change Classification

- What changed or is proposed to change?
- Does it affect architecture semantics, or only implementation, product surface, operations, or documentation?
- Is the concern caused by a local implementation failure or a broken architecture boundary?
- Is a new owner layer actually required?
- Has existing implementation reality been checked before creating new contracts, registries, governance artifacts, or frameworks?

## 2. Authority

- Who owns the architecture decision?
- Who accepted the decision?
- Who may amend, supersede, or retire it?
- Was the authority action performed by the required actor?
- Was any authority action simulated by a fixture, report, script, or agent?

## 3. Ownership and Boundary

- Which owner layer owns the issue?
- Does the proposed fix leak responsibility across layers?
- Is there duplicate ownership?
- Is a product/runtime convenience being used to alter architecture semantics?
- Does the fix preserve the frozen core and route extension through the correct boundary?
- Once the owner layer is identified, is it kept stable through correction?
- Is any upward escalation backed by evidence that the current owner layer cannot resolve the issue?

## 4. Artifact and Repository

- Where is the canonical architecture artifact?
- Is the canonical path unambiguous?
- Does an artifact index exist?
- Does a provenance manifest exist?
- Are records original, reconstructed, derivative, or missing?
- Can a fresh process read the package?
- Are hashes/checksums present and valid when required?

## 5. Freeze Integrity

- Is the architecture semantically accepted?
- Is the canonical artifact persisted?
- Is it rehydratable from outside the producing task/session?
- Is authority status visible in every freeze-critical record?
- Is the frozen area isolated from mutable product/runtime/experiment areas?
- Has cleanup, migration, or reset modified protected artifacts?
- Are frozen decisions being treated as constraints, not references?
- Before proposing a change, has the review asked whether this is a frozen boundary, whether another layer owns it, and whether existing governance resolves it?

## 6. Implementation Alignment

- Does implementation map to the architecture contract?
- Does implementation conform to the Capability Exposure Contract where runtime execution is required?
- Is runtime using architecture as read-only authority, not mutating it?
- Is the runtime capability exposed as an executable binding?
- Can a UI action bypass the architecture authority path?
- Does product state differ from knowledge/canonical state?
- Has the existing implementation been inspected?
- Has a runtime artifact been inspected?
- Has a callable entrypoint been inspected?
- Has persistence/state been inspected?
- Has evidence read-back been inspected?
- Is the flow Architecture Semantic Capability -> Semantic Contract -> Execution Context -> Runtime Implementation -> Evidence -> Promotion -> Acceptance?

## 7. Architecture-to-Runtime-to-Portal Binding

- Architecture Capability: Exists?
- Runtime Exposure: Exists?
- Portal Consumption: Exists?
- Persistence: Exists?
- Evidence: Exists?
- Does the chain preserve Architecture Semantic Capability -> Runtime Capability Exposure Contract -> Portal Interaction Surface?
- Is architecture semantic meaning owned by architecture, not runtime or portal?
- Does runtime expose an executable capability contract?
- Does portal consume the runtime capability instead of standing in for it?
- Is UI existence being mistaken for capability existence?
- Is contract existence being mistaken for runtime availability?
- Is runtime execution being claimed without persisted evidence?
- Is runtime success being treated as lineage correctness?
- Is a validation artifact being treated as a production artifact?
- Is missing evidence scope being treated as global absence?
- Is an integration gap being treated as an architecture gap?

## 8. Capability Exposure Contract

- Is there a capability identity?
- Is there an owner?
- Is there an invocation contract?
- Is there an input contract?
- Is there an output contract?
- Is there a lifecycle contract?
- Is there a persistence contract?
- Is there an evidence contract?
- Is provenance recorded?
- If the capability belongs to the Intelligence Engine runtime layer, is it named as an Intelligence Engine Runtime Capability, Runtime Capability Binding, or Capability Exposure Contract instead of being treated as an external Runtime Provider?

## 9. Contract Execution Chain Governance

- Does the capability follow Architecture -> Contract -> Implementation -> Runtime Binding -> Evidence -> Acceptance?
- Is there a gap between contract and implementation?
- Is there a gap between implementation and runtime?
- Is there a gap between runtime and evidence?
- Is there a gap between runtime exposure and portal integration?
- Classify any failure as architecture semantic gap, contract definition gap, runtime capability exposure gap, portal integration gap, or evidence gap.

## 10. Operational Contract Governance

- Is every production capability registered with capability_id, owner, version, input contract, output contract, lifecycle, persistence, authority boundary, and evidence level?
- Is every executable architecture capability backed by a Capability Exposure Contract before portal consumption is claimed?
- Does the capability follow the chain from Architecture Semantics to Capability Exposure Contract to Operational Contract to Runtime Implementation to Runtime Binding to Evidence Production to Human Authority?
- Is there a baseline contract before any amendment?
- Are amendments and replacements linked to their version relationships?
- Is any contract session-only, orphaned, or drifting without documentation?
- Does the production claim show execution, persisted evidence, correct lifecycle state, and authority boundary compliance?

## 11. Validation Integrity

- What is the release claim?
- What evidence directly supports it?
- What is the evidence class: E1, E2, E3, E4, or E5?
- Does the claim exceed the evidence?
- Are reports being treated as proof?
- Are objects being treated as events?
- Is UI existence being treated as capability existence?
- Is contract existence being treated as runtime availability?
- Are UI/API responses being treated as runtime execution proof?
- Is runtime execution being treated as accepted without persisted evidence?
- Are generated artifacts being treated as accepted knowledge?

## 12. Lifecycle

- Is the change an amendment, new version, supersession, retirement, or maintenance fix?
- Is historical context preserved?
- Are rejected/deferred/superseded states explicit?
- Is any accepted decision silently overwritten?

## Output

Use this structure:

```text
Decision:
Pass / Pass with correction / Downgraded / Fail

Owner:
...

Architecture reopen:
Yes / No

Strongest evidence class:
E1 / E2 / E3 / E4 / E5

Required correction:
...

Failure classification:
Architecture semantic gap / Contract definition gap / Runtime capability exposure gap / Portal integration gap / Evidence gap / None

Non-goals:
...
```
