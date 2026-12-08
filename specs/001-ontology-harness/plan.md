# Implementation Plan: Data Product Ontology Harness

**Branch**: `001-ontology-harness` | **Date**: 2026-02-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-ontology-harness/spec.md`

## Summary

Build `kant`, a Python CLI harness that captures, verifies, and maintains a semantic
ontology over an organisation's data products. The ontology is stored as version-controlled
text in a git repository; the harness proves assertions by executing SQL against the
platform, never by trusting a model.

The core architectural idea is **four stages with disjoint privileges**, enforced by
separate process invocations rather than by convention:

1. `probe` — deterministic, read-only against the platform. Discovers relations and
   profiles columns. No model.
2. `draft` — model-bearing, **cannot** execute SQL and **cannot** write the repository.
   Emits validated proposals only.
3. `verify` — deterministic, read-only against the platform, **only** component permitted
   to set `verified`. No model.
4. `render` — deterministic, owns all writes to the repository. No model, no platform
   access.

This is the direct implementation of Constitution Principle VII: the component that can
call a model is never the component that can write trusted storage, and the component that
can write trusted storage is never the component that can reach the platform for writes.

## Technical Context

**Language/Version**: Python 3.12 — chosen for the rich Postgres/ODBC ecosystem the
Snowflake adapter needs, mature YAML/JSON-Schema tooling, and first-class `argparse`
sub-command support. `uv` is available (0.13.1) for environment and dependency management.

**Primary Dependencies**:
- CLI: standard-library `argparse` (no argument-parsing framework — the surface is small
  and stable, and a dependency-free CLI keeps the tool runnable in a constrained agent
  environment)
- Contracts: `pydantic` v2 for proposal/data models and validation; `jsonschema` for
  validating front-matter against published schemas
- Text format: `ruamel.yaml` (round-trip preserving) for front-matter, so a human edit and
  a machine write do not fight over formatting
- Platform: Snowflake connector via the optional `snowflake-connector-python` extra;
  `snow sql`/Snowflake CLI used as an alternative adapter backend where the enterprise
  already standardises on it
- Agent: Microsoft Copilot SDK (`microsoft-copilot-sdk`, PyPI, pin `==2.0.9`) for the
  `draft` stage only, behind an internal `ModelClient` protocol. **Hosted via spawned
  transport, not the v2 in-process FFI default**, because in-process hosting provides
  neither crash isolation nor a sandbox (research R2). Session configured `mode="empty"`
  with an explicit `available_tools` allowlist, which the SDK enforces by raising if omitted.
- Model boundary has three `ModelClient` implementations — `copilot`, `byok`, and `file` —
  so the harness runs end to end with zero model dependencies (research R2c)
- Interchange: Apache Ossie YAML as the **primary export** target, via
  `apache/ossie-converters` where useful. Ossie is a projection, not the store of record
  (research R3)
- Testing: `pytest`, `pytest-cov`, `import-linter` (enforces the privilege matrix at build
  time — research R9)

**Storage**: Version-controlled text in a git repository (the store of record). Front-matter
in YAML, bodies in Markdown, SQL kept verbatim. No database is required to read the
ontology. An optional derived index (built artifact, gitignored) accelerates lookup at the
scale seam.

**Testing**: `pytest` — unit tests for the verifier and validators, contract tests against
the published JSON Schemas, and integration tests against a local SQLite-backed adapter and
a recorded platform test double. A `snowflake`-marked suite runs only when credentials are
present.

**Target Platform**: Linux/macOS terminal; any environment where a coding agent or a person
can invoke a CLI. Runs on WSL2, containers, and CI.

**Project Type**: Single-project CLI application, structured as an internal library
(`kant/`) with the CLI as a thin front-end over it.

**Performance Goals**: Ontology lookup (FR-010) under 2 seconds at the ~2,000-relation
design target (SC-003); a single assertion proof typically under a few seconds; an
incremental audit over an unchanged ontology in the order of seconds.

**Constraints**: Deterministic output — the same ontology and inputs must produce
byte-identical renders (supports idempotence and clean diffs). Read-only against source
systems. Trust level (verified vs attested) must survive every serialisation. No
credentials in the repository.

**Scale/Scope**: ~2,000 relations across tens of data products at the design target, with
an explicit seam to 20,000. Single-digit concurrent users. Two platform adapters
anticipate: Snowflake (first) and one other.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| # | Principle | Gate | Status |
|---|---|---|---|
| I | Verification Before Trust | A deterministic component that does not call a model is the **only** writer of `verified`. No model-bearing stage can execute a proof. | **PASS** — `verify` stage (no model, no repo write) is the sole producer of `verified`; see Privilege Matrix |
| II | Never Delete Knowledge | No code path deletes an assertion. Failure transitions to `stale`. | **PASS** — lifecycle has no delete transition; retirement is an explicit human command that archives rather than removes |
| III | Attested Is Not Verified | Distinct `verified` and `attested` states, preserved through serialisation and export. | **PASS** — two distinct lifecycle fields in the data model; export schema carries both; contract test asserts round-trip |
| IV | No Silent Omission | Partial results, deferrals, and unreachable relations are first-class output. | **PASS** — every command emits a machine-readable `deferred`/`unreadable` section; exit codes distinguish clean/partial/failed |
| V | The Owner Decides | Proposals await owner decision; provenance recorded; diffs reviewable. | **PASS** — `draft` writes proposals to a `.proposals/` area never read by consumers; a proposal requires an explicit `accept` before it becomes a candidate for verification |
| VI | Vendor-Neutral, Organisation-Owned | Canonical form vendor-neutral; platform specifics behind an adapter. | **PASS** — canonical form is project-owned front-matter + Markdown; all platform access behind `PlatformAdapter` |
| VII | Agentic and AI-Native | Every operation a non-interactive command with machine-readable output; generated content untrusted at the boundary; model and write privileges separated. | **PASS** — all seven subcommands are non-interactive with `--json`; `draft` cannot write the repo or run SQL; `render` calls no model |
| C1 | Read-only against sources | No source modification. | **PASS** — adapter exposes `execute_readonly` only; no write method exists in the interface |
| C2 | No proof, no claim | Anything unproven is presented as unproven. | **PASS** — default presentation of a candidate is `proposed`; unproven assets are never surfaced by `resolve` |
| C3 | Deterministic lookup | Lookup calls no model. | **PASS** — `resolve` is a pure graph walk over rendered edges |
| C4 | Scale seam | Nothing fails by construction at 10×. | **PASS** — index-based lookup and incremental audit designed in; see research decision R7 |
| C5 | Credentials never in repository | No secrets committed. | **PASS** — credentials exclusively from environment/agent config; `.gitignore` already excludes them |
| C6 | Agent proposes, code commits | Model-bearing stage cannot persist. | **PASS** — enforced structurally: `draft` has no repository write capability |
| C7 | Machine first, human legible | Both forms from one source. | **PASS** — human output renders from the same JSON payload; single source of truth |

**Result: PASS. No violations, so no Complexity Tracking entries are required.**

### Privilege Matrix (the mechanism that makes the gates structural)

| Stage | Calls model | Reads platform | Writes repository | May set `verified` |
|---|---|---|---|---|
| `probe`   | no  | yes (read-only) | no  | no |
| `draft`   | **yes** | no  | no  | no |
| `verify`  | no  | yes (read-only) | no  | **yes** |
| `render`  | no  | no  | **yes** | no |
| `resolve` | no  | no  | no  | no |
| `audit`   | no  | yes (read-only) | no  | no (emits demotion proposals) |
| `export`  | no  | no  | yes (export target) | no |

No row has both "calls model" and "writes repository". No row has both "calls model" and
"sets verified". This is Principle VII enforced by construction rather than by review.

## Project Structure

### Documentation (this feature)

```text
specs/001-ontology-harness/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── cli.md
│   ├── ontology-frontmatter.schema.json
│   ├── proposal.schema.json
│   └── adapter.md
└── tasks.md             # Phase 2 output (/speckit-tasks — not created here)
```

### Source Code (repository root)

```text
pyproject.toml
.importlinter                  # the privilege matrix, enforced as a build rule
README.md

