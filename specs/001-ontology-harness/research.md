# Research: Data Product Ontology Harness

**Feature**: 001-ontology-harness | **Date**: 2026-02-14

Phase 0 output. Each decision record states what was chosen, why, what else was
considered, and what remains uncertain. Every claim below about third-party projects was
verified by direct fetch against the primary source on 2026-12-08; claims that could not be
confirmed are marked **UNVERIFIED** rather than assumed.

---

## R0 — Headline corrections to the assumptions we started with

Two things we believed were wrong, and both change the design:

**1. Apache Ossie is real, active, and Apache-2.0 — and "Open Semantic Interchange" is its
former name, not a separate effort.**

| Fact | Evidence |
|---|---|
| `ossie.apache.org` exists: "Apache Ossie (incubating)" | HTTP 200, mkdocs site |
| It is the renamed Open Semantic Interchange (OSI) | ASF Incubator clutch page `incubator.apache.org/clutch/ossie.html`; official rename post 2026-07-10 |
| Entered ASF incubation 2026-06-19; 18 committers, 7 PPMC | clutch page |
| Repo `apache/ossie`: apache-2.0, ~2,910 stars, pushed 2026-12-08 | GitHub API |
| Machine-readable schemas exist | `core-spec/ossie-schema.json` (17.4 KB), `spec.yaml` (17.2 KB), `ontology/ontology.json` (JSON Schema with named `$defs`) |
| **Maturity: pre-1.0, no ASF releases** | version `0.3.0.dev0`; releases API returns empty; only tag `osi-0.1.1-rc1` |
| `apache/ossie-converters` exists with ~24 vendor converters including `nvidia` | GitHub API |

This reverses my earlier assumption that Ossie might be vapour. It is real, neutrally
governed, and expresses the things we need — **but not all of them** (see R4).

**2. The Copilot SDK was renamed and re-architected at v2.**

`@github/copilot-sdk` (npm 1.0.34) and `github-copilot-sdk` (PyPI 1.0.35) are both
**deprecated**. Current packages: `@microsoft/copilot-sdk` (npm 2.0.9) and
`microsoft-copilot-sdk` (PyPI 2.0.9, Python ≥3.11). Repository moved
`github/copilot-sdk` → `microsoft/copilot-sdk`; product is now "Microsoft Copilot SDK".
Most tutorials and even GitHub's own GA changelog still show the old names.

---

## R1 — Language and runtime

**Decision**: Python 3.12, packaged with `uv`, invoked via a `kant` console script and
`python -m kant`.

**Rationale**: Python 3.12 and `uv` 0.13.1 are already present. Snowflake connectivity is
best supported from Python; the YAML/JSON-Schema/pydantic stack is mature; and the official
Copilot SDK has a first-party Python package requiring ≥3.11. A CLI harness is I/O-bound, so
Python's throughput is a non-issue.

**Alternatives considered**: Node/TypeScript (better SDK ergonomics, weaker Snowflake
tooling, second runtime to operate); Go (single binary, weak YAML-schema ecosystem).

---

## R2 — Microsoft Copilot SDK: package, invocation, and hosting

**Decision**: Use **`microsoft-copilot-sdk` (PyPI, pin `==2.0.9`)** for the `draft` stage
only, configured as follows:

```python
mode="empty"                    # disables ambient CLI/OS behaviour
available_tools=[...]           # explicit minimal allowlist — required by the SDK in empty mode
runtime=for_spawned_stdio()     # child process: crash isolation, NOT the in-process FFI default
response_schema=ProposalModel   # pydantic model → responseFormat json_schema, strict=true
```

**Key findings**

- **Hosting changed in v2.** The default is no longer a spawned CLI subprocess: the native
  Rust runtime is `dlopen`-ed **into the host process** via C ABI, speaking framed JSON-RPC
  (protocol 4) over an in-memory connection. The SDK remains a JSON-RPC client to a separate
  runtime *component* — only the transport changed.
- **The documented warning is explicit**: in-process hosting provides *"neither crash
  isolation nor a sandbox"*, and *"a Rust panic in the shipped runtime terminates your
  application, even during a single request or model turn."*
- **Escape hatches are first-class**: `forSpawnedStdio()` / `forSpawnedTcp()` give a managed
  child process; `forTcp(host, port)` attaches to a standalone `copilot-runtime --server`.
  `COPILOT_SDK_DEFAULT_CONNECTION=stdio` overrides globally.
