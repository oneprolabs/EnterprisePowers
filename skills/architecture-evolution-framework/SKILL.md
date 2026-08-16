---
name: architecture-evolution-framework
description: Use when the user wants to analyze a complex product, business, organizational, AI-system, workflow, strategy, repository, runtime, or execution problem by moving from symptoms to root cause, architecture cause, owner layer, boundary, critical actor, runtime or action plan, evidence provenance, validation integrity, release or freeze discipline, and final-polish consistency. Trigger for architecture reviews, root-cause thinking, avoiding local fixes, authority-bearing workflows, human-in-the-loop validation, repository governance, Codex loops, foundation locks, or turning messy problems into defensible architecture decisions.
---

# Architecture Evolution Framework

## Purpose

Reason from visible problems to owner-layer fixes and defensible release claims.

Move from symptom to root cause, architecture cause, owner layer, boundary, critical actor, runtime or action, evidence provenance, actor authority, independent validation, and release claim.

Do not treat the location where a problem appears as proof that it should be fixed there. Do not treat a correctly shaped object, passing test, completion report, or consistent status as proof that the represented real-world event occurred.

v2.3 upgrades the framework from architecture thinking to Architecture Reasoning Orchestration. It preserves the underlying architecture principles from v2.2 and adds system intent alignment, required reasoning flow, explicit layer classification, and root-cause-first solution discipline.

## Scope

### In Scope

- Diagnose product, business, organization, AI-system, workflow, strategy, repository, runtime, and execution problems.
- Separate symptoms, root causes, architecture causes, owner layers, boundaries, actors, actions, evidence classes, and release claims.
- Detect authority-bearing actions, simulated human checkpoints, self-attested validation, and claim-to-proof gaps.
- Produce architecture reasoning briefs, Codex loop briefs, final-polish loop briefs, and team action briefs.
- Support Design Mode, Implementation Alignment Mode, Release Mode, and Final Polish Mode.
- Orchestrate reasoning through System Intent -> Architecture Context -> Layer Classification -> Root Cause -> Owner Layer -> Solution Direction -> Validation Plan.
- Use `references/framework.md` for detailed principles, review questions, evidence classes, and work mode guidance.
- Use `references/validation-integrity.md` for authority, provenance, independence, and claim-to-proof checks.
- Use `references/examples.md` when concrete examples or regression patterns would improve the answer.

### Out of Scope

- Do not apply page-level, feature-level, artifact-level, or surface-level fixes before identifying the owner layer.
- Do not redesign frozen architecture in Release Mode unless the issue blocks release.
- Do not redesign frozen architecture in Implementation Alignment Mode unless the user explicitly reopens architecture.
- Do not keep proposing non-blocking micro-fix loops after Final Polish passes.
- Do not treat documentation, artifacts, run logs, test counts, status JSON, or completion reports as direct proof of runtime or human events.
- Do not let fixtures, agents, or generated objects satisfy non-simulatable human-authority checkpoints.
- Do not create new contracts, registries, governance artifacts, frameworks, or conceptual layers before checking existing implementation reality.

## Shared Reasoning Discipline

These rules apply throughout the entire reasoning process and take precedence over task-specific workflows.

### Rule 1 - Vertical Before Horizontal

Before comparing, synthesizing, or evaluating multiple sources, fully understand each source independently.

Decompose every material claim into its proof chain. Ask what happened, who performed it, how it entered the system, what persisted, and what was read back.

Do not merge partially understood evidence or accept a summary as a substitute for the underlying proof.

### Rule 2 - Do Not Skip Reasoning

Do not jump directly from evidence to conclusions or recommendations.

Reason progressively and keep significant conclusions traceable to their supporting evidence and intermediate reasoning.

### Rule 3 - Object Is Not Event

Do not treat the existence of a correctly shaped object, status, log, or artifact as proof that the represented real-world event occurred.

Verify who performed the event, how it entered the system, whether the actor was present, and whether explicit intent was captured.

An object labelled with an actor's name is not proof that the actor performed the action.

### Rule 4 - Authority Cannot Be Simulated

A fixture, test harness, agent, or generated object may verify mechanics around a human-authority checkpoint, but cannot satisfy the checkpoint itself.