src/kant/
├── __init__.py
├── __main__.py              # `python -m kant`
├── cli/
│   ├── __init__.py
│   ├── main.py              # argparse dispatch, exit codes 0-4
│   └── commands/            # one module per subcommand
│       ├── probe.py
│       ├── draft.py
│       ├── accept.py
│       ├── verify.py
│       ├── render.py
│       ├── resolve.py
│       ├── audit.py
│       ├── inventory.py
│       └── export.py
├── core/
│   ├── identity.py          # business identity → storage slug (pure, version-pinned)
│   ├── lifecycle.py         # verified / attested / stale / retired transitions
│   ├── privileges.py        # stage capability declarations (the matrix)
│   ├── slug.py
│   └── errors.py            # typed errors carrying the right exit code
├── contracts/               # pydantic models mirroring the JSON Schemas
│   ├── ontology.py
│   ├── proposal.py
│   └── evidence.py          # Evidence is constructible only inside stages/verify
├── platform/                # THE PLATFORM BOUNDARY — only place platform names appear
│   ├── base.py              # PlatformAdapter protocol (read-only by construction)
│   ├── snowflake.py
│   ├── snowsql.py           # backend that shells out to `snow sql`
│   └── sqlite_fixture.py    # real-SQL test double
├── model/                   # THE MODEL BOUNDARY — only place the SDK is named
│   ├── base.py              # ModelClient protocol
│   ├── copilot.py           # mode=empty, explicit allowlist, spawned transport
│   ├── byok.py              # OpenAI-compatible endpoint, no Copilot dependency
│   └── file.py              # reads hand-authored proposals — zero model dependency
├── store/                   # repository read/write, deterministic rendering
│   ├── layout.py            # path derivation from identity
│   ├── read.py
│   ├── render.py
│   └── export.py
├── stages/
│   ├── probe.py
│   ├── draft.py
│   ├── verify.py
│   └── audit.py
└── index/
    └── build.py             # derived, gitignored lookup index (the scale seam)

