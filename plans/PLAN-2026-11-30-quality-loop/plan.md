# Ejadah Quality Loop: Detect (Mischief Monkey) → Report (Findings) → Fix & Test

## Context
Right now issues across the Ejadah repos are found and tracked in several separate ways:
- the Sanad consistency suite (`sanad-e2e/consistency`, 9 hand-picked mutations aimed at requirements)
- sanad-e2e sheets
- nightly CI issues
- Markdown S-nnn rows in `FINDINGS-ALL.md`

There is no machine-readable finding format and no mutation engine that works on code it hasn't seen before. A finding today also doesn't say which view showed the problem. For example, S-205 says "Agreement ok", not "Software View › Design-to-Code Mapping › Agreement column". Triage is done by hand per item, which does not scale to sweeps that produce thousands of cells.

Goal: one estate-wide structure built on three pillars, each with a fixed contract.
1. **Detect:** a deterministic mischief monkey that generates mutations from the code and specs it finds, including new code. It is not a hand-written list.
2. **Report:** one finding format that names the exact product, view and element where the problem was (or should have been) seen, and is triaged by rules rather than by people.
3. **Fix & test:** an agent opens a draft PR that turns the repro into a regression test, and a human merges it. A re-run of the monkey verifies the fix and reopens the finding on regression.

Decisions so far: all Ejadah repos are in scope; scripted, deterministic mutators only (no LLM in run, judge, triage or report, see the deterministic-tests rule); Board + GitHub issue are the human views; fixes are agent-drafted with a human merge.

## Where it lives
- **Doctrine:** `ejadah-foundation/engineering/Quality_Loop.md`, next to `Work_Tracking.md` / `Agent_Fleet.md`.
- **Machinery:** `ejadah-control-center/quality/`. Control-center already owns the estate schema (`organization/github-schema.yaml`), bootstrap (`github-bootstrap.py`), idempotent issue sync (`scripts/item_sync.py`, `lc-key` marker) and `workflow-templates/`.
  - `quality/monkey/` holds the engines, operators and runner (Node 22)
  - `quality/surfaces/` holds the surface census
  - `quality/triage/rules.yaml` holds the triage rules
  - `quality/schema/` holds `finding`, `quality`, `surface` and `triage-rule` JSON schemas
  - `quality/findings/` is the registry, one YAML per finding cluster (source of truth)
  - `quality/sync/` generates the issue and board row from each finding
  - `workflow-templates/quality-monkey.yml` and `quality-fix-gate.yml`
- **Per repo:** `.ejadah/quality.yaml` (surfaces, fixtures, engines on/off, severity matrix) + `.ejadah/quality-expected.json`.

---

## Pillar 1: Detect (Mischief Monkey)

### 1.1 How it works on new code
Operators are **patterns over a syntax tree, not targets**. Each engine parses whatever is in the repo at the pinned commit and finds every site the operator could change. New code is therefore covered the moment it lands.

| Engine | Parses | Finds sites like |
|---|---|---|
| `code` (tree-sitter: C, C++, TS/JS, Python, Rust) | source files | comparisons, numeric literals, boolean conditions, arithmetic, returns, calls, guards, `@implements`/`@verifies` markers |
| `quantity` (grammar for number · range · comparator · unit · tolerance, extending sweep.mjs `FIG`/`SWAP`) | requirement Markdown/YAML, SysML text, README claims | "2–8 °C", "≤ 500 ms", "±0.5 %", "shall not exceed 40" |
| `spec` (requirement grammar) | requirement files, trace links, roles | modal verbs, negations, quantifiers, IDs, allocations, DAL, hazards |
| `model` (SysML v2 text) | `.sysml` | ports, connections, multiplicities, attribute values/units |
| `test` | test files | assertions, expected values, skips, verified-requirement tags |
| `env` / `state` / `input` / `process` | the workspace itself | index, baselines, clock, TZ, tools, files, concurrency |

