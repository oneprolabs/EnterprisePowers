# Agent Instructions

## Repository purpose

Enterprise Powers is a repository of self-contained agent skills for enterprise architecture reasoning, architecture governance, and human–model collaboration.

## Repository rules

- Use Chinese for conversations with repository collaborators. Use English for all repository-facing content, including code comments, README files, documentation, commit messages, pull-request text, and issue text.
- Read `README.md` before making repository changes.
- Treat every directory under `skills/` as a complete, installable package.
- Do not alter skill behavior, supporting references, assets, or agent metadata without an explicit request.
- Do not add version suffixes to skill directory names. Use Git history and the package's existing changelog or migration notes for version management.
- Keep repository tooling and documentation outside `skills/`.
- Do not add company-confidential information, credentials, customer data, or private environment details.

## Changes and review

Before handing off a change:

1. Confirm that all skill package files remain present.
2. Check that `SKILL.md` files and their YAML frontmatter were not changed unintentionally.
3. Test the relevant npm command or Node CLI behavior.
4. Review the final Git diff for unrelated changes.

The root `README.md` is the public installation and usage reference. Keep it concise and in English.
