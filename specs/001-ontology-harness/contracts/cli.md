# Contract: CLI surface

**Feature**: 001-ontology-harness

Every capability is a non-interactive subcommand (Constitution VII). All subcommands
support `--json`. Exit codes are uniform and carry meaning:

| Exit | Meaning |
|---|---|
| 0 | Success — complete, nothing deferred |
| 1 | Usage or validation error — the invocation was wrong |
| 2 | Refused — the request is well-formed but cannot be satisfied (e.g. consuming an unpublished foundation) |
| 3 | Partial — completed, but something was deferred, unreadable, or stale. **Never silently reported as 0.** |
| 4 | Failed — a required operation did not complete |

Exit code 3 is the machine-readable expression of Principle IV ("No Silent Omission"): a
consumer script can distinguish a clean result from a partial one without parsing prose.

**Output envelope.** Every `--json` output is:

```json
{
  "ok": true,
  "command": "verify",
  "status": "complete",
  "results": [ ... ],
  "deferred": [],
  "unreadable": [],
  "open_questions": [],
  "provenance": { "tool_version": "0.1.0", "adapter": "snowsql", "started_at": "...", "duration_ms": 412 }
}
```

`status` is one of `complete` / `partial` / `refused` / `failed`. Human-readable output is
rendered from this same envelope (C7: machine first, human legible — one source of truth).

---

## `kant probe`

Deterministic discovery and profiling. Read-only against the platform. **Calls no model.**

```
kant probe --product <slug> [--relations <glob>...] [--profile] [--json]
```

| Flag | Meaning |
|---|---|
| `--product` | which product to probe; ownership derived from `governance/product-naming.yaml` |
| `--relations` | restrict to matching relations (default: all owned by the product) |
| `--profile` | include column profiling (null rate, distinct ratio, top values, date formats) |

Output (`results[]`): one entry per relation with columns, keys, declared foreign keys,
optional profiling, and an `ownership` verdict (`owned` / `nonconforming`).

No fixture in `governance/product-naming.yaml` → every relation lands in `nonconforming`
and is reported. Probe never skips a relation (FR-005, Constitution IV).

Writes only to `_probe/` (gitignored cache). Does not write the ontology.

---

## `kant draft`

Model-bearing. **Cannot execute SQL. Cannot write the ontology.** Emits proposals only
(FR-001, FR-025, Constitution V/VII).

```
kant draft --product <slug> --intent "<text>" [--from <relation.column>] [--to <identifier>] [--json]
```

| Flag | Meaning |
|---|---|
| `--intent` | the owner's stated goal; the only required creative input (FR-025) |
| `--from` | optional seed endpoint, narrowing candidate hops |
| `--to` | optional target identifier, e.g. `party.party-id` |

Output (`results[]`): proposals conforming to `proposal.schema.json`.

Writes to `_proposals/<product>/<timestamp>/` — a tree that `resolve`, `export`, and
`_index.md` ignore entirely. **A proposal is invisible to consumers until an owner accepts
it.** Exit 0 even when zero proposals are produced: no proposal is a legitimate outcome and
must not be reported as an error.

---

## `kant verify`

Deterministic. Read-only against the platform. **No model. The only component that may set
`verified`** (Constitution I).

```
kant verify --product <slug> [--all-proposed] [--assertion <id>...] [--json]
```

Executes the proof for each candidate assertion:

| Assertion | Proof |
|---|---|
| `relationship` | `SELECT 1 FROM <from> JOIN <to> ON <join_sql> LIMIT 1` returns a row |
| `resolution-path` | every hop's relationship proves, and end-to-end composition returns a row |
| `metric` | the SQL executes and returns a value |
| `entity` (sources) | each source relation and column exists in the catalog |

On success: writes `verification: verified`, `evidence[]`, `verified_at`.
On failure: writes `verification: stale` (demotion, never deletion) with the failing
evidence and `last_known_good_at` preserved (Constitution II, FR-029).

Refuses to verify a proposal that has not been accepted by an owner (exit 2).

---

## `kant accept`

The owner's decision point (FR-025, FR-026).

```
kant accept --proposal <id> [--edit ...] [--json]
kant accept --proposal <id> --reject --reason "<text>" [--json]
```

Accepting moves a proposal into the pending-verification area. Rejecting records the
rejection **as an open question**, not as a failed assertion, so the intent survives
(edge case: "the owner rejects every proposed hop"). Never verifies anything: acceptance is
not proof.

---

## `kant render`

Deterministic. **Owns all writes to the ontology repository. Calls no model. Has no
platform access** (Constitution VII).

```
kant render [--product <slug>] [--check] [--index] [--json]
```

| Flag | Meaning |
|---|---|
| `--check` | dry run: report the diff, write nothing. The CI gate. |
| `--index` | rebuild the derived lookup index |

Rendering is byte-identical for identical inputs (idempotence is a contract, not a hope).
Validates every target file against `ontology-frontmatter.schema.json` before writing; a
file that fails validation aborts the whole render rather than being written partially.

---

## `kant resolve`

The load-bearing query (FR-010, FR-011). Pure graph walk. **No model. No writes.**

```
kant resolve --from <relation.column>|--endpoint <entity.attribute> --to <entity.attribute> [--product <slug>] [--json]
```

Output (`results[]`): the resolution path, each hop with its `verification` and
`verified_at`.

Refusal behaviour is part of the contract:

| Situation | Behaviour |
|---|---|
| No path found | exit 2, `status: refused`, reason stated |
| More than one candidate path | exit 3, `status: partial`, **all** candidates reported as ambiguous — never silently pick one (FR-012) |
| Any hop is `stale` or `attested` | exit 3, the offending hop named explicitly |
| Target is not an identifier | exit 1, validation error |
| Path traverses an unpublished product | exit 2, reason: foundation unpublished (FR-016) |

Under 2 seconds at the ~2,000-relation design target (SC-003). Identical question →
identical answer, guaranteed by the absence of a model (Constitution C3).

---

## `kant audit`

Deterministic durability check. **Calls no model.**

```
kant audit [--product <slug>] [--max-age-days <n>] [--budget <n>] [--json]
```

Re-proves previously verified assertions, incrementally: only those whose sources changed
or whose `verified_at` exceeds `--max-age-days` (FR-031).

Reports `results[]` per assertion with `still_verified` / `now_stale`, plus a mandatory
`deferred[]` listing what the budget prevented checking. **A partial audit must be
distinguishable from a clean one** (FR-019, Constitution IV) — exit 3 when anything was
deferred.

Demotion on failure follows the same never-delete rule as `verify`.

---

## `kant export`

Portability guarantee (FR-034, Constitution VI).

```
kant export --format <ossie|jsonld|bundle> --out <path> [--product <slug>] [--json]
```

The export must carry the `verified` / `attested` distinction losslessly. An export format
that cannot express the distinction is not a valid target and the command refuses (exit 2)
rather than emitting a lossy file (Constitution III).

---

## `kant inventory`

The P2 view (FR-013, FR-014, FR-017).

```
kant inventory [--product <slug>] [--deps] [--json]
```

Reports every product with owner, contents, `published`, and `depends_on`, plus
`inconsistencies[]` for dependencies on unpublished or missing foundations. Products with
no captured ontology appear explicitly as `uncaptured` rather than being absent
(FR-013 scenario 3).
