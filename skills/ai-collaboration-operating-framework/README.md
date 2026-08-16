# AI Collaboration Operating Framework v1.0

Defines how Human + Model collaborate in long-running architecture and execution projects.

This framework is responsible for collaboration behavior:

- who owns intent and decisions
- how the model supports reasoning and execution alignment
- how prior and frozen decisions are preserved
- how risks, required actions, and deferred improvements are separated
- how validation is handed off without overclaiming

It does not replace Architecture Evolution Framework or Architecture Governance. It coordinates with them:

```text
AI Collaboration Operating Framework
-> stabilizes Human + Model collaboration

Architecture Evolution Framework
-> orchestrates system reasoning

Architecture Governance
-> enforces reasoning-to-execution discipline
```

## Package Contents

- `SKILL.md`: Codex skill entrypoint.
- `collaboration-operating-model.md`: end-to-end collaboration workflow.
- `role-boundary-model.md`: Human and Model authority boundaries.
- `context-preservation-rules.md`: rules for preserving decisions across long-running work.
- `collaboration-modes.md`: Exploration, Freeze, Implementation Alignment, and Validation modes.
- `decision-continuity-rules.md`: rules for closed and frozen decisions.
- `validation-handoff-rules.md`: handoff from reasoning/execution into validation.
- `changelog.md`: release notes.

