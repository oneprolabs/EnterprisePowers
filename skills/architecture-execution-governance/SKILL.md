---
name: architecture-execution-governance
description: Use when architecture-bound work must resume safely across projects, chats, agents, or workspaces; especially when execution needs canonical context, explicit authority boundaries, capability preservation, fail-closed behavior, evidence-bound claims, and a factual handoff.
---

# Architecture Execution Governance

Use this skill as the continuity layer between accepted architecture decisions and actual execution. It turns architecture intent, ownership boundaries, runtime truth, validation evidence, and handoff state into a repeatable execution system.

## Mandatory execution chain

Before architecture, runtime, portal, build, repair, validation, packaging, release, or handoff work, apply this chain:

```text
onepro-collaboration-gate
-> ai-collaboration-operating-framework
-> architecture-evolution-framework
-> architecture-governance
-> architecture-execution-governance
-> actual execution
```

If a required skill is unavailable, stop and report the missing dependency. Do not continue from memory, summaries, imitation, or assumption.

## Rehydrate before acting

Read these package files first:

- [ARCHITECTURE_EXECUTION_BOOTSTRAP.md](ARCHITECTURE_EXECUTION_BOOTSTRAP.md) for operating rules and reusable prompts.
- [PROJECT_EXECUTION_PROFILE.yaml](PROJECT_EXECUTION_PROFILE.yaml) for project-specific architecture, runtime, authority, scope, and validation facts.
- [CURRENT_EXECUTION_HANDOFF.yaml](CURRENT_EXECUTION_HANDOFF.yaml) for the latest proven state, blockers, protected constraints, and next action.

Then read the accepted architecture baseline and canonical runtime, configuration, and path references named by the profile. Do not infer current truth from folders, scripts, filenames, generated summaries, or historical artifacts alone.

## Gates and execution rules

Start only after the latest approved intent, architecture mode, owner layer, semantic boundary, capabilities to preserve, canonical authorities, allowed write scope, forbidden changes, required evidence, and validation are known or explicitly marked `unknown`.

During execution:

- preserve existing proven capability unless an authorized decision supersedes it;
- write canonical state only through an explicitly authorized owner;
- keep changes inside the approved scope;
- do not let repair, debug, migration, fixture, or demo artifacts become production authorities;
- fail closed on missing, stale, or contradictory context;
- do not call an artifact validated, accepted, operational, or production-ready without the required evidence.

Before reporting completion, check architecture and semantic drift, capability loss, canonical-context drift, ownership or write-scope violations, historical contamination, evidence completeness, and regression against preserved capabilities. Downgrade the claim, repair within scope, or stop when a check fails.

## Handoff contract

After governed execution, update `CURRENT_EXECUTION_HANDOFF.yaml` with the current proven state, evidence level, blockers, last changes and evidence, protected constraints, canonical references, next valid action, allowed scope, stop conditions, and validation status. Keep it factual and make it the next executor's canonical resume point.

The YAML files are project-neutral templates. Copy them into the governed project and replace placeholders with verified facts; do not treat placeholders as runtime truth.

Use the new-project and continuation prompts in [ARCHITECTURE_EXECUTION_BOOTSTRAP.md](ARCHITECTURE_EXECUTION_BOOTSTRAP.md) when activating this framework.
