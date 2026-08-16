# Final Freeze Validation Template

## Contents

- [Scope](#scope)
- [Semantic Acceptance Gate](#semantic-acceptance-gate)
- [Canonical Artifact Persistence Gate](#canonical-artifact-persistence-gate)
- [Provenance](#provenance)
- [Freeze Enforcement](#freeze-enforcement)
- [Claim-to-Proof Matrix](#claim-to-proof-matrix)
- [Final Decision](#final-decision)
- [Downgrade Rule](#downgrade-rule)

Use this template before claiming an architecture is finally frozen.

```markdown
# Final Architecture Freeze Validation — <Architecture Name> <Version>

## Scope

Architecture:

Version:

Canonical path:

## Semantic Acceptance Gate

Status:

Authority actor:

Acceptance record:

Evidence class:

Accepted scope:

Explicit exclusions:

## Canonical Artifact Persistence Gate

Required artifact count:

Canonical path exists:

README exists:

Artifact index exists:

Provenance manifest exists:

All required files exist:

All required files readable:

Hashes/checksums validated:

Fresh-process validation:

Fresh-task / clean-workspace validation:

## Provenance

Original artifacts:

Reconstructed artifacts:

Derivative artifacts:

Missing artifacts:

Provenance caveats:

## Freeze Enforcement

Repository isolation:

Access/mutation controls:

Dependency direction:

ACR process defined:

Cleanup/migration protection:

Drift detection:

## Claim-to-Proof Matrix

| Claim | Required proof | Actual proof | Evidence class | Result |
|---|---|---|---|---|
| Architecture semantics accepted | Authority acceptance | | E1/E4 as applicable | |
| Canonical artifacts persisted | Disk + manifest + hashes | | E2 | |
| Package rehydratable | Fresh process/task read | | E2/E3 | |
| Human authority connected | Real actor action | | E4 | |
| Repeated live operation | Repeated usage | | E5 | |

## Final Decision

Result:

- [ ] Pass
- [ ] Downgraded
- [ ] Fail

Strongest defensible evidence class:

Final status:

Remaining caveats:

Next owner:
```

## Downgrade Rule

If canonical artifacts are not rehydratable, downgrade from `Frozen` to:

```text
Semantically accepted; repository validation pending
```

If human authority is simulated, do not claim E4.