- **Structured output is native** — `session.send_and_wait(..., response_schema=Model)`
  sends `responseFormat: {type: "json_schema", jsonSchema: {name, strict: true, schema}}`.
  Documented limits: strict-provider subset (object root, every property required — use
  `.nullable()` not `.optional()`, `additionalProperties: false`); **per-run only**, not a
  persisted session default, not surviving a context reset; rejected in immediate mode;
  streaming events stay plain text; a run without a structured assistant message raises
  `RuntimeError("Run completed without a structured assistant response")`.
- **Host-executed typed tools are first-class** (`@define_tool` + Pydantic);
  the handler runs in the host process, so the model never touches disk unless a tool is
  given to it.
- **Side-effect control is three-layered and stronger than expected**:
  1. `mode="empty"` — disables ambient CLI/OS behaviour. Critically, the Python SDK
     (`_require_available_tools_for_empty_mode`) **raises `ValueError` if `available_tools`
     is omitted**, so the safe configuration is the only one that runs. It also requires a
     `base_directory`/`session_fs`/TCP runtime rather than falling back to `~/.copilot`.
  2. Source-qualified tool filters (`builtin:*`, `custom:*`, `mcp:*`);
     `available_tools=[]` exposes nothing; `excluded_tools` take precedence.
  3. `onPreToolUse` veto + `permissions.onRequest`, plus `overrides_built_in_tool` to replace
     built-ins such as `apply_patch`/`edit`. Docs note **"tool filters are not permission
     grants"** — filters say what exists, the permission handler says what may run.
  The default `mode="coding-agent"` behaves like CLI `--allow-all`, which the docs
  explicitly warn against for shared servers.

**Rationale for spawned transport**: Principles II and IV both require the harness to keep
running when a component misbehaves. A runtime panic that terminates the CLI while it holds
an un-rendered ontology is exactly the kind of data-loss event Principle II forbids. The cost
is one subprocess; the alternative is a tool of record dying mid-write.

**Alternatives considered**: in-process FFI (lower latency, unacceptable crash risk for a
tool of record); staying on the deprecated 1.x packages (deprecated, weaker boundary); no SDK
at all with hand-authored proposals (viable fallback — see R2c).

**Residual uncertainty**: some capabilities cited in the SDK's `Unreleased` changelog (e.g.
`only_overrides_built_in_tool`, programmatic tool calling) are **not in 2.0.9**; the plan
pins `==2.0.9` and does not depend on them. The exact JSON-Schema keyword subset guaranteed
for session-level structured output is **only partly documented** and provider-dependent —
so the plan validates proposals against our own schema after receipt regardless of what the
SDK accepted.

### R2b — Cost, authentication, and headless terms of use

**Findings**: A GitHub Copilot subscription is required unless using BYOK (own provider
keys, which bypass Copilot auth entirely, and unsupported with Entra ID/managed identity).
Auth options in documented priority: explicit SDK token → direct Copilot API env auth →
`COPILOT_GITHUB_TOKEN`/`GH_TOKEN`/`GITHUB_TOKEN` → stored CLI credentials → `gh` credentials.
Env-var auth is explicitly documented for "CI/CD pipelines, automation, server-to-server",
and GitHub Actions has a first-class recipe (`permissions: copilot-requests: write`).
Billing is per-prompt premium requests / AI credits, with a documented hard lever
`execution.limits.maxAiCredits` (checked *after* calls return, so one response can
overshoot) and `execution.maxToolTurns`. Every prompt is billed.

**UNVERIFIED / honesty flag**: research found **no documented prohibition** on
automated/agentic pipeline use in the SDK docs — but *absence of a restriction is not
confirmation of permission*. The governing document would be the GitHub Copilot product
terms, which were not reviewed. Likewise, whether a raw classic PAT is officially supported
is **not documented**; docs steer to env-var or GitHub App installation tokens.

**Impact on the plan — deliberately contained**: this uncertainty gates **`draft` only**.
`probe`, `verify`, `render`, `resolve`, `audit`, `inventory`, and `export` involve no model
at all, so the entire verified path is independent of Copilot licensing. If the terms prove
unacceptable, the harness loses one stage; proposals can be hand-authored against
`proposal.schema.json` instead. The plan also defines BYOK via `ModelClient` as a
config-swappable alternative, so the enterprise can route to an approved provider without
touching the architecture.

### R2c — The fallback that makes R2b non-blocking

