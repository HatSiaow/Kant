---
description: "Task list for Data Product Ontology Harness implementation"
---

# Tasks: Data Product Ontology Harness

**Input**: Design documents from `/specs/001-ontology-harness/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Included. The constitution makes them mandatory rather than optional — "Tests
precede verification logic" and "the negative path is a first-class test" are quality gates,
not preferences. Test tasks therefore appear before their implementation tasks and are
expected to **fail first**.

**Organization**: Grouped by user story (US1–US4 from spec.md) so each is independently
implementable and testable.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different files, no incomplete dependencies)
- **[Story]**: US1–US4 for story phases; omitted for Setup, Foundational, and Polish

## Path Conventions

Single project, `src/` layout per plan.md. All paths are repository-relative.

## Constitution-driven ordering

Two rules shape the order below:

1. **The verifier and validators come before anything that feeds them** (Plan post-design
   check; Principle I). They need no model and no warehouse, so they are testable
   immediately against the SQLite fixture.
2. **`draft` and the live Snowflake adapter come last** (research R2b). All top-tier
   uncertainty — Copilot licensing, warehouse credentialing — is confined to the end, so an
   early blocker cannot strand verified work.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and the build-time structures that make later phases safe.

- [ ] T001 Create `pyproject.toml` with Python 3.12 requirement, `uv`-managed dependencies (pydantic v2, ruamel.yaml, jsonschema, pytest, pytest-cov, import-linter), the `kant` console script entry point, and optional extras `snowflake` / `copilot`
- [ ] T002 Create the `src/kant/` package skeleton (`__init__.py`, `__main__.py`, `cli/`, `core/`, `contracts/`, `platform/`, `model/`, `store/`, `stages/`, `index/`) and the `tests/` tree (`unit/`, `contract/`, `integration/`, `parity/`, `fixtures/`) per plan.md
- [ ] T003 [P] Write `.importlinter` contracts enforcing the privilege matrix: `kant.model` may not import `kant.store`; `kant.store` may not import `kant.model`; `kant.stages` may not import `kant.cli`; `kant.platform` may not import `kant.model`
- [ ] T004 [P] Configure pytest in `pyproject.toml` with markers `snowflake` and `copilot`, and add `tests/conftest.py` providing a repo-root fixture and a temp ontology directory
- [ ] T005 [P] Add `.gitignore` entries for `ontology/_index/`, `ontology/_proposals/`, `ontology/_probe/`, `.pytest_cache/`, `*.egg-info/`
- [ ] T006 [P] Add a CI workflow at `.github/workflows/ci.yml` running `uv sync`, `uv run pytest -q`, and `uv run lint-imports`, failing the build on any privilege-contract violation

**Checkpoint**: package imports, `pytest` collects zero tests cleanly, `lint-imports` passes.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared types, contracts, and the store/adapters every story depends on.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

### Contracts and core primitives

- [ ] T007 [P] Implement pydantic models mirroring `contracts/ontology-frontmatter.schema.json` in `src/kant/contracts/ontology.py`, including the `verification` enum and the evidence-required rule from `data-model.md` §Evidence
- [ ] T008 [P] Implement the proposal models mirroring `contracts/proposal.schema.json` in `src/kant/contracts/proposal.py` with `extra="forbid"` (research R2: SDK structured output uses aliases and extra keys must be rejected)
- [ ] T009 [P] Implement `src/kant/contracts/evidence.py` with an `Evidence` constructor that can only be built from an executed statement, plus a unit test proving hand-construction is not possible outside `stages/verify.py`
- [ ] T010 [P] Implement `src/kant/core/errors.py` with typed errors mapping to exit codes 0–4 per `contracts/cli.md`
- [ ] T011 [P] Implement `src/kant/core/slug.py` with a pure, version-pinned `to_slug()` and a `SLUG_VERSION` constant in `src/kant/core/identity.py`, per `data-model.md` §Identity model
- [ ] T012 [P] Implement `src/kant/core/lifecycle.py` encoding the state machine in `data-model.md` §State transitions — **no delete transition may exist** (Principle II); `stale` requires `last_known_good_at`; `grain_verification` is `attested`-only (Principle III)
- [ ] T013 [P] Unit tests in `tests/unit/test_lifecycle.py` proving every forbidden transition is rejected, including `verified → deleted`

### Store and adapters

- [ ] T014 [P] Implement `src/kant/store/layout.py` deriving storage paths from business identity per `data-model.md` §Repository layout, with the `_proposals/`, `_quarantine/`, and `_index/` trees excluded from consumer reads
- [ ] T015 [P] Implement `src/kant/platform/base.py` as the `PlatformAdapter` protocol from `contracts/adapter.md`, deliberately exposing **no write method** (Constitution C1)
- [ ] T016 [P] Implement `src/kant/platform/sqlite_fixture.py` — a real-SQL adapter over SQLite supporting `list_relations`, `describe_relation`, `execute_readonly`, `truncated`, and honest `None` vs `[]` for unavailable metadata
- [ ] T017 Create SQLite fixtures in `tests/fixtures/schema.sql` and `tests/fixtures/seed.py` with a sales/party schema: `fact_sales(customer_sk,…)`, `dim_customer(customer_sk, party_id)`, `dim_party(party_id,…)`, including a deliberately broken-join variant used by negative tests
- [ ] T018 [P] Contract tests in `tests/contract/test_schemas.py` validating every fixture ontology file against `contracts/ontology-frontmatter.schema.json` and every fixture proposal against `contracts/proposal.schema.json`
- [ ] T019 [P] Implement `src/kant/index/build.py` producing the derived index from `data-model.md` §Index with a tree content hash, and unit tests proving a stale index is detected rather than trusted

**Checkpoint**: adapters and contracts work against SQLite; no user story started yet.

---

## Phase 3: User Story 1 — Capture and verify a key resolution (Priority: P1) 🎯 MVP

**Goal**: A product owner can capture a resolution path from a surrogate key to a party
identifier, have it proven against live data, and have a consumer look it up — with correct
refusals.

**Independent Test**: Run `kant verify` on the SQLite fixture and confirm the path is
`verified` with per-hop evidence; break the join and confirm it demotes to `stale` **without
being deleted** and exits 3; then `kant resolve` returns the path in under 2s with identical
output on repeat.

### Tests for User Story 1

> Write these FIRST and confirm they fail before implementing.

- [ ] T020 [P] [US1] Unit tests for the verifier in `tests/unit/test_verify.py` covering join-probe success, probe failure, timeout, and access-denied — asserting that access-denied yields **not verified** (Principle I)
- [ ] T021 [P] [US1] Integration test in `tests/integration/test_resolution_path.py` for the full capture→verify→render→resolve journey against the SQLite fixture (quickstart Scenario 1)
- [ ] T022 [P] [US1] Negative integration tests in `tests/integration/test_verify_demotion.py` proving a broken join produces `stale` + `last_known_good_at`, exit 3, and **no file deletion** (quickstart Scenario 1 negative check, SC-010)
- [ ] T023 [P] [US1] Contract tests in `tests/contract/test_cli_contract.py` asserting the JSON output envelope shape, `deferred[]`/`unreadable[]` presence, and exit codes per `contracts/cli.md`

### Implementation for User Story 1

- [ ] T024 [US1] Implement `src/kant/stages/verify.py` — the only component permitted to set `verified`; no model calls; wires join probes, metric execution, and source resolution to `Evidence` per `data-model.md` §Evidence
- [ ] T025 [US1] Implement `src/kant/stages/probe.py` profiling relations with SQL only (distinct ratio, null rate, date-format validation by `strptime` against samples), per `contracts/adapter.md` and `data-model.md` §Attribute
- [ ] T026 [US1] Implement `src/kant/cli/commands/probe.py` and `src/kant/cli/commands/verify.py` with `--json` and the envelope from `contracts/cli.md`
- [ ] T027 [US1] Implement `src/kant/store/render.py` producing deterministic output (fixed key order, LF, sorted collections, pinned `SLUG_VERSION`) and validating each file against the front-matter schema before any write; a validation failure aborts the whole render
- [ ] T028 [US1] Implement `src/kant/cli/commands/render.py` with `--check` (dry-run diff, no writes) and `--index`
- [ ] T029 [US1] Implement `src/kant/cli/commands/resolve.py` as a pure graph walk over rendered edges — no model, no writes — with ambiguity, stale-hop, unpublished-foundation, and no-path refusals per `contracts/cli.md` §kant resolve
- [ ] T030 [US1] Implement the resolution-path guard in `src/kant/core/lifecycle.py`: a path's verification is the **minimum** of its hops', so one stale hop makes the path stale (FR-012)
- [ ] T031 [US1] Wire `src/kant/cli/main.py` argparse dispatch for `probe`, `verify`, `render`, `resolve`, with exit-code mapping from `src/kant/core/errors.py`
- [ ] T032 [US1] Implement the `file` ModelClient in `src/kant/model/file.py` so proposals can be hand-authored and the whole story runs with **zero model dependencies** (research R2c)
- [ ] T033 [US1] Add `ontology/governance/open-questions.md` writing and `stage`/`probe` warnings into `open_questions[]` in the envelope (FR-021)

**Checkpoint**: US1 fully functional and independently testable. **MVP reached.**

---

## Phase 4: User Story 2 — Inventory and relationships (Priority: P2)

**Goal**: One view of every data product with its contents, publication state, and
dependencies.

**Independent Test**: With ontologies for two products where one consumes the other, run
`kant inventory --deps` and confirm both appear, direction is correct in both views, and a
product with no ontology appears as `uncaptured` rather than absent.

### Tests for User Story 2

- [ ] T034 [P] [US2] Integration test in `tests/integration/test_inventory.py` for both-direction visibility and the `uncaptured` case (FR-013 scenario 3, SC-004)
- [ ] T035 [P] [US2] Unit tests for ownership derivation in `tests/unit/test_ownership.py`, including a relation matching no naming convention landing in `_quarantine/` rather than being skipped (FR-005, Principle IV)

### Implementation for User Story 2

- [ ] T036 [P] [US2] Implement `src/kant/store/read.py` loading the ontology tree, ignoring `_proposals/` and `_index/`
- [ ] T037 [P] [US2] Implement ownership derivation from `ontology/governance/product-naming.yaml` in `src/kant/core/identity.py`, routing non-conforming relations to `_quarantine/` with a reason
- [ ] T038 [US2] Implement `src/kant/cli/commands/inventory.py` reporting owner, contents, `published`, `depends_on`, and `inconsistencies[]`, per `contracts/cli.md`
- [ ] T039 [US2] Implement dependency validation: a `depends_on` target must exist and be published for `satisfied: true`; cycles are a validation error (FR-017, `data-model.md` §Dependency)

**Checkpoint**: US1 and US2 both work independently.

---

## Phase 5: User Story 3 — Build on a published foundation (Priority: P3)

**Goal**: A second product consumes a published foundation's verified assets, and cannot
consume unpublished drafts.

**Independent Test**: Publish product A, declare product B depends on it, and confirm B
resolves a key through A's published paths while being refused through an unpublished
product C.

### Tests for User Story 3

- [ ] T040 [P] [US3] Integration test in `tests/integration/test_publication_gate.py` covering publish→consume, refusal for unpublished, and dependant flagging on unpublish (FR-015, FR-016, US3 scenarios 1–4)

### Implementation for User Story 3

- [ ] T041 [US3] Implement publish/unpublish state changes in `src/kant/store/render.py` recording `published`, `published_by`, `published_at` (`data-model.md` §DataProduct), requiring a named owner
- [ ] T042 [US3] Enforce the publication gate in `src/kant/cli/commands/resolve.py`: any hop traversing an unpublished product is refused with exit 2 and an explicit reason (FR-016)
- [ ] T043 [US3] Implement dependant notification on unpublish in `src/kant/store/read.py` — every consuming product reported as needing attention, with its captured paths preserved not invalidated
- [ ] T044 [US3] Implement `src/kant/cli/commands/accept.py` — the owner's decision point moving a proposal out of `_proposals/`; rejection is recorded as an open question, not a failed assertion

**Checkpoint**: US1–US3 independently functional; the foundation re-use promise is real.

---

## Phase 6: User Story 4 — Keep semantics from degrading (Priority: P4)

**Goal**: The owner learns which captured assertions are no longer true, without anything
being deleted.

**Independent Test**: Verify a set of assertions, mutate the fixture schema, run `kant audit
--budget 10`, and confirm affected assertions report `now_stale` with `deferred[]` populated
and exit 3 — and that no file was removed.

### Tests for User Story 4

- [ ] T045 [P] [US4] Integration test in `tests/integration/test_audit.py` for clean audit (exit 0), stale detection, budget defeat reporting (exit 3), and zero deletions (SC-005, SC-010)
- [ ] T046 [P] [US4] Unit tests for incremental selection in `tests/unit/test_audit_selection.py` proving only changed-or-aged assertions are re-proved and that deferrals are always reported (FR-031, Principle IV)

### Implementation for User Story 4

- [ ] T047 [US4] Implement `src/kant/stages/audit.py` — deterministic, incremental, no model — reusing `stages/verify.py` proofs and never deleting
- [ ] T048 [US4] Implement `src/kant/cli/commands/audit.py` with `--max-age-days` and `--budget`, emitting mandatory `deferred[]` and exit 3 when anything was skipped
- [ ] T049 [US4] Implement demotion-with-history in `src/kant/store/render.py`: on re-verification failure, write `stale` + `last_known_good_at` while retaining prior evidence rather than overwriting it (Principle II)

**Checkpoint**: All four user stories work independently.

---

## Phase 7: Drafting stage and live platform (deferred risk)

**Purpose**: The two components carrying the majority of unresolved external risk, isolated
to the end by design (research R2b, R3).

- [ ] T050 [P] Implement `src/kant/model/base.py` `ModelClient` protocol and `src/kant/model/byok.py` for any OpenAI-compatible endpoint — a Copilot-independent path
- [ ] T051 [US1] Implement `src/kant/stages/draft.py` emitting proposals validated against `contracts/proposal.schema.json`, unable to call SQL or write the repo
- [ ] T052 [US1] Implement `src/kant/model/copilot.py` using `microsoft-copilot-sdk==2.0.9` with `mode="empty"`, an explicit `available_tools` allowlist, **spawned** transport, and structured output via the proposal pydantic model (research R2)
- [ ] T053 [US1] Add a test in `tests/unit/test_model_boundary.py` asserting `kant.model` cannot import `kant.store` and that `draft` leaves `ontology/` untouched (quickstart Scenario 7, Constitution C6)
- [ ] T054 [P] Implement `src/kant/platform/snowsql.py` shelling out to `snow sql`, mapping driver errors to typed errors and never logging credentials
- [ ] T055 [P] Implement `src/kant/platform/snowflake.py` via `snowflake-connector-python` behind the optional extra
- [ ] T056 [P] Parity tests in `tests/parity/` asserting both real adapters satisfy the same protocol contract per `contracts/adapter.md` §Parity contract

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T057 [P] Implement `src/kant/store/export.py` and `src/kant/cli/commands/export.py` with `bundle` and `ossie` targets, refusing (exit 2) any format that cannot carry `verified` vs `attested` losslessly (FR-034, Principle III)
- [ ] T058 [P] Add round-trip test `tests/integration/test_export.py` proving the trust distinction survives export and re-import (SC-012)
- [ ] T059 [P] Write `docs/repository-conventions.md` documenting the ontology tree, the `_proposals/` quarantine, and the front-matter lifecycle for a human reader
- [ ] T060 [P] Add `ontology/governance/vocabulary.yaml` and a controlled-vocabulary check preventing ad-hoc noun invention
- [ ] T061 Verify every human-readable output in `src/kant/cli/main.py` renders from the same JSON envelope (Constitution C7) and add `tests/unit/test_output_envelope.py` asserting no alternate formatting path exists
- [ ] T062 Run the full `quickstart.md` validation, all eight scenarios including their negative checks, recording results in `docs/validation-log.md`
- [ ] T063 Performance check: confirm `kant resolve` answers in under 2 seconds at fixture scale and document the measured index behaviour for the 2,000-relation seam in `docs/scale-notes.md` (SC-003, SC-011)
- [ ] T064 [P] Update `README.md` with install, quickstart, and the privilege-matrix explanation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies
- **Foundational (Phase 2)**: depends on Setup — **blocks all user stories**
- **US1 (Phase 3)**: depends on Foundational. No dependency on US2–US4
- **US2 (Phase 4)**: depends on Foundational. Can run parallel to US1 (different files)
- **US3 (Phase 5)**: depends on Foundational; consumes US1's resolve and US2's dependency model
- **US4 (Phase 6)**: depends on US1's verifier (reuses its proofs)
- **Drafting/live platform (Phase 7)**: depends on US1; deliberately last
- **Polish (Phase 8)**: depends on the stories it touches

### Within Each Story

Tests fail first → contracts/models → services → CLI wiring → integration.

### Parallel Opportunities

- T003–T006 (build config) all parallel
- T007–T013 (contracts and core primitives) all parallel — different files
- T014–T016, T018–T019 (adapters, contract tests, index) parallel; T017 depends on T016
- US1: T020–T023 (four test files) parallel; T024–T026 and T027–T029 form two independent chains
- US2: T034–T035 parallel; T036–T037 parallel
- Phase 7: T050, T054–T056 parallel; T051 depends on T050; T052 depends on T051

### Named cross-task dependencies

- T024 (verify) must precede T045–T049 (audit reuses its proofs)
- T027 (render) must precede T028, T041, T049
- T029 (resolve) must precede T042 (publication gate)
- T037 (ownership) must precede T038 (inventory)
- T032 (`file` ModelClient) must precede any end-to-end run, since it removes the model dependency

---

## Parallel Example: User Story 1

```bash
# All four US1 test files are independent — launch together:
Task: "Unit tests for verifier in tests/unit/test_verify.py"                    # T020
Task: "Integration test for resolution path in tests/integration/test_resolution_path.py"  # T021
Task: "Negative demotion tests in tests/integration/test_verify_demotion.py"    # T022
Task: "CLI contract tests in tests/contract/test_cli_contract.py"               # T023