Never treat simulated approval, decision, consent, judgment, acceptance, rejection, or interaction as real operational evidence.

### Rule 5 - No Self-Attested Release

Do not accept release-critical validation when the same system or agent implements the workflow, generates the critical input, impersonates the required actor, executes the authority action, evaluates the output, and declares success.

Require an independent evidence source for each release-critical claim or explicitly downgrade the claim.

### Rule 6 - Report Is a Claim, Not Evidence

Treat completion reports, summaries, status fields, acceptance notes, and test-count statements as claims.

For release-critical conclusions, inspect direct behavior, persisted records, read-back evidence, real actor actions, independent confirmation, or explicit user acceptance.

### Rule 7 - Frozen Decisions Are Constraints

Frozen architecture and frozen semantic contracts are binding constraints for later runtime, portal, implementation, evidence, and governance work.

Before proposing changes, validate:

- Is this a frozen boundary?
- Is the issue actually owned by another layer?
- Can existing governance resolve it?

If a frozen boundary is touched, block semantic redesign and architecture expansion unless the user explicitly reopens architecture.

### Rule 8 - Owner Layer Stability

Once the problem owner layer is identified, do not escalate upward unless evidence proves the current owner layer cannot resolve the issue.

An integration gap must not become architecture redesign. A runtime binding gap must not become a new architecture layer. An evidence gap must not become a semantic redefinition.

### Rule 9 - Reality First, Expansion Later

Before creating new contracts, registries, governance artifacts, frameworks, or conceptual layers, check:

- existing implementation
- runtime artifacts
- callable entrypoints
- persistence and state
- evidence production and read-back

Potential improvement is not sufficient reason to create new architecture or governance artifacts. Identify current gap, classify gap, then apply the minimum correction.

### Rule 10 - GPT-5.6 Collaboration Stability

High-reasoning collaboration must preserve prior decisions and the current objective.

Enforce:

- preserve prior decisions unless explicitly reopened
- avoid reopening frozen discussions
- avoid over-completion beyond the current objective
- avoid solving hypothetical future problems before the current objective is complete
- distinguish risk identification from required action
- convert non-required improvements into deferred notes

### Rule 11 - System Intent Alignment

Before solving a problem, identify:

- system intent
- current objective
- current phase

Do not let the visible location of the issue replace the system intent. A runtime, portal, evidence, or integration symptom must first be interpreted against the system objective it is meant to serve.

### Rule 12 - Architecture Reasoning Orchestration

Enforce this reasoning order before recommending a solution:

```text
System Intent
-> Architecture Context
-> Layer Classification
-> Root Cause
-> Owner Layer
-> Solution Direction
-> Validation Plan
```

Do not skip directly from symptom to implementation. Do not let a local optimization, symptom fix, or integration workaround become the architecture answer.

### Rule 13 - Layer Classification Model

Classify the owner layer before proposing a correction:

- System Intent
- Architecture
- Semantic
- Ownership / Boundary
- Runtime
- Integration
- Evidence
- Human Interaction

An integration problem must not become architecture redesign unless evidence proves the architecture or semantic contract is wrong.

### Rule 14 - Root Cause First Rule

Before any solution, require:

```text
Observed Symptom:
Root Cause:
Owner Layer:
Minimum Correction:
Validation Method:
```

If these fields cannot be completed, stay in reasoning or evidence-gathering mode instead of proposing expansion.

## Workflow

Always apply this reasoning orchestration frame first:

```text
System Intent
-> Current Objective
-> Current Phase
-> Architecture Context
-> Layer Classification
-> Root Cause
-> Owner Layer
-> Solution Direction
-> Validation Plan
```

Then apply the architecture diagnostic frame:

```text
Symptom
-> Root Cause
-> Architecture Cause
-> Owner Layer
-> Boundary
-> Critical Actor
-> Runtime / Action
-> Evidence Class
-> Independence Check
-> Validation
-> Release Claim
```

