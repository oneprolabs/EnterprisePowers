# Architecture Execution Bootstrap

## Purpose

Use this bootstrap whenever architecture-bound work resumes in a new project, chat, workspace, agent, or handoff. Its job is to compose the existing execution-governance skill chain and prevent drift across contexts.

This file is operational context, not a replacement for the skills themselves.

## Mandatory Usage

Before any architecture, runtime, portal, build, repair, validation, packaging, release, or handoff action, apply this execution chain:

```text
onepro-collaboration-gate
-> ai-collaboration-operating-framework
-> architecture-evolution-framework
-> architecture-governance
-> architecture-execution-governance
-> actual Codex execution
```

If any required skill is unavailable, stop. Do not proceed by memory, summary, imitation, or assumption.

## Load First

Before acting, read:

- `PROJECT_EXECUTION_PROFILE.yaml`
- `CURRENT_EXECUTION_HANDOFF.yaml`
- the current architecture baseline referenced by the profile
- the canonical runtime, configuration, and path references named by the profile

Do not infer current truth from folders, scripts, filenames, generated summaries, or historical artifacts alone.

## Pre-Execution Gate

Execution may start only after these fields are known or explicitly marked `unknown`:

- latest approved intent
- architecture mode
- owner layer
- semantic boundary
- existing capabilities to preserve
- canonical runtime, configuration, and path authority
- allowed write scope
- forbidden changes
- required evidence
- required validation

No pass, no execution.

## Execution Rules

- Latest approved intent outranks discovered historical implementation.
- No current truth may be inferred from folders, scripts, filenames, or old outputs alone.
- Existing proven capability must survive unless explicitly superseded by an authorized decision.
- Repair, debug, migration, and inspection tools cannot become production owners by accident.
- Canonical state may be written only by an actor or process with explicit write authority.
- Do not overwrite, delete, rename, move, or replace protected artifacts without authority and preservation evidence.
- Fail closed on missing, stale, or contradictory context.
- Sample IDs, fixtures, demo paths, mock credentials, and test records cannot become production dependencies.
- Keep execution inside the approved scope. Do not expand into redesign, cleanup, or unrelated modernization.
- Claims must match evidence. A created file is not validated, accepted, operational, or production-ready unless the required evidence exists.

## Post-Execution Gate

Before reporting completion, check for:

- architecture drift
- semantic drift
- capability loss
- canonical context drift
- ownership or write-scope violations
- historical contamination
- evidence completeness
- regression against preserved capabilities

If any check fails, downgrade the claim, repair within scope, or stop and request authority.

## Handoff Update Requirements

Update `CURRENT_EXECUTION_HANDOFF.yaml` after every governed execution with:

- current proven state
- blockers or authority gaps
- last execution changes
- must-not-change constraints
- canonical runtime and context references used
- next valid action
- validation status and evidence level

The handoff is the next executor's canonical resume point. Keep it factual, current, and free of speculative redesign.

## Starter Prompt For A Brand-New Project Or Chat

```text
Apply the architecture execution bootstrap package in this project.

First read:
- ARCHITECTURE_EXECUTION_BOOTSTRAP.md
- PROJECT_EXECUTION_PROFILE.yaml
- CURRENT_EXECUTION_HANDOFF.yaml

Use this mandatory chain before execution:
onepro-collaboration-gate
-> ai-collaboration-operating-framework
-> architecture-evolution-framework
-> architecture-governance
-> architecture-execution-governance
-> actual Codex execution

If any required skill is unavailable, stop and report that condition. Do not proceed by memory.

Rehydrate the canonical project context, run the pre-execution gate, preserve existing capabilities, execute only inside the allowed write scope, validate with the required evidence, then update CURRENT_EXECUTION_HANDOFF.yaml with the proven state and next valid action.
```

## Continuation Prompt For An Existing Project Or Chat

```text
Continue from the existing architecture execution bootstrap package.

Read the latest:
- PROJECT_EXECUTION_PROFILE.yaml
- CURRENT_EXECUTION_HANDOFF.yaml
- referenced architecture baseline
- referenced canonical runtime/config/path records

Treat CURRENT_EXECUTION_HANDOFF.yaml as the canonical resume point unless it conflicts with a newer approved user instruction or canonical source. Run the pre-execution gate before changing anything.

Preserve listed capabilities, stay inside the allowed write scope, avoid forbidden changes, validate the requested claim to the required evidence level, then update CURRENT_EXECUTION_HANDOFF.yaml with what changed, what was validated, what remains blocked, and the next valid action.
```