`ModelClient` is a protocol with three implementations: `copilot` (spawned, mode=empty),
`byok` (any OpenAI-compatible endpoint, no Copilot dependency), and `file` (reads proposals
already written by hand or by another tool). The `file` client means the harness is fully
functional with **zero** model dependencies. This is what makes the licensing question a
choice rather than a blocker, and it is a direct expression of Principle VI.

---

## R3 — Canonical storage form

**Decision**: **Project-owned front-matter + Markdown** is the canonical store of record,
published as a JSON Schema (`contracts/ontology-frontmatter.schema.json`). **Apache Ossie
YAML is the primary interchange/export format**, not the canonical form.

**Rationale** (this is the most consequential decision in the plan):

Apache Ossie genuinely covers most of what we need, which I initially doubted:

| Need | Ossie coverage |
|---|---|
| Entities / concepts | Yes — ontology layer: `ConceptType` (EntityType/ValueType), `Role`, `Multiplicity`, `identify_by` (→ OWL `hasKey`) |
| Attributes / mappings | Yes — fields with `expression.sql`, `ConceptMapping`, `ReferentMapping` |
| Relationships / joins | Yes — `Relationship` with simple and composite `from_columns`/`to_columns` |
| Metrics with SQL | Yes — dataset-scoped and model-scoped metrics, portable dialect `OSSIE_SQL_2026` + `nonportable_dialects` |
| Keys | Yes — `primary_key`, `unique_keys` |
| **Lineage** | **No** — zero hits for "lineage" in `core-spec/spec.md` |
| **Verified-vs-attested trust** | **No** — zero hits for "attest"/"verif"/"provenance"/"trust" |

Those last two rows are decisive. The trust distinction is this project's central invariant
(Constitution III) and **Ossie has no vocabulary for it**. Its homepage markets "Verified
Semantics", but that phrase refers to compliance tests verifying consistent query *results*,
**not** a per-assertion trust state — a tempting misreading that the plan must not make.
Lineage is similarly absent and would need a `nonportable_extensions` bolt-on.