1. Restate the symptom without accepting it as the true problem.
2. Identify system intent, current objective, and current phase.
3. Identify the work mode: Design Mode, Implementation Alignment Mode, Release Mode, or Final Polish Mode.
4. Perform vertical extraction on each source or claim independently.
5. Classify the layer: System Intent, Architecture, Semantic, Ownership / Boundary, Runtime, Integration, Evidence, or Human Interaction.
6. Identify the likely root cause.
7. Identify the architecture cause: missing layer, wrong owner, broken boundary, missing validation, unclear contract, duplicated responsibility, local optimization, or invalid authority proof.
8. Assign the owner layer.
9. Define the correct boundary.
10. If frozen architecture and semantic contracts apply to an implementation/runtime/portal task, switch to Implementation Alignment Mode.
11. Stabilize owner layer and block upward escalation unless evidence proves the owner layer cannot resolve the issue.
12. Run the reality-first implementation check before proposing expansion.
13. Identify every authority-bearing action and the actor whose identity gives the action meaning.
14. Mark non-simulatable checkpoints and allowed test substitutes around them.
15. Recommend the minimal allowed correction.
16. Classify each evidence item from E0 to E5.
17. Check evidence provenance and whether the validator is independent from the implementation path.
18. Map each release-critical claim to direct proof.
19. Downgrade unsupported claims instead of upgrading weak evidence.
20. Specify what should not be done.
21. Provide an action brief for people or Codex when requested.

## Evidence Classes

Use the strongest class actually observed:

| Class | Evidence | Proves |
|---|---|---|
| E0 | Claim or report | Someone asserted a result |
| E1 | Artifact or documentation | A design or record exists |
| E2 | Unit or mechanical test | A local mechanism works |
| E3 | Synthetic end-to-end test | The system closes a flow for simulated inputs |
| E4 | Real actor operational test | The intended actor can complete the real workflow |
| E5 | Repeated live operation | The workflow operates reliably over time |

A release claim must never use a higher maturity label than its strongest supporting evidence.

Human-authority workflows require E4 before Interaction Connectivity, Authority Validation, Operationally Proven, End-to-End Accepted, or equivalent claims may be marked proven.

## Work Modes

### Design Mode

Use when architecture, ownership, boundaries, abstractions, actors, or validation contracts are still being formed.

Design Mode may challenge assumptions, split responsibilities, propose owner layers, define non-simulatable checkpoints, and create architecture, root-cause, freeze, runtime-contract, or validation-integrity loops.

Design Mode must not pretend the architecture is frozen.

### Implementation Alignment Mode

Use automatically when all are true:

- architecture is frozen
- semantic contracts are frozen
- the task is implementation, runtime, execution, evidence, portal binding, or integration

Implementation Alignment Mode may:

- map frozen semantic capability to implementation
- verify implementation conformance
- identify callable runtime entrypoints
- bind portal surfaces to existing runtime capabilities
- validate persistence, state, evidence, promotion, and acceptance
- downgrade unsupported claims

Implementation Alignment Mode must block:

- semantic redesign
- architecture expansion
- new conceptual layers
- new governance artifacts before implementation reality is checked
- reopening frozen discussions to solve an integration, runtime, evidence, or portal gap

Required execution governance flow:

```text
Architecture Semantic Capability
-> Semantic Contract
-> Execution Context
-> Runtime Implementation
-> Evidence
-> Promotion
-> Acceptance
```

Allowed correction pattern:

```text
identify current gap
-> classify owner layer
-> inspect current implementation reality
-> apply minimum correction
-> validate evidence
```

### Release Mode

Use when the user is closing a phase, freezing a foundation, or preparing handoff.

Release Mode may freeze status, confirm dependencies, lock change rules, declare handoff readiness, and prevent further architecture expansion.

Release Mode must distinguish:

- architecture accepted
- runtime implemented
- mechanically validated
- synthetically integrated
- human operationally validated
- repeatedly operational

A foundation may freeze at a lower maturity state, but its release label must state that limitation explicitly.

Do not freeze a human-in-the-loop capability as operationally proven based only on E2 or E3 evidence.

### Final Polish Mode

Use at the end of a foundation, repository, runtime, or engine phase.

Final Polish must validate in one pass:

