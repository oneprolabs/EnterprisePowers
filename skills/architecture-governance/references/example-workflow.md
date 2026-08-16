# Example Workflow

## Contents

- [Scenario](#scenario)
- [Step 1 — Separate Problems](#step-1--separate-problems)
- [Step 2 — Check Frozen Semantics](#step-2--check-frozen-semantics)
- [Step 3 — Check Repository Proof](#step-3--check-repository-proof)
- [Step 4 — Check Runtime Binding](#step-4--check-runtime-binding)
- [Step 5 — Check Operational Contract](#step-5--check-operational-contract)
- [Step 6 — Apply Corrections](#step-6--apply-corrections)
- [Step 7 — Final Report](#step-7--final-report)

This example is generic. It uses a fictional product system to show how to apply the skill.

## Scenario

A team says:

```text
The architecture is frozen, but after a UI rebuild the architecture folder is missing.
Also, the new runtime binding cannot find the production intake entrypoint.
Should we reopen architecture?
```

## Step 1 — Separate Problems

Classify:

```text
UI rebuild:
Product surface concern

Missing architecture folder:
Repository/artifact governance concern

Runtime binding missing entrypoint:
Product Build / Runtime integration concern

Production capability claimed complete:
Operational contract and evidence concern
```

Do not reopen architecture yet.

## Step 2 — Check Frozen Semantics

Ask:

- Did owner layers change?
- Did authority change?
- Did lifecycle change?
- Did lineage or persistence semantics change?
- Did the runtime/product surface mutate canonical state?

If no, architecture semantics remain frozen.

## Step 3 — Check Repository Proof

Run:

```text
canonical path exists?
required artifacts exist?
manifest exists?
hashes match?
fresh process can read?
provenance visible?
authority accepted?
```

If missing, classify:

```text
Architecture semantics preserved;
repository proof-chain impacted.
```

## Step 4 — Check Runtime Binding

Require repository evidence:

```text
executable entrypoint
function
CLI
adapter
queue
consumer
testable path
```

If not found, classify:

```text
Missing Runtime Exposure
```

not:

```text
Missing Architecture
```

## Step 5 — Check Operational Contract

For any production capability claim, require:

```text
capability_id
owner
version
input contract
output contract
lifecycle
persistence
authority boundary
evidence level
```

Then verify:

```text
baseline contract exists
amendments link to baseline
replacements identify superseded versions
runtime execution happened
evidence persisted
authority boundary was respected
```

If only a UI/API response or generated artifact exists, downgrade the claim.

## Step 6 — Apply Corrections

- Restore or sync canonical artifacts.
- Validate from fresh process.
- Keep provenance explicit if reconstructed.
- Route runtime binding to Product Build / Integration.
- Register or amend the operational contract without changing frozen architecture semantics.
- Require ACR only if frozen semantics must change.

## Step 7 — Final Report

```text
Architecture reopen:
No

Repository proof:
Restored / Pending

Runtime binding:
Product Build concern

Operational contract:
Registered / Amendment required / Evidence downgraded

Evidence class:
E1 for architecture contract
E2/E3 for mechanics
E4 only after real actor operation
```