# Then two independent implementation chains:
#   chain A: verify (T024) → probe (T025) → CLI (T026)
#   chain B: render (T027) → render CLI (T028) → resolve (T029)
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phase 1 Setup
2. Phase 2 Foundational — **blocks everything**
3. Phase 3 US1
4. **STOP and validate**: run quickstart Scenario 1 including the demotion negative check
5. This is a complete, useful product: capture → prove → render → resolve

### Incremental delivery

1. Setup + Foundational → foundation
2. US1 → the load-bearing capability (MVP)
3. US2 → the inventory view
4. US3 → cross-product reuse
5. US4 → durability
6. Phase 7 → drafting convenience only; the tool is already complete without it

### The ordering decision worth restating

`draft` (T051–T052) and the live adapters (T054–T055) are in Phase 7, not earlier, because
they carry **all** the unresolved external risk: Copilot licensing and warehouse
credentialing (research R2b). Everything before them runs against SQLite with no model and
no warehouse. If either risk proves blocking, the team has a working, testable harness rather
than a stalled project.

---

## Notes

- `[P]` = different files, no incomplete dependencies
- Every test in US1–US4 is paired with a **negative** assertion, per the constitution's "the
  negative path is a first-class test" gate
- Constrained fields cite `data-model.md` inline rather than restating constraints
- Commit after each task or logical group; validate at each checkpoint
- Avoid: cross-story file conflicts, tasks with no file path, implementation before its test