There is a second reason: Ossie is at `0.3.0.dev0` with **no ASF release**, and its roadmap
shows relationships, cardinality, entity grain, and PK-vs-unique still in **open
discussion** (#12, #15, #24, #50, #119). Making a pre-1.0 spec with under-specified join
semantics the store of record would put our most important entities at risk of a breaking
change under us.

So: canonical is ours, Ossie is a projection. Ossie covers enough that it is the right
primary export — the only candidate that is simultaneously neutrally governed, has an
ontology layer, *and* carries SQL metrics.

**Alternatives considered**: Ossie as canonical (rejected: loses trust and lineage, pre-1.0
churn on exactly our critical entities); OWL/RDF canonical (rejected — see R4); a database
as store of record (rejected: destroys `git blame` as the audit trail and contradicts the
stated assumption that version-controlled text is the store of record).

---

## R4 — Export targets and their lossiness

**Decision**: Ship **`bundle`** (our own documented JSON, always available) plus **`ossie`**
(primary interchange). Add vendor-specific and graph targets via `apache/ossie-converters`
as optional adapters. Explicitly **refuse** any export that would lose the trust distinction.

**Findings on candidates**

| Format | Governance / licence | Verdict |
|---|---|---|
| **Apache Ossie** | Apache-2.0, ASF incubating, schemas published | **Primary export** — closest fit; loses lineage + trust |
| OWL / RDF (Turtle, JSON-LD) | W3C Recommendations | Good for *conceptual* graph consumers; **converting to it drops exactly the join/metric/SQL layer we need** (ossie-converters `owl/README.md`: derived_by rules and ontology mappings are dropped; pattern→REGEXP_LIKE currently unparseable, issue #267) |
| dbt / MetricFlow | Apache-2.0 repo, but the YAML schema is dbt's own, not neutrally governed | Optional metric-shaped export |
| Cube | Apache-2.0 core (`LICENSE` file; GitHub shows NOASSERTION) | Optional |
| Snowflake semantic views | Vendor-published open YAML spec | Optional vendor export; Ossie has a converter |
| Databricks UC metric views | Vendor-published open YAML spec | Optional vendor export; Ossie has bidirectional converters |
| **LookML** | **UNVERIFIED** — the Looker licence page returned 404, and it is not on Ossie's ecosystem page | Treat as **proprietary**; not an interchange candidate |

**A caution the plan records**: `ossie-converters` is real (96 stars, 122 open issues) and
would effectively be our exporter library, but its converters are **lossy** — the nvidia
converter's own README documents cardinality collapse (`OneToMany`→`ManyToOne` with
from/to swapped), dropped synonyms/dimensions, and bloated round-trips that embed the whole
native document in an extension. An export is a projection, never a round-trip guarantee.

**Refusal rule** (Constitution III): `kant export --format <f>` validates that the target can
represent `verified` (with evidence) and `attested` (with `attested_by`) distinctly. A target
that cannot is refused with exit 2 rather than silently emitted lossy.

---

## R5 — Verification execution model

**Decision**: Proofs are plain SQL through the `PlatformAdapter`, shaped as
`SELECT 1 … LIMIT 1` (joins) or an aggregate (metrics), under a statement timeout and row
cap. No sampling heuristics, no probabilistic scoring.

**Rationale**: Constitution I demands proof, not confidence. A join returns a row or it does
not. This is deliberately simpler than NVIDIA Auto Ontology, which needed ~1,700 lines of
value-containment and coincidence-guard heuristics because its verifier could not simply run
the join. Here, running the join *is* the proof — a genuine simplification, and the plan
notes it as such rather than as a shortcut.

**Alternatives considered**: value-containment plus statistical coincidence guards
(unnecessary when the join is executable); declared constraints only (rejected: declared FKs
are frequently absent or wrong, and Principle I requires proof).

**Residual uncertainty**: warehouse cost of frequent probes — mitigated by incremental audit
(R7) and `audit --budget`.

---

## R6 — Deterministic rendering

**Decision**: Fixed key order, `ruamel.yaml` round-trip preservation, sorted collections, LF
endings, trailing newline, and a **pinned slug-function version recorded in each file**.

**Rationale**: Idempotence is a contract (`kant render --check` is the CI gate). A
non-deterministic renderer produces a spurious diff on every run, and a gate that is always
red is turned off within a month. Recording the slug version in each file means a future
slug change surfaces as an explicit, reviewable migration instead of silently orphaning
every cross-reference.

---

## R7 — Scale seam

**Decision**: A derived, gitignored index (`ontology/_index/`) keyed by business identity,
target endpoint, product, and staleness, carrying a content hash of the tree so a stale
index is detected and rebuilt rather than silently trusted. Audit is incremental by default.

**Rationale**: FR-035 forbids assumptions that fail at 10×. At ~2,000 relations a directory
walk works — which is precisely the trap, since retrofitting an index into a walk-based
lookup is a rewrite.

**Alternatives considered**: pure walk (fails the scale-seam gate); SQLite index (a viable
future upgrade behind the same interface — `index/build.py` is the seam).

---

## R8 — Testing against a platform we cannot always reach

**Decision**: Four layers — unit (no I/O), contract (fixtures validated against the published
JSON Schemas), integration (real SQL against `platform/sqlite_fixture.py`), parity (both
adapters satisfy the same protocol contract). A `snowflake`-marked suite runs only with
credentials.

**Rationale**: The verifier is the credibility backbone, so its tests must exercise real SQL
semantics, not mocks. SQLite is a real engine with real joins and `LIMIT`, in-process, with
no secrets and no network.

**Residual uncertainty**: SQLite and Snowflake differ in casting and identifier quoting —
mitigated by keeping probe SQL dialect-neutral, pushing differences into adapter methods, and
the parity suite.

---

## R9 — Enforcing the privilege matrix

**Decision**: Enforce with `import-linter` in CI, not code review: `model/` may not import
`store/`; `store/` may not import `model/`; `stages/` may not import `platform/` directly;
`platform/` exposes no write method.

**Rationale**: Constitution VII's rules are architectural, so they should fail the build. A
tired reviewer is not a security boundary. The SDK's own `mode="empty"` requiring an explicit
allowlist is the same philosophy applied one level down.

**Alternatives considered**: review discipline (unenforceable over time); runtime capability
tokens (a single refactor can silently defeat it; import rules fail loudly and immediately).

---

## Summary of residual open items

| Item | Impact if unresolved | Mitigation in the plan |
|---|---|---|
| Copilot SDK cost/auth/ToU (R2b) | `draft` stage only | `file` and `byok` ModelClients; the verified path uses no model |
| Ossie pre-1.0 churn on joins/grain (R3) | export fidelity only | Ossie is a projection, not the store of record |
| Raw PAT support / looker licence (R2b, R4) | none on the core | flagged UNVERIFIED, not depended upon |

No open item blocks implementation of the harness core. Each is contained by a boundary the
plan establishes anyway.
