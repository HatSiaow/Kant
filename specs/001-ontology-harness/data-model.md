# Data Model: Data Product Ontology Harness

**Feature**: 001-ontology-harness | **Date**: 2026-02-14

The ontology is stored as files in a git repository. This document defines the entities,
their fields, and their state transitions. It is the normative reference for the JSON
Schemas in `contracts/`.

## Design invariants

These hold for every entity below and are enforced by the loader, not by convention:

1. **Identity is business-derived.** Every entity's storage identity is derived
   deterministically from its business identity, never from physical platform names
   (Constitution VI). Renaming a table on the platform must not change the storage path.
2. **Trust level is explicit and permanent.** Every assertion carries
   `verification: verified | attested | stale | proposed`. `verified` and `attested` are
   never collapsed (Constitution III). There is no default that implies trust.
3. **No delete state exists.** The lifecycle has no terminal "deleted" state. Retirement is
   `retired`, which archives (Constitution II).
4. **Provenance is mandatory.** Every assertion records `produced_by` (a person or a
   component) and `produced_at`. An assertion with unknown provenance fails validation
   (FR-024, SC-007).
5. **Evidence or it is not trusted.** Every `verified` assertion carries an `evidence`
   record containing the exact SQL executed and the result. Absence of evidence on a
   `verified` assertion is a validation error (Constitution I).

## Identity model

```
business identity      e.g. party, net-revenue, fact-sales.customer-sk → party.party-id
        │
        ▼  deterministic slug (lowercase, hyphenated, stable)
storage identity       e.g. party, net-revenue, fact-sales-customer-sk--party-party-id
        │
        ▼  fixed layout rules
storage path           e.g. products/dp-fin-sales/metrics/net-revenue.md
```

The slug function is pure and version-stable. Changing it is a MAJOR change requiring a
migration, because a changed slug orphans every cross-reference.

## Entities

### DataProduct

A unit of ownership, distinguished by the naming convention.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | slug | yes | e.g. `dp-fin-sales`, derived from the naming convention |
| `name` | string | yes | human display name |
| `domain` | string | yes | from `product-naming.yaml` domain list |
| `owner` | string | yes | named person (FR-005, assumption) |
| `published` | bool | yes | publication state; default `false` |
| `published_at` / `published_by` | timestamp / string | no | set on publish (FR-015) |
| `depends_on` | slug[] | no | other products' published assets (FR-014, FR-016) |
| `verification` | enum | — | not applicable: a product is a container, not an assertion |

**Relations**: owns many `Entity`, `Metric`, `ResolutionPath`. Depends on many
`DataProduct`.

**Validation rules**:
- `published: true` requires `owner` and `published_by` to be non-empty (FR-015).
- A `depends_on` target must exist and be `published` for the dependency to be
  `satisfied`; otherwise it is reported as an inconsistency (FR-017).
- Cycle in `depends_on` is a validation error.

### Entity

A business concept represented in the platform.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | slug | yes | e.g. `customer`, `party` |
| `product` | slug | yes | owning `DataProduct` |
| `description` | string | yes | business meaning |
| `grain` | string | yes | e.g. "one row per customer party" |
| `grain_verification` | enum | yes | `attested` only — grain is not data-provable (III) |
| `grain_attested_by` | string | yes | named person |
| `sources` | SourceMapping[] | yes | at least one |
| `verification` | enum | yes | `verified` (sources proved) / `proposed` / `stale` |
| `evidence` | Evidence[] | conditional | required when `verified` |
| `produced_by` / `produced_at` | string / timestamp | yes | provenance |

**Relations**: belongs to one `DataProduct`; has many `Attribute`; participates in many
`Relationship` and `ResolutionPath` hops.

**Validation rules**:
- `grain` is never `verified` — only `attested`. This is the single clearest expression of
  Principle III and is enforced at schema level.
- At least one `SourceMapping` must resolve to a real platform relation on the next
  `verify` run, or the entity is demoted to `stale`.

### Attribute

A business-meaningful property of an `Entity`, mapped to physical storage.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | slug | yes | e.g. `party-id` |
| `entity` | slug | yes | parent |
| `display_name` | string | yes | human label with spaces |
| `column` | string | yes | physical column name |
| `data_type` | string | yes | observed from the platform, not authored |
| `semantics` | string | no | what it means in business terms |
| `is_identifier` | bool | yes | true for keys and party identifiers |
| `pii` | bool | yes | default `false`; do not guess |
| `verification` | enum | yes | `verified` / `attested` / `stale` / `proposed` |

