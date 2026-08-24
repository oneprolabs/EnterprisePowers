<div align="center">

# ⚡ Enterprise Powers

### Operational skills for architecture reasoning, governance, and durable human–model collaboration.

[![Agent Skills](https://img.shields.io/badge/agent_skills-4-1F6FEB?style=flat-square)](#skills)
[![Node.js](https://img.shields.io/badge/node-%E2%89%A518-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#install)
[![Git](https://img.shields.io/badge/versioned_with-Git-F05032?style=flat-square&logo=git&logoColor=white)](#maintaining)

[Install](#install) · [Explore skills](#skills) · [Maintain](#maintaining)

</div>

---

Enterprise Powers is a focused collection of installable agent skills for long-running enterprise work. It helps teams reason from symptoms to owner-layer decisions, govern frozen architecture, and preserve collaboration quality across context and execution loops.

## Why Enterprise Powers?

| Architecture reasoning | Architecture governance | Human–model collaboration |
| :--- | :--- | :--- |
| Find root causes, owner layers, and defensible actions. | Protect accepted decisions and validate claims against evidence. | Keep intent, authority, context, and handoff rules stable over time. |

## Skills

| Skill | Use it when you need to… |
| --- | --- |
| [AI Collaboration Operating Framework](skills/ai-collaboration-operating-framework/) | establish roles, collaboration modes, decision continuity, and validation handoff between people and models. |
| [Architecture Evolution Framework](skills/architecture-evolution-framework/) | move from symptoms to root cause, owner layer, evidence, validation, and release discipline. |
| [Architecture Governance](skills/architecture-governance/) | govern architecture decisions, freeze enforcement, contracts, amendments, and evidence-backed claims. |
| [Architecture Execution Governance](skills/architecture-execution-governance/) | resume architecture-bound work across chats, agents, and workspaces with canonical context, authority boundaries, capability preservation, execution gates, and evidence-bound handoffs. |

Every skill is a complete directory. Its `SKILL.md` is the entry point; supporting references, assets, and agent metadata must remain with it.

## Install

### One command

Requires Node.js 18 or later.

```bash
# Codex
npx --yes github:oneprolabs/EnterprisePowers install --target codex

# Claude Code
npx --yes github:oneprolabs/EnterprisePowers install --target claude
```

Install to any compatible skills directory:

```bash
npx --yes github:oneprolabs/EnterprisePowers install --target-dir /path/to/skills
```

The installer copies all four skills. It will not overwrite an existing skill unless you explicitly add `--force`.

### Git checkout

Use a checkout when you want Git-based updates or intend to contribute:

```bash
git clone git@github.com:oneprolabs/EnterprisePowers.git ~/.enterprise-powers
mkdir -p ~/.agents/skills
ln -s ~/.enterprise-powers/skills ~/.agents/skills/enterprise-powers
```

Codex discovers skills from `~/.agents/skills/`. For Claude Code, link or copy the same `skills/` directory under `~/.claude/skills/`. Restart the agent after first installation, then invoke a skill by name or ask for work that matches its description.

## Repository layout

```text
EnterprisePowers/
├── skills/                  # Installable skills; one directory per skill
│   ├── ai-collaboration-operating-framework/
│   ├── architecture-evolution-framework/
│   ├── architecture-governance/
│   └── architecture-execution-governance/
├── bin/enterprise-powers.mjs # Node installer used by npx
├── AGENTS.md                # Instructions for coding agents and maintainers
├── CLAUDE.md -> AGENTS.md   # Shared instructions for Claude-based tooling
└── package.json             # npm package and CLI definition
```

## Maintaining

Git is the source of repository history. Keep skill directory names stable and version releases through commits, tags, and each skill's existing changelog or migration notes—not through directory-name suffixes.

### Architecture execution continuity

The [Architecture Execution Governance](skills/architecture-execution-governance/) skill provides a small bootstrap package for enterprise work that must survive context changes. It combines a mandatory execution chain with three project-portable files:

- `ARCHITECTURE_EXECUTION_BOOTSTRAP.md` defines the fail-closed rule, pre- and post-execution gates, and reusable activation prompts.
- `PROJECT_EXECUTION_PROFILE.yaml` records verified project facts, runtime and configuration authority, canonical paths, preserved capabilities, scope, and validation requirements.
- `CURRENT_EXECUTION_HANDOFF.yaml` records the current proven state, blockers, protected constraints, next valid action, and evidence status.

Together they make execution continuity explicit: the next executor rehydrates canonical context, changes only within authorized scope, preserves proven capability, and makes completion claims only at the level supported by evidence.

Before changing a skill, read [AGENTS.md](AGENTS.md). It defines the guardrails for preserving package integrity and reviewing changes. `CLAUDE.md` points to the same instructions so Codex-style and Claude-style contributors follow one source of truth.

## License

The repository license has not yet been selected. A license must be added by the rights holder before public redistribution. Until then, all rights are reserved.
