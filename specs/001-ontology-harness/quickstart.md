# Quickstart: validating the harness end to end

**Feature**: 001-ontology-harness

This is a **validation guide**, not implementation documentation. It defines the runnable
scenarios that prove the feature works. Implementation detail belongs in `tasks.md`.

## Prerequisites

- Python 3.12 and `uv` (`uv --version` → 0.13+)
- A git repository to hold the ontology (this repository works)
- For the Snowflake scenarios: a connection already configured for `snow sql`, or
  `SNOWFLAKE_*` environment variables. **Not needed for the SQLite scenarios.**
- For the `draft` scenario only: Microsoft Copilot SDK credentials

Every scenario except the last runs with **no model and no warehouse**, against the
SQLite fixture adapter. This is deliberate: the harness must be provable without buying
anything (see research R2b).

## Setup

```bash
uv sync --all-extras
uv run pytest -q                        # unit + contract + integration + parity
uv run lint-imports                     # the privilege matrix must hold
```

Expected: all tests pass, and `lint-imports` reports the privilege contracts as kept. A
privilege violation here means the architecture is already broken — stop and fix before
proceeding.

## Scenario 1 — Capture and verify a key resolution (P1, SC-001, SC-002)

Proves the load-bearing capability: surrogate key → party identifier, with proof.

```bash
# 1. Discover what exists. Deterministic, no model.
uv run kant probe --product dp-fin-sales --profile --json | jq '.results | length'

# 2. Draft candidate hops. Model-bearing; writes only to _proposals/.
uv run kant draft --product dp-fin-sales \
  --intent "resolve party identifier from fact_sales.customer_sk" \
  --from fact_sales.customer_sk --to party.party_id --json

# 3. The owner decides. Nothing is consumable before this.
uv run kant accept --proposal <id> --json

# 4. Proof. The only step that can produce 'verified'.
uv run kant verify --product dp-fin-sales --json | jq '.results[] | {id, verification}'

# 5. Write the ontology.
uv run kant render --product dp-fin-sales --json
```

**Expected outcomes**

| Check | Expected |
|---|---|
| `verify` output | the resolution path reports `verification: "verified"` with per-hop `evidence[].sql` |
| `git status` after render | only files under `ontology/` changed; `_proposals/` clean or gitignored |
| `verify` evidence | each hop carries the exact `SELECT 1 … LIMIT 1` that ran and its `executed_at` |

**Negative check — prove the proof works.** Break the join in the fixture (point the FK at a
column with disjoint values), re-run `kant verify`:

- The path MUST become `verification: "stale"`, **not** deleted.
- `last_known_good_at` MUST be preserved.
- The command MUST exit 3 (partial), not 0.

This single check is the highest-value test in the suite: it is the only one that
distinguishes a verifier from a rubber stamp (Constitution I and II).

## Scenario 2 — Resolve a key as a consumer (SC-003)

The query the whole feature exists to answer.

```bash
time uv run kant resolve \
  --from fact_sales.customer_sk --to party.party_id --json
```

**Expected**: under 2 seconds; a path with each hop's `verification` and `verified_at`;
identical output on a second run (no model is involved, so this must be exact).

**Negative checks**, each with its specified refusal:

| Fixture state | Expected |
|---|---|
| path has one stale hop | exit 3, offending hop named |
| two candidate paths exist | exit 3, both reported as ambiguous — never one silently chosen |
| target product unpublished | exit 2, reason "foundation unpublished" |
| no path exists | exit 2, refusal with reason |

## Scenario 3 — Inventory and cross-product dependency (P2, P3)

```bash
uv run kant inventory --deps --json
```

**Expected**: every fixture product listed with owner, contents, `published`, `depends_on`.
A product with no captured ontology appears as `uncaptured`, not absent (SC-004).

**Negative check**: with a dependency on an unpublished product, `inconsistencies[]` must
name it. Publish the foundation and re-run: the inconsistency must clear, and a consuming
product must then be able to `resolve` through it — while a *different*, still-unpublished
product must remain refused.

## Scenario 4 — Durability audit (P4, SC-005, SC-010)

```bash
uv run kant audit --product dp-fin-sales --budget 10 --json
```

**Expected on a clean tree**: all assertions `still_verified`, `deferred[]` empty, exit 0.

**Negative check**: mutate the fixture schema (drop a column, rename a relation), then
re-run with a small `--budget`:

- Affected assertions report `now_stale`
- `deferred[]` lists what the budget prevented checking
- exit 3, so a partial audit can never be mistaken for a clean one (SC-005, FR-019)
- **nothing is deleted** — the files still exist (SC-010)

## Scenario 5 — Portability (SC-012, Constitution VI)

```bash
uv run kant export --format bundle --out /tmp/kant-export.json --json
```

**Expected**: the export round-trips through the published schema and preserves the
`verified` / `attested` distinction losslessly — a `verified` assertion has evidence and a
`verified_at`; an `attested` assertion has `attested_by` and no evidence. A format that
would drop the distinction must cause the command to refuse with exit 2 rather than emit a
lossy file.

## Scenario 6 — Agent-driven, non-interactive operation (Constitution VII)

The whole pipeline above must run from a single non-interactive script with no prompts:

```bash
set -euo pipefail
for cmd in "probe --product dp-fin-sales" "verify --product dp-fin-sales" "render --product dp-fin-sales --check"; do
  uv run kant $cmd --json > /dev/null
done
uv run kant resolve --from fact_sales.customer_sk --to party.party_id --json > /dev/null
```

**Expected**: no command blocks for input, every command emits valid JSON on stdout with
diagnostics on stderr only, and exit codes carry meaning (0 clean / 3 partial / 2 refused).
A scenario that only works when a person drives it interactively fails this gate.

## Scenario 7 — Agent propose, code commit (Constitution VII, C6)

Proves the model boundary structurally rather than by inspection:

```bash
# draft must not be able to write the ontology, even when asked to
uv run kant draft --product dp-fin-sales --intent "..." --json > /tmp/proposal.json
git status --porcelain ontology/        # MUST be empty
uv run lint-imports                     # MUST pass: model/ cannot import store/
```

**Expected**: `draft` leaves `ontology/` untouched, and the import contract forbids the
model package from importing the store at all. If either fails, the model boundary is
advisory rather than real.

## Scenario 8 — Snowflake, live (opt-in)

Only when credentials are configured:

```bash
uv run pytest -m snowflake -q
uv run kant probe --product <real-product> --profile --json | jq '.deferred'
```

**Expected**: `pytest -m snowflake` passes the same parity suite as the fixture adapter.
`deferred[]` may be non-empty (query history often unavailable) — that is a correct, honest
result, and it must be visible rather than silently ignored.

## Definition of done for validation

| Scenario | Proves |
|---|---|
| 1 | P1 capture and verify, with a real demotion path (I, II) |
| 2 | Deterministic consumer lookup with correct refusals (I, C3, FR-012) |
| 3 | Inventory and cross-product consumption gate (P2, P3, FR-016) |
| 4 | Incremental audit that reports deferrals (IV, FR-019, FR-031) |
| 5 | Lossless portability (VI, III) |
| 6 | Non-interactive operation (VII) |
| 7 | Model/write privilege separation (VII, C6) |
| 8 | Adapter parity against the real platform (VI) |

Every scenario has a **negative check**, because a suite that only proves success cannot
distinguish this harness from one that always says yes (Constitution: "the negative path is
a first-class test").