**Choosing sites, deterministically.** The engine lists sites in a stable sorted order. Sites linked to a requirement through the trace index come first, because those are where cross-artefact checks apply. Then:
- **PR mode:** only sites in the diff, plus the requirements that diff touches.
- **Nightly:** every site, or a seeded sample up to a budget.

**Coverage of the monkey itself.** Each run reports sites found / sites mutated, and lists new code that has no trace link, so unmonitored code is visible.

**Surface census, so new views can't hide.** `quality/surfaces/census.mjs` lists the product's observable outputs: Sanad `package.json` `contributes.views/commands/webviews`, CLI subcommands, and report generators. The run fails if any of them is not registered in `quality.yaml` with an oracle. A new view then has to declare what it should react to.

### 1.2 Operator catalogue (comprehensive; ids `MM-<ENGINE>-<OP>`)

**Code (mutation-testing operators, applied to the subject code Sanad analyses):**

| Family | Operators |
|---|---|
| Relational (ROR) | every swap among `>`, `>=`, `<`, `<=`, `==`, `!=`; condition → `true` / `false` |
| Boundary | literal ±1, float ±ε, loop bound off-by-one, inclusive ↔ exclusive |
| Logical / negation | insert `!`, remove `!`, `&&` ↔ `\|\|`, invert whole condition, drop one conjunct |
| Arithmetic | `+`↔`-`, `*`↔`/`, remove `%`, flip unary minus, swap operands |
| Constant / unit | literal → 0 / 1 / -1 / MAX, sign flip; scale ×10 / ×1000 (ms↔s); remove unit conversion (°C↔°F formula) |
| Return / statement | replace return value, early return, delete call, delete assignment, remove `else` / `break`, swap two adjacent statements |
| Guard / error | remove null or bounds check, remove error branch, swallow error |
| Type / width | narrow integer width, signed ↔ unsigned |
| Concurrency (C) | remove lock / `volatile`, reorder writes |
| Interface | swap argument order, change default parameter |
| Trace marker | remove, move to the wrong symbol, or point to the wrong requirement on `@implements`/`@verifies` (from sweep.mjs `code`, `test`, `unlink`, `move`) |

**Requirements / spec (from the `quantity` and `spec` engines):**

| Family | Operators |
|---|---|
| Range | widen, narrow, shift, invert (8–2), open ↔ closed bound, two-sided → one-sided |
| Unit | swap unit (°C→°F), swap prefix (ms↔s, kPa↔Pa), drop unit |
| Modal / negation | shall ↔ should ↔ may; insert or remove "not" (shall → shall not) |
| Quantifier | all ↔ any, at least ↔ at most, every ↔ some |
| Tolerance | remove ±, change ±, change % ↔ absolute |
| Identity | duplicate ID, typo ID, dangling reference |
| Roles | remove allocation / DAL / hazard / implements role (from honesty.mjs) |
| Structure | rename, move, delete, unlink (from sweep.mjs) |

**Model:** flip port direction, remove connection, change multiplicity, change attribute value or unit.

**Tests:** delete assertion, weaken assertion (`==` → `>=`), change expected value, skip test, retag to the wrong requirement.

**State / env / input / process / docs:**
- stale index, stale baseline, dirty tree, corrupt cache
- TZ ≠ local, missing tool (clang), network off, expired licence / clock skew
- malformed YAML/JSON, BOM, empty or oversize file
- kill mid-run, concurrent runs
- README figure ≠ measured, dead link, stale command

### 1.2a Unit dictionary (`quality/units/units.yaml`)
The `quantity` engine, the unit operators and the oracles all read one checked-in dictionary, so no conversion table is hard-coded inside an operator. It replaces sweep.mjs `SWAP`.
- **Dimensions** are expressed as SI base-exponent vectors: length, mass, time, temperature, amount, current, luminous intensity, and the derived quantities area, volume, velocity, acceleration, force, pressure, energy, power, frequency, voltage, resistance, capacitance, charge, torque, density, flow rate, angle, data size, data rate, dimensionless (% / ppm / ratio), relative humidity.
- **Per unit:**
  - canonical symbol
  - aliases (`°C`, `℃`, `degC`, `deg C`, `celsius`)
  - dimension
  - `factor` + `offset`, because conversion is affine: °C/°F/K need an offset
  - `kind: absolute | delta`, because a 5 °C rise = 9 °F rise, but 5 °C ≠ 41 °F as a difference
  - allowed prefixes: SI (n µ m c k M G) and binary (Ki Mi Gi) for data, kept separate from k/M (kB ≠ KiB)
  - systems: SI, imperial/US, aviation (ft, kt, nmi, FL)
