# Freeze Enforcement Checklist

## Contents

- [Pre-Freeze](#pre-freeze)
- [Canonical Artifact Persistence Gate](#canonical-artifact-persistence-gate)
- [Freeze Enforcement](#freeze-enforcement)
- [Frozen Implementation Alignment Gate](#frozen-implementation-alignment-gate)
- [Cleanup / Migration Protocol](#cleanup--migration-protocol)
- [Failure States](#failure-states)
- [Production Claim Gate](#production-claim-gate)

Use before declaring architecture freeze, before cleanup/migration, and after any repository or workspace reset.

## Pre-Freeze

- Semantic acceptance completed.
- Authority actor recorded.
- Canonical path selected.
- Required artifacts listed.
- README/index/manifest created.
- Provenance recorded for each artifact.
- Original/reconstructed/derivative/missing status explicit.
- Hashes/checksums recorded if files are stable.
- Fresh-process read test planned.

## Canonical Artifact Persistence Gate

Pass only when:

```text
required artifacts exist
README exists
artifact index exists
provenance manifest exists
canonical path is unambiguous
all required files are readable from disk
fresh process can inspect the package
authority status is visible
provenance is explicit
```

Recommended extra checks:

```text
fresh task / clean workspace can inspect
hashes match manifest
no required artifact depends on temp/session path
```

## Freeze Enforcement

Frozen artifacts must be protected:

- Do not edit frozen records directly.
- Do not delete, rename, move, overwrite, or clean frozen records.
- Use amendments for changes.
- Keep product/runtime/experiment workspaces separate from frozen architecture records.
- Runtime and product may read contracts but must not mutate frozen architecture.
- Operational contracts may register production capabilities only when they preserve frozen architecture semantics.
- Operational contract amendments require a baseline contract and explicit lineage.
- Runtime evidence may support a production claim, but it does not change frozen semantics by itself.

Frozen decisions are constraints, not references.

Before proposing any change against a frozen area, validate:

```text
Is this a frozen boundary?
Is the issue actually owned by another layer?
Can existing governance resolve it?
```

If the issue is implementation, runtime binding, portal integration, evidence, maintenance, or documentation, keep architecture frozen and correct the owning layer.

## Frozen Implementation Alignment Gate

Use this gate automatically when architecture and semantic contracts are frozen and the work is implementation, runtime, portal integration, evidence, or binding.

Allowed:

- mapping
- implementation verification
- runtime binding
- portal consumption binding
- validation

Blocked unless explicitly reopened:

- semantic redesign
- architecture expansion
- new conceptual layers

Reality-first checks before creating new governance artifacts:

```text
existing implementation found?
runtime artifact found?
callable entrypoint found?
persistence/state found?
evidence read-back found?
```

Decision rule:

```text
Potential improvement is not enough.
Identify current gap -> classify gap -> apply minimum correction.
```

## Cleanup / Migration Protocol

Before cleanup:

```text
1. Run freeze integrity check.
2. Snapshot manifest and hashes.
3. Identify protected paths.
4. Confirm cleanup target excludes frozen records.
```

After cleanup:

```text
1. Verify protected paths still exist.
2. Verify required files readable.
3. Verify manifest references resolve.
4. Verify hashes/checksums.
5. Record post-cleanup status.
```

If any protected artifact is missing, classify as:

```text
Repository proof-chain impacted
```

Do not classify as architecture semantic failure unless ownership, authority, lifecycle, lineage, abstraction, or persistence semantics changed.

## Failure States

Use precise language:

```text
Architecture semantics preserved; repository proof impacted.
Architecture accepted; artifact persistence pending.
Architecture frozen semantically; freeze proof not rehydratable.
```

Do not use:

```text
Fully frozen
```

unless semantic acceptance and persistence/rehydratability both pass.

## Production Claim Gate

Before saying a production capability is complete, verify:

```text
capability registered
capability executed
persisted evidence exists
lifecycle state is correct
authority boundary respected
evidence level supports the claim
```