**Validation rules**:
- `is_identifier: true` attributes are the only valid endpoints of a `ResolutionPath`
  terminal hop — you cannot claim to resolve to a non-identifier.
- An `Attribute` that is an identifier and is `proposed` may never end a resolution path
  (FR-012: unverified hop must be reported).

### Relationship

A proven connection between two entities or attributes. This is the durable, reviewable
artifact that makes join knowledge non-transient.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | slug | yes | `from-entity--to-entity` |
| `from` | Endpoint | yes | `{entity, attribute}` |
| `to` | Endpoint | yes | `{entity, attribute}` |
| `kind` | enum | yes | `declared_fk` / `inferred_fk` / `semantic` |
| `cardinality` | enum | yes | `many_to_one` / `one_to_one` / `many_to_many` |
| `join_sql` | string | yes | the exact predicate, verbatim |
| `verification` | enum | yes | `verified` / `attested` / `stale` / `proposed` |
| `evidence` | Evidence | conditional | required when `verified` |
| `produced_by` / `produced_at` | | yes | |

**Validation rules**:
- `verification: verified` requires `evidence` containing the executed join probe
  (`SELECT 1 FROM … LIMIT 1`) and its result (Constitution I).
- A `Relationship` may be `attested` when the platform forbids the probe (e.g. no read
  grant on one side) — but then it must never be used by `resolve` (FR-012).
- `kind: inferred_fk` is set only when proposed by the `draft` stage; it cannot become
  `verified` without the join probe succeeding.

### ResolutionPath

The load-bearing entity of the feature: an ordered sequence of hops from a source key to a
target business identifier (FR-010, FR-025).

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | slug | yes | `from--to`, e.g. `fact-sales-customer-sk--party-party-id` |
| `product` | slug | yes | owning product |
| `intent` | string | yes | the owner's stated intent (FR-025) |
| `source` | Endpoint | yes | the starting key |
| `target` | Endpoint | yes | the business identifier sought |
| `hops` | Hop[] | yes | ordered; each references a `Relationship` id |
| `verification` | enum | yes | worst-case of its hops |
| `hop_evidence` | Evidence[] | conditional | one per hop when verified |
| `produced_by` / `produced_at` | | yes | |

**Hop**: `{ relationship: slug, direction: forward | backward, verified_at: timestamp }`