- **Ambiguity table:** a symbol that can mean several units (`m` = metre or minute, `C` = coulomb or Celsius, `t` = tonne, `gal` US or imperial, `psi`/`psig`/`psia`) is resolved by context rules, or else reported as `ambiguous-unit`, never guessed.
- **Source:** generated once from pinned UCUM and QUDT releases with a recorded version, then checked in. The run reads only the checked-in file (deterministic, works offline).
- **Operators it generates:**

  | Operator | Change | Expected |
  |---|---|---|
  | `UNIT-CONVERT-OK` | 2–8 °C → 35.6–46.4 °F, converted correctly | quiet (metamorphic) |
  | `UNIT-SWAP-NOCONVERT` | 2–8 °C → 2–8 °F | flag `inconsistent-unit` |
  | `UNIT-PREFIX` | ms → s, kPa → Pa | flag |
  | `UNIT-CROSS-DIM` | °C → kg | flag `dimension-mismatch` |
  | `UNIT-DELTA-ABS` | treat a delta as an absolute value | flag |
  | `UNIT-ALIAS` | °C → degC | quiet |
  | `UNIT-DROP` | remove the unit | flag `missing-unit` |

### 1.3 Test modes (how each mutation is judged)
| Mode | What | Expected |
|---|---|---|
| Single mutation | one operator, one site | every surface the oracle names reacts |
| Control twin | whitespace or identity edit at the same site | **no** surface reacts (catches harness bugs, the S-208 lesson) |
| Metamorphic pair | change both sides the same way (requirement 2–8 → 2–9 **and** code `> 8` → `> 9`) | quiet; changing only one side must flag. This is what makes the oracle work on unseen code. |
| Boundary sweep | value at, just inside and just outside the declared range | the view flags only the outside cases |
| Higher-order | two independent mutations in one commit | both reported, neither hides the other |
| Cross-view differential | one fact, all registered views | every view agrees (the 14-surface check, now drawn from the census) |
| Determinism | same seed twice, clean clone, network off | byte-identical `impact.json` |
| Seeded input fuzz | generated malformed inputs, fixed seed | no crash, a clear error |
| Product mutation testing | mutate **Sanad's own code** (Stryker for TS, mutmut for Python tools, Mull for C helpers) and run Sanad's test suite | mutation score per capability; surviving mutants become findings |
| Hold-out | operators are tuned on the fixture repos and scored on unseen repos (precedent: `gaps/holdout2`) | the reported detection rate is the hold-out one |

### 1.4 Surfaces and impact
Each surface is registered with its human location, so every finding can say where it was seen:
```yaml
- id: sanad.dtc-agreement
  product: Sanad
  view: "Software View › Design-to-Code Mapping"
  element: "Agreement column"
  tier: a            # a = headless twin/CLI, b = terminal, c = VS Code UI (screenshot)
  command: <CLI/report call that renders this view's data as JSON>
  extract: $.rows[*].agreement
  criticality: verdict   # verdict | evidence | echo
  claims: ['README: "continuously aligned"']
  reacts_to: [MM-QUANTITY-*, MM-CODE-ROR, MM-CODE-BOUNDARY, MM-MARKER-*]   # oracle
```
For each mutation the runner snapshots every surface before and after, normalises them (timestamps and paths stripped), and classifies each cell as one of:
- `detected`
- `blind` (the oracle expected a reaction and nothing changed)
- `silent-change` (output changed with no flag)
- `false-assurance` (a verdict surface still shows ok/pass where the oracle expects a flag)
- `false-alarm` (the control or metamorphic pair reacted)
- `crash`

