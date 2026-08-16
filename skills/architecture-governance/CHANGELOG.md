# Changelog

## v1.4 - Reasoning-to-Execution Governance

This release upgrades governance enforcement without changing architecture semantics.

Added:

- Reasoning-to-Execution Handoff Gate: AEF decision -> Governance review -> Execution.
- Minimal Correction Principle before adding governance artifacts or conceptual layers.
- Claim Scope Enforcement requiring evidence scope to match claim scope.
- Explicit examples:
  - not found in workspace != does not exist globally
  - missing evidence != missing capability
- Regression cases:
  - Internal capability misclassified as external provider.
  - Integration gap escalated into architecture change.
  - Runtime existence confusion.
  - Governance over-expansion.
  - Validation scope overclaim.

Preserved:

- v1.3 freeze enforcement, owner-layer stability, implementation alignment, and reality-first checks.
- Existing architecture-to-runtime-to-portal binding model.
- Existing evidence classes and production-claim boundaries.
- Existing freeze, lifecycle, amendment, and operational contract governance.

## v1.3 - GPT-5.6 Collaboration Enforcement

This release upgrades governance behavior without changing architecture semantics.

Added:

- Implementation Alignment Mode for frozen architecture + frozen semantic contracts + implementation/runtime/portal tasks.
- Freeze Enforcement Gate that treats frozen decisions as constraints, not references.
- Owner Layer Stability Rule to prevent integration/runtime/evidence gaps from escalating into architecture redesign without proof.
- Reality-First Implementation Check before creating contracts, registries, governance artifacts, frameworks, or conceptual layers.
- No Expansion Before Reality Check rule.
- GPT-5.6 collaboration stability rules: preserve prior decisions, avoid reopening frozen discussions, avoid over-completion, avoid future-problem solving before current-objective completion, and separate risk identification from required action.
- Execution governance flow: Architecture Semantic Capability -> Semantic Contract -> Execution Context -> Runtime Implementation -> Evidence -> Promotion -> Acceptance.
- Regression examples:
  - UI exists != capability exists
  - Contract exists != runtime exists
  - Runtime success != lineage correctness
  - Validation artifact != production artifact
  - Missing evidence scope != global absence
  - Integration gap != architecture gap

Preserved:

- Existing architecture principles.
- Existing architecture-to-runtime-to-portal binding model.
- Existing evidence classes and production-claim boundaries.
- Existing freeze, lifecycle, amendment, and operational contract governance.