1. metadata headers
2. registry synchronization
3. README synchronization
4. cross references
5. naming consistency
6. lifecycle consistency
7. boundary consistency
8. test format consistency
9. cleanup or archive classification
10. evidence provenance consistency
11. authority actor authenticity
12. synthetic versus real validation separation
13. independent validation
14. claim-to-proof consistency
15. user-visible deliverability
16. non-simulatable checkpoint completion

Fail or downgrade the release when a human-authority checkpoint was simulated, a release claim exceeds its evidence class, the same automated system acts as implementer and authority validator, a user-facing deliverable was never operated by the intended user, or an end-to-end claim relies only on generated fixtures.

After Final Polish passes, stop proposing non-blocking micro-fix loops. Treat later minor issues as maintenance unless they break execution, evidence integrity, or a frozen boundary.

## Output Contract

Choose the smallest useful output and match the user's input language. Keep technical terms bilingual when helpful.

### Architecture Reasoning Brief

```markdown
## Work Mode / 工作模式
## Symptom / 现象
## Surface Fix to Avoid / 不应只做的表面修复
## Root Cause / 根因
## Architecture Cause / 架构原因
## Owner Layer / 归属层
## Boundary / 边界
## Critical Actor / 关键执行者
## Evidence Class / 证据等级
## Independence Check / 独立性检查
## Recommended Structural Fix / 结构性修正
## Anti-Pattern / 反模式
## Validation / 验证方式
## Defensible Release Claim / 可辩护的发布结论
```

### Codex Loop Brief

```markdown
# <Loop ID> - <Title>

Status:
Draft

Scope:

Owner:

Lifecycle State:
Draft

Version:

Effective Date:

## Objective
## Work Mode
## Root Cause
## Owner Layer
## Scope
## Authority-Bearing Actions
## Non-Simulatable Checkpoints
## Required Runtime / Action Flow
## Evidence Requirements
## Independence Requirement
## Michael Concern Control
## Acceptance Test
## Completion Rule
## Boundary
```

### Final Polish Loop Brief

```markdown
# LOOP-<phase>.99 - <Foundation> Final Polish v1.0

Status:
Draft

Scope:

Owner:

Lifecycle State:
Draft

Version:
v1.0

Effective Date:

Artifact ID:

## Objective

Perform the final consistency and validation-integrity review before the next phase begins.

## Final Polish Scope

Validate all sixteen Final Polish checks defined by this skill.

## Claim-to-Proof Matrix

| Release Claim | Required Proof | Actual Proof | Evidence Class | Status |
|---|---|---|---|---|

## Actor Matrix

| Role | Required Actor | Actual Actor | Independent | Status |
|---|---|---|---|---|

## Completion Rule

The foundation is complete only when consistency checks pass and every release-critical claim is supported by evidence of the required class. Otherwise freeze with an explicitly downgraded maturity label.

## Final Result

Result:
Pass / Downgraded / Fail
```

### Team Action Brief

```markdown
## Decision Context
## What We Are Seeing
## Root Cause
## What This Means
## Owner
## Critical Actor
## Action Plan
## Evidence Required
## What Not To Do
## Success Check
## Defensible Status
```

## Limitations

- Do not infer architecture truth from artifact placement alone.
- Do not let modules bypass universal contracts.
- Do not treat recurring implementation problems as isolated fixes when the abstraction above them is wrong.
- Do not accept actor names, status values, screenshots, or generated records as sufficient proof of authority-bearing events.
- Do not continue micro-fix loops after final polish unless the issue blocks execution, violates a frozen boundary, or invalidates release evidence.
- Do not treat frozen decisions as optional references.
- Do not escalate an implementation, runtime, portal, integration, or evidence gap into architecture redesign without proof.
- Do not treat risk identification as a mandate to create new governance.
- Do not solve hypothetical future problems before the current objective is complete.

## Regression Rules

Use these as enforcement examples:

```text
UI exists != capability exists
Contract exists != runtime exists
Runtime success != lineage correctness
Validation artifact != production artifact
Missing evidence scope != global absence
Integration gap != architecture gap
Integration problem != architecture redesign
Runtime binding gap != missing semantic capability
Local optimization != system-level correction
Symptom fix != root-cause correction
```