The output is `runs/<date>/<repo>/impact.json` + `REPORT.md` + `junit.xml`. Exit 0/1/2 against `quality-expected.json`.

**Reuse:**
- Extract `APPLY`, `mutate`, `snapshot`, `normalise`, `FIG`/`SWAP`, `bump`, `codeEdit` and `eolSpace` from `sanad-e2e/consistency/sweep.mjs` into `quality/monkey/lib/`. sweep.mjs becomes a caller, so the 2026-11-29 baselines must still reproduce.
- Judging reuses `sanad-e2e/lib/suite.mjs` (`loadExpected`, `judge`, `exitCode`, `tally`, `junit`, `writeSuiteFiles`).
- Cloning uses `lib/source.mjs` (a throwaway clone at a pinned commit, never the user's clone).
- Commit identity is `harness <harness@example.invalid>` with hooks off; each mutation ends with `git reset --hard baseSha`.
- `quality-expected.json` keeps the `{id:{expect, why}}` "exceptions only" shape and adds a **structured** `finding: FND-nnnn`.

**Execution:**
- **PR fast tier:** diff-scoped, in CI.
- **Nightly full tier:** seeded, sorted, `--jobs N`, caffeinate.
- **Slow sweeps:** in a `run_long_checks.sh`-style script the user runs; check `build/long/` before asking.

**Rollout order:**
1. Sanad (port the consistency suite, then add the `code` engine on cold-chain C)
2. sanad-e2e
3. fms-demo(-plain) (`verify/check.mjs` as a surface)
4. sanad-showcase-coldchain
5. EPS
6. sanad-pea
7. ejadah-website
8. the doc repos (docs engine only)

---

## Pillar 2: Report

### 2.1 Finding = one cluster, one file `quality/findings/FND-nnnn.yaml`
```yaml
id: FND-0001
aliases: [S-205, USER-BOARD-91]        # board ids; run ids F-<run>-nnn
title: "Software View › Design-to-Code Mapping › Agreement: stays ok after a requirement range or code bound changes"   # generated
repo: ejadahailabs/Sanad
commit: f05f2aa1
class: bug                             # bug | spec-gap | question | harness  (set by triage rule)
severity: S1                           # set by the severity matrix
triage: {rule: TR-004, version: 3}     # which rule decided class and severity
capabilities: [cap/traceability, cap/software-design]
observed_in:                           # where it was (or should have been) seen
  - surface: sanad.dtc-agreement
    view: "Software View › Design-to-Code Mapping"
    element: "Agreement column"
    row: MRTM-SYS-017
    before: ok
    after: ok
    expected: partial|conflict
    symptom: false-assurance
    evidence: runs/2026-11-29/Sanad/cells/MRTM-SYS-017.json   # + screenshot for tier c
reacted_correctly: [sanad.req-text-echo, sanad.conflict-check]   # the views that did catch it
files: [{path: src/softwareView.ts, lines: "962-971", role: suspected-cause}]
scenario:
  given: "cold-chain pin 46c9b77; Design-to-Code Mapping shows Agreement ok for MRTM-SYS-017"
  when: "MM-QUANTITY-RANGE-SHIFT on MRTM-SYS-017 (2–8 °C → 2–9 °C)"
  then_expected: "Design-to-Code Mapping › Agreement = partial or conflict"
  then_actual: "Agreement = ok; only the requirement text echo changed"
instances: {count: 38, of: 38, operators: [MM-QUANTITY-RANGE-*, MM-QUANTITY-UNIT-*], list: runs/.../instances.json}
reproducibility:
  command: npx ejadah-monkey run --repo Sanad --operator MM-QUANTITY-RANGE-SHIFT --site MRTM-SYS-017 --seed 1
  fixture: {repo: sanad-showcase-coldchain, commit: 46c9b77}
  env: {node: 22, os: darwin, tz: UTC}
  determinism: "5/5"
claims_affected: ['README: "continuously aligned"']
heuristic: false
fingerprint: sha256(operator-family|surface|symptom|site-kind)
links: {issue: 4134, board: S-205, fix_pr: null, regression_test: null}
```
**No `status` field.** State is derived from pointers:
- no issue → new
- issue → reported
- `regression_test` → reproduced
- fix merged and the verify run green → verified
- fingerprint seen again after that → regressed

### 2.2 Triage by rule, not by hand
1. **Cluster:** every unexpected cell is grouped by fingerprint (operator family × surface × symptom × site kind). One finding is created per cluster, so 38 blind cells become one FND with `instances: 38/38`. A repeat run only adds instances and evidence.
2. **Classify:** `quality/triage/rules.yaml` is deterministic, versioned and first-match-wins:
   | Rule | Condition | Class · severity |
   |---|---|---|
   | TR-001 | control twin or metamorphic pair reacted | harness · S3 (or bug · S2 if the product itself is noisy) |
   | TR-002 | reruns differ | harness or flaky bug · S2 |
   | TR-003 | crash / timeout | bug · S2 |
   | TR-004 | `false-assurance` on a verdict surface | bug · S1 |
   | TR-005 | `blind` on a verdict surface that a README/sheet claim covers | bug · S1, fill `claims_affected` |
   | TR-006 | `silent-change` on a verdict surface | bug · S2 |
   | TR-007 | `blind` on a surface with no claim behind its oracle | spec-gap · S3 |
   | TR-008 | only echo surfaces changed | no finding |
   | TR-009 | surviving product mutant | test-gap · S3 (S2 for verdict code) |
   - Severity comes from the per-repo matrix `criticality × symptom` in `quality.yaml`.
3. **Auto-file:** rule-matched clusters go to a DRAFT issue and a board row without a person in the loop. Each run is capped at N new issues; the rest go into one digest issue.
4. **Human queue (exceptions only):** clusters no rule matched, clusters where two rules conflict, and any new S1. People review **rules and clusters, never cells**. A triage correction becomes a new or edited rule, and a rule change re-triages the registry and prints what moved.
5. **Triage is tested too:** the backfilled S-205..S-210 and the consistency triage file are the labelled set. The rules must reproduce the class the human gave each one, and that check runs in `quality check`.

### 2.3 Sync to issue and board
- **`issue.mjs`** creates or updates the issue idempotently, using a hidden `lc-key: FND-0001` (the `item_sync.py` pattern).
  - Sections: the existing `### What is missing`, `### Found by`, `### Evidence`, `### Done when`, plus `### Seen in` (view › element, before/after/expected) and `### Scenario`, `### Reproduce`, `### Files`.
  - Labels: `type/defect`, `cap/*`, `severity/S*`, `found-by/monkey`, and `owner-gate` when a decision is needed.
  - Posting to GitHub needs the user's go-ahead (asked once per repo, then standing). Owner threads are never touched unasked.
- **`board.mjs`** regenerates the Sanad S-nnn rows in `FINDINGS-ALL.md` and an estate `FINDINGS.md` with a section per repo.
  - Uses the existing 10-column layout `ID | Title | Runs | Capability | Fix class | Status | Description | Board ref | Issue | Issue Status`, gives the S-091+ section the explicit header it lacks, and puts "Seen in" at the start of Description.
  - The next free S-nnn / USER-BOARD-nn is allocated at write time, committed as `docs(board): register S-nnn`.
- A `finding.yml` issue form goes beside the managed `work-item.yml` (provisioned from control-center), so hand-reported issues carry the same fields, including "Seen in".
- **Folding in existing catalogues:**
  - `gaps/catalog.json` entries map to FND files: `file` → `files`, `defect_description` → scenario, `sanad_detection_rule` → `found_by`, CRITICAL/HIGH → S1/S2.
  - `disputes/catalog.json` stays separate; a CLASS_A verdict links to a FND id.
- **`quality check` in CI:** checks the schema, that each repro command runs, that issue/board match the YAML, that every surface is registered (census), and the triage labelled set.

---

## Pillar 3: Fix & Test
Each gate adds one pointer to the finding:
1. **Reproduce:** the scenario is frozen as a failing test in the target repo. That is either a `quality-expected.json` cell with `expect: fail, finding: FND-0001`, or a test tagged `@finding FND-0001`. Sets `regression_test`.
2. **Fix:** the fleet (`ejadah-control-center/organization/scripts/runner.py`) picks up issues labelled `found-by/monkey` + `agent-ok` and opens a **draft PR**. In the same PR it fixes the code (never the assertion), removes the known-gap entry and sets `fix_pr`. Anything labelled `owner-gate` (e.g. #4134) is not auto-fixed.
3. **Gate** (`quality-fix-gate.yml`). The PR must:
   - reference a FND id
   - pass the FND repro command
   - keep the control twin and metamorphic pair quiet
   - show no new unexpected cells in the diff-scoped fast tier, for every site in the cluster (all 38, not one)
   - give byte-identical results across two runs
   - and the gate fails if the PR edits the assertion and leaves the code alone.
4. **Merge:** human only.
5. **Verify:** the nightly run at the merge commit marks the finding verified. If the fingerprint comes back, the issue reopens with the new evidence (regression ledger).

**Scorecard** (`quality/scorecard.mjs`): per repo and per view it shows the detected / blind / false-assurance / false-alarm rates, the hold-out detection rate, monkey site coverage, product mutation score, and open findings by severity and age. A README may only quote numbers that come from it (claims gate, like `sanad_claims_auditor.py`).

---

## Testing the framework itself (tests first, written separately)
**Order:** the acceptance tests and their answer files come **before** each engine.
- An implementation PR is done when the tests pass.
- It may not edit the tests or the answers. `quality-fix-gate.yml` fails a PR that changes both `quality/testdata/**` and implementation files, and changes to answers need a human review.

**Who writes what:**
1. **Test-author agent** (separate, in its own worktree). It writes the acceptance suite from this plan and the schemas only, with no access to the implementation.
2. **Implementer agent.** It builds against those tests.
3. **Reviewer agent.** `/code-review` runs on each PR.
4. **Human.** Signs the answer files (`answers.json`) and merges.

Agents only *write* tests; the suite *runs* with no model (npm exit codes).

**Test layers (`quality/test/`, `npm test` in control-center):**

| Layer | What it proves | Example |
|---|---|---|
| Unit dictionary | conversions are correct | NIST SP 811 reference table: 1 in = 25.4 mm exactly, 0 °C = 273.15 K, 1 psi = 6894.757 Pa, 1 kt = 1852/3600 m/s; round-trip A→B→A within ε; every unit has a dimension; every ambiguous alias is in the ambiguity table; ΔT vs T |
| Operator golden | each operator makes exactly the intended edit | `if (t > 8)` + ROR(>→>=) → `if (t >= 8)`; one file per operator × language in `testdata/operators/` |
| Operator properties | operators are safe | the output still parses; apply + revert = byte-identical; the control twin leaves the syntax tree unchanged; a site is never mutated twice in a single-mutation run |
| Engine | sites are found deterministically | stable ordering and count on fixture files; a new function's sites appear with no configuration |
| Census | new views can't hide | an unregistered contributed view → fail |
| Known-answer corpus | the whole Detect pillar is right | `testdata/repos/<lang>-<n>/`: small repos (C, TS, Python, requirements MD, SysML) with **planted defects and clean twins**, plus `answers.json` (expected impact matrix, clusters, triage). Precedents: `gaps/specimens` + `gaps/twins` + `test_precision_twins.py` |
| Hold-out corpus | it isn't tuned to the test set | a second corpus the implementer never sees; its first blind run is recorded (as `gaps/holdout2/first-run.json`) |
| Triage | the rules are right | labelled set (S-205..S-210 + 2026-11-29 triage) → expected class and severity; a rule change prints its diff |
| Sync | report output is right and idempotent | golden issue body and board row; running twice creates no duplicate (stub GitHub, pattern `sanad-e2e/sheets/review/c/stub-github.mjs`); dry-run by default |
| Determinism | results don't drift | same seed twice → byte-identical; clean clone, network off |
| Meta-mutation | the framework's own tests have teeth | Stryker on `quality/monkey` and `quality/triage`; surviving mutants are findings against the framework |

## Plan ↔ commits traceability (so the implementation can be verified against the plan)
- **The plan is an artefact in Git.** This plan is copied to `ejadah-foundation/plans/PLAN-2026-11-30-quality-loop/plan.md`, together with a machine-readable `steps.yaml`. Every plan from now on uses the same form.
  ```yaml
  plan: PLAN-2026-11-30-quality-loop
  plan_version: <sha of plan.md at approval>   # plan edits create a new version, never silent rewrites
  steps:
    - id: P1.2
      title: Extract sweep.mjs lib into quality/monkey/lib
      repos: [ejadah-control-center, sanad-e2e]
      paths: [quality/monkey/lib/**]
      done_when: "reproduces 2026-11-29 results byte-identically twice"
      verify: "npm --prefix quality test -- --grep P1.2 && node quality/monkey/run.mjs --repo Sanad --replay 2026-11-29 --check"
      depends_on: [P0b.1]
  ```
- **Every commit and PR names its step** with Git trailers: `Plan: PLAN-2026-11-30-quality-loop`, `Plan-Step: P1.2`, `Plan-Version: <sha>`. Findings fixed by a step also carry `Finding: FND-nnnn`.
- **The ledger is derived, never hand-written.** `quality/plans/trace.mjs` scans `git log` trailers across all the repos and writes `plans/<id>/ledger.json`. For each step and repo the ledger holds:
  - base commit, head commit and commit range (`base..head`)
  - the PRs
  - files touched
  - the plan version each commit was made against
- **`plan verify <id>`** (deterministic, exit 0/1/2):
  1. Every step has at least one commit, or is explicitly marked `deferred` with a reason in `steps.yaml`.
  2. The step's `verify` command passes **at the step's head commit**, in a throwaway clone at that commit (the same mechanism as `lib/source.mjs`).
  3. Each step's commits touch only its declared `paths`. Out-of-scope files are reported.
  4. Orphans are reported: commits under plan-scoped paths with no `Plan-Step` trailer.
  5. Dependency order holds: no step's head precedes the head of a step it `depends_on`.
  6. Drift is reported: commits made against an old `Plan-Version` are listed with the plan diff since then.
  7. It writes `plans/<id>/VERIFY.md`, a table of step → range → PRs → verify result, which the board can link.
- **Enforcement:**
  - A `commit-msg` hook and a CI check (`quality-plan-gate.yml`) reject commits or PRs under plan-scoped paths that lack the trailers.
  - Merging a step's last PR adds a lightweight tag `plan/<id>/<step>`, which makes the range easy to find again.
  - Commits keep the Ejadah identity rule (`ejadahailabs` in the clones).
- **Tests (in the P0b suite):** a fixture repo with trailers, one orphan commit, one out-of-scope file and one step whose `verify` fails → `plan verify` reports exactly those three problems.

## Phases
| Phase | Deliverable | Done when |
|---|---|---|
| P0 Doctrine & schema | `Quality_Loop.md`; finding / surface / quality / triage-rule schemas; labels in `github-schema.yaml` | the 6 backfilled findings validate and carry `observed_in` with view names |
| P0a Plan registry | `plans/PLAN-2026-11-30-quality-loop/{plan.md,steps.yaml}`; `trace.mjs`, `plan verify`; commit-msg hook + `quality-plan-gate.yml` | the trace fixture reports exactly its 3 planted problems; every later commit carries the trailers |
| P0b Tests first + unit dictionary | test-author agent writes the acceptance suite, golden operator files, known-answer and hold-out corpora (red); `units.yaml` + its reference tests | the suite runs red for the right reasons; the unit tests are green; the human has signed `answers.json` |
| P1 Monkey core on Sanad | lib extracted from sweep.mjs; `quantity` + `spec` engines; surface registry + census for Sanad | reproduces the 2026-11-29 results byte-identically, twice; census lists every contributed view |
| P2 Code engine + test modes | tree-sitter `code` engine (C first on cold-chain), metamorphic pair, boundary sweep, control twins | ROR/boundary/negation mutants on cold-chain C produce an impact matrix; the metamorphic pairs are quiet |
| P3 Triage + report sync | clustering, `rules.yaml`, issue (dry-run first) and board generators, `quality check` | the rules reproduce the human labels on the backfill; the 2026-11-29 sweep collapses into a small number of clusters; issue bodies are reviewed in dry-run |
| P4 Fix gate | `quality-fix-gate.yml`, fleet hook, regression ledger | #4142 (Agreement ok when comparison impossible) goes repro → draft PR → gate → merge → verified |
| P5 Product mutation testing | Stryker on Sanad TS, mutmut on Python tools | mutation score per capability appears in the scorecard |
| P6 Estate rollout + nightly | `quality.yaml` + templates provisioned via `github-bootstrap.py`; nightly; estate `FINDINGS.md` | every repo has a census, ≥1 surface, control twins and a green fast tier |

## Critical files
- **New:**
  - `ejadah-foundation/engineering/Quality_Loop.md`
  - `ejadah-control-center/quality/**`
  - `ejadah-control-center/workflow-templates/quality-*.yml`
  - `<repo>/.ejadah/quality.yaml` and `quality-expected.json`
- **Modified:**
  - `ejadah-control-center/organization/github-schema.yaml` (labels `found-by/monkey`, `severity/S1-4`, `agent-ok`)
  - `github-bootstrap.py` (provisioning)
  - `scripts/runner.py`
  - `sanad-showcase-coldchain/FINDINGS-ALL.md` (rows become generated)
  - `sanad-e2e/consistency/sweep.mjs` (becomes a caller of the extracted lib)
- **Reused:**
  - `sanad-e2e/lib/{suite,source,run}.mjs`
  - `sanad-e2e/consistency/{sweep,cells,honesty,claims,reindex}.mjs`
  - `organization/scripts/item_sync.py`
  - `Sanad/.github/workflows/nightly.yml` (~l.108, find-or-create issue)
  - `Sanad/scripts/board.mjs`
  - `gaps/twins/expected.json` + `test_precision_twins.py` (precision-twin pattern)
  - `gaps/holdout2/` (hold-out pattern)

## Verification
1. **Planted defects:** seed a `>` → `>=` and a "shall" → "shall not" in a fixture. The impact matrix names the view › element, the triage rule fires, one cluster forms, and the dry-run issue shows "Seen in: Software View › Design-to-Code Mapping › Agreement column".
2. **Controls:** whitespace twins and metamorphic pairs produce zero findings on every repo.
3. **New-code test:** add a new C function with a range check and an `@implements` link, with no other change. The monkey finds and mutates its sites without any configuration.
4. **New-view test:** add a dummy contributed view to the Sanad fixture. `quality check` fails until the view is registered with an oracle.
5. **Determinism:** two runs with the same seed give byte-identical `impact.json`, also on a clean clone with the network off.
6. **Triage:** the rules reproduce the human classes for S-205..S-210 and the 2026-11-29 triage file.
7. **Full fix loop:** one finding passes every gate, and the gate rejects a PR that edits the assertion instead of the code.
8. **No model in the loop:** every step runs with plain npm or shell exit codes.

## Housekeeping before P1
- Board rows S-205..S-210 exist only on branch `docs/board-s205-s210` (PR #8). Backfill from there.
- `gaps/` and `disputes/` are only in the stale `docs/board-s205-consistency` worktree: read them only.
- `sanad-e2e` is not a git repo. Once the lib moves, the control-center copy is the versioned one.
- `REPOS.md` is missing `evals` and `sanad-e2e`.

## Not doing
- LLM-generated mutations or LLM triage
- auto-merge
- status fields
- posting to GitHub without the user's go-ahead