**Validation rules**:
- The path's `verification` is the **minimum** of its hops' verifications. A path with one
  stale hop is stale — it cannot be reported as verified (FR-012, and the edge case "a key
  that resolves through a chain where one hop is stale").
- Every hop must reference an existing `Relationship`; a dangling reference fails
  referential integrity (FR-002).
- A path may not contain a cycle.
- `target` must be an identifier `Attribute`.
- Ambiguity: if two candidate paths exist for the same (source → target) pair, both are
  retained and `resolve` reports ambiguity rather than picking one (edge case).

### Metric

A named, reviewed calculation.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | slug | yes | e.g. `net-revenue` |
| `product` | slug | yes | owner |
| `definition` | string | yes | business meaning in prose |
| `sql` | string | yes | verbatim, executable |
| `entity` / `grain` | slug / string | yes | what one row means |
| `verification` | enum | yes | `verified` (executed) / `attested` (intent) |
| `evidence` | Evidence | conditional | required when `verified` |
| `owner` | string | yes | accountable person |

**Validation rules**:
- `verification: verified` requires the SQL to have executed and returned a value
  (Constitution I). The definition prose alone is never enough.
- A metric's `verification: attested` means the owner asserts the intent but no execution
  has succeeded — it must be labelled as such wherever shown (III).

### OpenQuestion

Preserves uncertainty rather than resolving it by guessing (FR-021, Constitution IV).

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | slug | yes | |
| `product` | slug | yes | |
| `question` | string | yes | the unresolved business decision |
| `context` | string | yes | what was being captured when it arose |
| `raised_by` / `raised_at` | string / timestamp | yes | |
| `status` | enum | yes | `open` / `resolved` |
| `resolves_to` | slug | no | the assertion that settled it, when resolved |

**Validation rules**: a `resolved` question must name `resolves_to`. An open question is
never a validation failure — it is a legitimate output.

### Evidence

The record that grounds a `verified` assertion. Never inferred, always observed.

| Field | Type | Required | Notes |
|---|---|---|---|
| `kind` | enum | yes | `join_probe` / `query_result` / `distinct_containment` / `schema_lookup` |
| `sql` | string | yes | the exact statement executed |
| `result` | string | yes | observed outcome (row count, value, sample) |
| `executed_at` | timestamp | yes | |
| `adapter` | string | yes | which platform adapter produced it |
| `duration_ms` | int | no | |

**Validation rules**: `sql` must be the statement that actually ran — an evidence record
constructed by hand, rather than by the verifier, is invalid. The verifier is the only
component that can create an `Evidence` (Constitution I; enforced by module privilege).

### Dependency

A declared reliance of one product on another's published assets (see `DataProduct.depends_on`).

| Field | Type | Required | Notes |
|---|---|---|---|
| `from_product` | slug | yes | consumer |
| `to_product` | slug | yes | provider |
| `uses` | slug[] | yes | specific entities/paths consumed |
| `satisfied` | bool | derived | true only when `to_product.published` and used assets are `verified` |

## State transitions

### Assertion lifecycle (Entity, Attribute, Relationship, ResolutionPath, Metric)

```
                 ┌──────────── verify succeeds ─────────────┐
                 │                                          ▼
  proposed ──────┤                                      verified
     │           │                                          │
     │           │                            verify fails    │
     │           └──────────────────► stale ◄────────────────┤
     │                                   │                  │
     │        owner attests              │ audit succeeds   │
     └──────────────► attested ──────────┘──────────────────┘
                          │
                          │ (never auto-promoted to verified)
                          ▼
                      remains attested
```

Rules encoded in `core/lifecycle.py`:

- `proposed → verified` only via a successful `verify` with evidence.
- `verified → stale` on a failed re-verification. **Never** `verified → deleted`
  (Constitution II).
- `stale → verified` on a successful re-verification; the old evidence is retained in
  history, not overwritten.
- `proposed → attested` requires a named `attested_by`.
- `attested` never becomes `verified` by the same act. Attestation and proof are different
  events; if a proof later succeeds, that is a *new* transition with its own evidence.
- `* → retired` only by an explicit human command, which archives the file rather than
  removing it. There is no delete transition in the state machine at all — this is how
  Principle II is structurally guaranteed rather than merely promised.

### Product publication

```
draft (published: false) ──owner publishes──► published (published: true)
                                                        │
                                          owner unpublishes
                                                        ▼
                                                 draft (dependants flagged)
```
Unpublishing is permitted but must report every dependant as needing attention (edge case
"A product is unpublished after downstream products already depend on it").

## Repository layout

```text
ontology/
├── governance/
│   ├── product-naming.yaml        # the convention, as a regex + domain list
│   ├── vocabulary.yaml            # controlled nouns
│   ├── certification.yaml         # attestations, git-SHA stamped
│   └── open-questions.md
├── _quarantine/                   # non-conforming relations + why (never skipped)
├── _proposals/                    # draft output; never read by consumers (Principle V)
│   └── <product>/<timestamp>/
├── products/
│   └── dp-fin-sales/
│       ├── _index.md              # product summary, owner, published, deps
│       ├── entities/
│       │   ├── customer.md
│       │   └── party.md
│       ├── attributes/            # optional: inline in entity unless shared
│       ├── relationships/
│       │   └── fact-sales--dim-customer.md
│       ├── paths/
│       │   └── fact-sales-customer-sk--party-party-id.md
│       └── metrics/
│           └── net-revenue.md
└── _index/                        # DERIVED, gitignored lookup index
```

**Why `relationships/` and `paths/` are one file per item**: each becomes an independently
reviewable diff. A change to a join is a small, auditable commit rather than a line buried
in a large document. This directly serves Principle V ("reviewable as a discrete change")
and is the mechanism that makes reviewer attention affordable at scale.

**Why `_proposals/` is a separate tree**: rendered proposals never appear in the consumer-
visible ontology. `resolve`, `export`, and `_index.md` ignore `_proposals/` entirely. An
owner must explicitly `accept` a proposal for it to become a candidate at all.

## Index (derived artifact)

Built by `kant render --index` (and on demand by `resolve` if absent/stale):

| Table | Key | Value |
|---|---|---|
| `by_identity` | business id | storage path |
| `by_target` | (source endpoint, target identifier) | candidate path ids |
| `by_product` | product id | member assertion ids |
| `by_staleness` | assertion id | last verified_at |

Content-hashed with the tree so a stale index is detected and rebuilt rather than silently
trusted. Gitignored: it is a build output, not knowledge.
