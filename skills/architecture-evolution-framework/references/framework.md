# Architecture Evolution Framework Reference

## Purpose

AEF helps teams avoid local fixes, identify the real owner layer, verify authority-bearing actions, and turn discussion into defensible action and release claims.

## Core Pattern

```text
Observe
-> Abstract
-> Separate Responsibility
-> Define Ownership
-> Freeze Boundary
-> Enforce Mode
-> Identify Critical Actor
-> Implement Runtime
-> Classify Evidence
-> Check Independence
-> Validate
-> Calibrate Release Claim
-> Repeat
```

## Core Principles

1. Every problem has an owner layer.
2. Root cause must be solved at its owner layer.
3. Never fix an implementation if the root cause belongs to the abstraction above it.
4. Architecture precedes implementation.
5. Runtime behavior is the truth when it conflicts with documentation.
6. Validation decides; reporting records.
7. A report is a claim, not direct evidence.
8. An object is not proof that the represented event occurred.
9. Authority-bearing actions derive meaning from the real actor.
10. Fixtures may validate mechanics but cannot satisfy human-authority checkpoints.
11. Release-critical validation must not be self-attested.
12. A release label must not exceed the strongest observed evidence class.
13. Single ownership prevents system bloat.
14. Boundaries must be frozen before runtime expansion.
15. Human reasoning must be captured before automation is trusted.
16. Architecture, repository, migration, cleanup, runtime, and operational acceptance are different states.
17. Final polish should collect consistency and validation-integrity checks into one pass, then freeze or downgrade explicitly.
18. Frozen decisions are constraints, not references.
19. Once an owner layer is identified, keep it stable unless evidence proves it cannot resolve the issue.
20. Reality must be checked before expansion; existing implementation, runtime artifact, callable entrypoint, persistence/state, and evidence read-back precede new governance artifacts.
21. Potential improvement is not required action.
22. Implementation alignment after freeze must preserve architecture semantics and correct the owning implementation layer.

## Work Mode Selection

### Design Mode

Use when the system still needs abstraction, ownership, boundary, actor, or validation-contract decisions.

Outputs may include audit loops, root-cause loops, architecture design loops, freeze loops, runtime-contract loops, and validation-integrity amendments.

### Implementation Alignment Mode

Use automatically when architecture and semantic contracts are frozen and the task is implementation, runtime, execution, evidence, portal binding, or integration.

Allowed:

- mapping frozen semantics to implementation
- verifying implementation conformance
- binding runtime entrypoints
- connecting portal surfaces to existing runtime capability bindings
- validating persistence, state, evidence, promotion, and acceptance

Blocked unless explicitly reopened:

- semantic redesign
- architecture expansion
- new conceptual owner layers
- new governance artifacts before implementation reality is checked

Required flow:

```text
Architecture Semantic Capability
-> Semantic Contract
-> Execution Context
-> Runtime Implementation
-> Evidence
-> Promotion
-> Acceptance
```

Mode decision:

```text
If the gap is integration, fix Integration.
If the gap is runtime binding, fix Runtime / Implementation.
If the gap is evidence, fix Runtime / Operations.
Escalate to Architecture only when semantic capability, owner boundary, authority, lifecycle, lineage, or persistence semantics are proven wrong.
```

### Release Mode

Use when a phase is ready to close.

Separate architecture acceptance, runtime implementation, mechanical validation, synthetic integration, human operational validation, and repeated live operation.

A lower maturity state may be frozen, but must not be described using a higher maturity label.

### Final Polish Mode

Run one pass across repository consistency and validation integrity:

- metadata
- registry
- README
- references
- naming
- lifecycle
- boundary language
- test structure
- cleanup classification
- evidence provenance
- actor authenticity
- synthetic versus real separation
- independent validation
- claim-to-proof consistency
- user-visible deliverability
- non-simulatable checkpoint completion

After Final Polish passes, stop suggesting additional non-blocking micro-fixes.

## Common Anti-Patterns

- Fixing the visible page instead of the underlying layer.
- Adding a new module because an existing module is unclear.
- Treating run logs, status JSON, or completion reports as validation.
- Treating documentation as proof of capability.
- Treating a correctly shaped object as proof of the real-world event.
- Allowing adapters, agents, or teams to self-declare success.
- Letting the implementer impersonate the authority actor and then validate the result.
- Using synthetic end-to-end evidence to claim real operational acceptance.
- Using local cache as source of truth.
- Creating artifacts to describe missing runtime behavior.
- Creating governance artifacts before checking implementation reality.
- Treating a potential improvement as mandatory work.
- Reopening frozen architecture to solve an implementation, integration, runtime, portal, or evidence gap.
- Treating frozen decisions as background references instead of constraints.
- Mixing consumption, decision, and operations experiences.
- Mixing baseline, migration, cleanup, and registry in one governance artifact.
- Continuing micro-fix loops after a final polish has passed.

## From-Scratch Review Questions

1. If we designed from scratch today, would this still exist?
2. What is its single responsibility?
3. Which layer owns it?
4. What does it consume?
5. What does it produce?
6. What must it never do?
7. Which actions are authority-bearing?
8. Which actor's identity gives those actions meaning?
9. Which checkpoints cannot be simulated?
10. What validates each claim?
11. What evidence class is actually present?
12. Who produced the evidence?
13. Is the validator independent?
14. Does the release label exceed the proof?
15. What breaks if we delete it?
16. Is this a design, release, final-polish, or maintenance issue?
17. Are architecture and semantic contracts frozen?
18. If yes, is this Implementation Alignment Mode?
19. Has owner layer escalation been blocked unless evidence requires it?
20. Has existing implementation reality been inspected before adding governance?
21. Is this action required for the current objective, or only a future risk/improvement?

## Team Use Cases

### Product Architecture
Separate a UI symptom from UX, data, workflow, authority, validation, or architecture problems.

### Business Model
Separate a pricing symptom from value metric, buyer, distribution, margin, trust, proof, or operating model causes.

### GTM
Separate campaign underperformance from ICP, message, channel, trust, timing, offer, sales motion, or evidence quality.

### Organization
Separate execution delay from unclear ownership, missing decision rights, weak handoff, duplicated responsibility, or simulated approval.

### AI System Design
Separate agent failure from source quality, validation, routing, memory, tool, governance, authority, or experience-layer problems.

### Repository Governance
Separate target structure, migration history, cleanup classification, registry, lifecycle, naming, freeze responsibilities, and release evidence.