tests/
├── unit/                    # no I/O; verifier logic, lifecycle, identity, slugs
├── contract/                # fixtures validated against published JSON Schemas
├── integration/             # real SQL against sqlite_fixture adapter
├── parity/                  # both adapters satisfy the same protocol contract
└── fixtures/
```

**Structure Decision**: Single project, `src/` layout with the CLI as a thin dispatcher
over a testable core library. The `platform/`, `model/`, and `store/` packages are the
three boundaries Principles VI and VII require, and `.importlinter` turns the privilege
matrix into a build-time rule — `stages/` cannot import `model/` or `store/`, `model/`
cannot import `store/`, and `platform/` exposes no write method. A violation fails CI
rather than requiring a reviewer to notice (research R9).

## Post-Design Constitution Re-check

*Re-evaluated after Phase 1 (data model, contracts, quickstart). Phase 0 research changed
two inputs materially: the Copilot SDK was renamed and re-architected at v2, and Apache
Ossie was confirmed real but lacking any trust or lineage vocabulary.*

| # | Principle | Post-design verdict |
|---|---|---|
| I | Verification Before Trust | **PASS — strengthened.** `contracts/ontology-frontmatter.schema.json` makes `evidence` + `verified_at` *schema-required* whenever `verification: verified`. The verifier cannot emit a verified file without evidence, because the renderer's validation would reject it. |
| II | Never Delete Knowledge | **PASS — strengthened.** The lifecycle in `data-model.md` contains **no delete transition at all**. `stale` requires `last_known_good_at`. Archive-only retirement. |
| III | Attested Is Not Verified | **PASS — strengthened, and now defends against Ossie.** Research R3 found Ossie has *zero* vocabulary for trust, and its homepage's "Verified Semantics" means compliance tests, not a per-assertion state. So Ossie cannot be canonical; the `export` contract refuses any target that cannot carry both states. `grain_verification` is schema-constrained to `attested` only — grain is structurally incapable of claiming proof. |
| IV | No Silent Omission | **PASS.** Exit code 3 for partial, `deferred[]`/`unreadable[]` mandatory in the output envelope, `truncated: true` in `ReadResult` must be surfaced, and `probe` cannot skip a non-conforming relation. |
| V | The Owner Decides | **PASS.** Proposals land in `_proposals/`, which `resolve`/`export`/`_index.md` ignore entirely; `kant accept` is the sole gate; rejection is recorded as an open question, not a failed assertion. |
| VI | Vendor-Neutral, Organisation-Owned | **PASS.** `contracts/adapter.md` has no write vocabulary. Identity is business-derived; physical relation names appear only in `sourceMapping`. Ossie + `bundle` exports both available. |
| VII | Agentic and AI-Native | **PASS — the privilege matrix is the mechanism.** Seven subcommands, all `--json`, uniform exit codes. `.importlinter` makes forbidden imports a build failure. `model/` has three implementations, one of which (`file`) needs no model at all. |
| C1–C7 | Additional constraints | **PASS.** C6 enforced by `model/` → `store/` import being forbidden; C7 satisfied by the single output envelope that both human and JSON renderers consume. |

**New risks surfaced during design, and how the plan answers them**

1. **Ossie is pre-1.0 (`0.3.0.dev0`, no ASF releases) with relationships and grain still in
   open roadmap discussion.** Making it the store of record would put our most critical
   entities at risk of a breaking change. *Answer: Ossie is a projection, not the canonical
   form (R3). Pinned version recorded in the export.*
2. **The Copilot SDK's v2 default hosting terminates the host process on a runtime panic.**
   *Answer: spawned transport is mandated in the plan, not left to operator choice.*
3. **The SDK's structured-output keyword subset is only partly documented and
   provider-dependent.** *Answer: proposals are re-validated against `proposal.schema.json`
   on receipt regardless of what the SDK accepted — the SDK's validation is not trusted.*
4. **Copilot licensing/cost terms for automated use are unresolved (R2b).** *Answer: the
   `file` ModelClient means the entire verified path runs with no model. The risk is
   contained to one stage.*

**Result: PASS. No violations. Complexity Tracking remains empty.**

## Complexity Tracking

No constitution violations. Table intentionally empty.

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| — | — | — |
