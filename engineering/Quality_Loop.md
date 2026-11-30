# Quality Loop: detect, report, fix

Every Ejadah repository finds, reports and fixes defects the same way, in three pillars.
This document holds the rules. The machinery lives in `ejadah-control-center/quality/`,
and the plan that introduced it is
[`plans/PLAN-2026-11-30-quality-loop`](../plans/PLAN-2026-11-30-quality-loop/plan.md).
It follows [Work_Tracking.md](Work_Tracking.md): Git is truth, GitHub is execution, and no
status is ever written by hand.

> **No model in the loop.** Agents may *write* mutators, rules and tests. Running, judging,
> triaging and reporting are plain scripts with exit codes, so a result is identical
> whoever runs it, wherever, at a given commit.

## Pillar 1: Detect (the mischief monkey)

The monkey's only job is to break things, one at a time, and record what every surface did.

- **Operators are patterns, not targets.** An operator such as "swap `>` for `>=`",
  "insert *not* after *shall*", "convert °C to °F without converting the value" or "move
  an `@implements` marker" is applied to every matching site that an engine finds by
  parsing the repository at a pinned commit. New code is covered the moment it lands.
- **Every operator has a control.** Each operator is paired with a whitespace or identity
  twin, and where it applies, a *metamorphic pair* that changes both sides of a link the
  same way. The control and the pair must stay quiet. If one of them reacts, the harness
  or the product is noisy, and that is a finding in its own right.
- **Surfaces are registered with a human location.** A surface is an output a person
  reads: a view, a report, a CLI answer. Each is registered with its product, view and
  element, for example *Sanad › Design-to-code Mapping › Agreement column*. A surface
  census fails the run if the product exposes a view that is not registered.
- **Each cell gets one verdict:** `detected`, `blind`, `silent-change`,
  `false-assurance` (a verdict still says ok where it should not), `false-alarm` or
  `crash`.
- **One unit dictionary:** `quality/units/units.yaml`. No operator carries its own
  conversion table.

## Pillar 2: Report (findings)

- **A finding is a cluster, written as one YAML file** (`quality/findings/FND-nnnn.yaml`,
  schema `quality/schema/finding.schema.json`). Cells that share an operator family,
  surface, symptom and site kind form one finding with an instance count, not
  thirty-eight findings.
- **A finding always says where it was seen** (`observed_in`: view › element, row,
  before, after, expected). It also says which surfaces did catch it, the scenario, and
  the command that reproduces it, with the fixture, commit, environment and determinism
  count.
- **Triage is done by rule.** `quality/triage/rules.yaml` is versioned, first match
  wins, and sets the class and severity. People review only the clusters no rule
  matched, rule conflicts and new S1 findings. A correction becomes a rule, never a
  one-off edit.
- **The issue and the board row are generated from the YAML**, idempotently, and are
  never hand-edited. Posting to GitHub needs the owner's standing go-ahead for that
  repository.
- **No `status` field.** State is derived from pointers:
  - no issue → *new*
  - issue → *reported*
  - regression test → *reproduced*
  - fix merged and a verify run green → *verified*
  - fingerprint seen again → *regressed*

## Pillar 3: Fix and test

1. **Reproduce.** The scenario is frozen as a failing test, tagged with the finding id.
2. **Fix.** An executor opens a *draft* PR. It fixes the code, never the assertion, and in
   the same PR removes the known-gap entry. Findings labelled `owner-gate` are not
   fixed by agents.
3. **Gate.** CI checks that:
   - the PR names the finding
   - its repro passes for every instance in the cluster
   - the controls stay quiet
   - two runs are byte-identical
   - the PR does not edit a test together with the code it tests
4. **Merge.** A human merges; agents never do.
5. **Verify.** The nightly run at the merge commit marks the finding verified. If the
   fingerprint reappears, the issue reopens with the new evidence.

## Tests come first, from someone else

The acceptance tests and answer files for any quality-loop component are written before
that component, by a different executor that has not seen the implementation. A PR may
not change both the tests (or answers) and the code they test. Answer files are signed
by a human.

## Plans map to commits

A plan that changes code is a file in Git (`plans/<PLAN-id>/plan.md`) with a
machine-readable `steps.yaml`. Each step has an id, the repositories and paths it may
touch, a `done_when` sentence and a `verify` command.

Every commit implementing a step carries these trailers:

```
Plan: PLAN-2026-11-30-quality-loop
Plan-Step: P1.2
Plan-Version: <short sha of plan.md>
```

`quality/plans/trace.mjs` derives a ledger (step → repository → commit range → files)
from those trailers. `plan verify` runs each step's `verify` at the step's head commit and
reports:
- missing steps
- orphan commits
- out-of-scope files
- dependency order
- drift from the plan version

A plan is done when `plan verify` exits 0, not when someone says so.
