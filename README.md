# Kant — Data Product Ontology Harness

A CLI harness that captures, verifies, and maintains a **semantic ontology** over an
organisation's data products, so that future data product development can build on a
foundation of trusted, reusable definitions rather than re-deriving them.

The ontology is owned by the organisation and stored as plain, version-controlled text —
no vendor lock-in, no proprietary format, no database required to read it.

## Why this exists

Agents and analysts can query data warehouses, but reliability is the gate: a metric
answered quickly is worth nothing if it is wrong. To answer accurately, a consumer needs
context — what a business concept means, where it lives, how it connects, how to calculate
it, and whether to trust it.

This harness captures that context as explicit assertions, and **only trusts what it can
prove**. It addresses the specific problem of storing specialised knowledge such as mapping
a surrogate or foreign key to a table in order to determine a customer party identifier,
so that knowledge is captured once and reused by every downstream data product.

## Core principles

1. **Verification before trust.** An assertion is proven by executing it against live
   platform data before it may be presented as verified. Verification is the result of
   proof, never of assertion.
2. **Attested is not verified.** Grain, business definitions, and metric intent cannot be
   proven from data. They are attested by a named person and remain permanently distinct
   from data-proven facts.
3. **Nothing is deleted.** When a proved assertion stops holding, it is demoted to stale
   with its failing evidence and last-known-good date retained. Drift in the platform does
   not destroy institutional knowledge.
4. **Never silently omit.** Every relation the owner can see is either owned by a product or
   explicitly flagged as non-conforming. An incomplete inventory is reported as incomplete.
5. **Owner in the loop.** The harness proposes; the owner decides. Proposed hops are always
   presented for review, never committed straight to the trusted inventory.
6. **Vendor-neutral.** Captured meaning is expressed in a portable form, with all
   platform-specific behaviour behind an adapter boundary.

## Status

**Specification phase.** No implementation yet.

The feature specification is complete and clarified. Next phase is planning.

## Layout

```
specs/
  001-ontology-harness/
    spec.md                       # the feature specification
    checklists/
      requirements.md             # specification quality checklist
```

`specs/001-ontology-harness/spec.md` is the authoritative document. It defines:

- four prioritised user stories, each independently testable
- 35 functional requirements (FR-001 … FR-035)
- 12 measurable success criteria (SC-001 … SC-012)
- edge cases, assumptions, and dependencies

## What the feature covers

| Priority | Capability |
| -------- | ---------- |
| P1 | Capture and verify how a key resolves to a business identifier |
| P2 | View the complete data product inventory and its relationships |
| P3 | Build a new data product on a previous product's published foundation |
| P4 | Keep captured semantics from degrading over time |

**Design target:** ~2,000 relations across tens of data products, with an explicit seam to
10× that size.

## Scope boundaries

- The harness is **read-only** against the data platform. It observes and proves assertions;
  it never modifies platform data.
- Captured ontologies are a **human-attested first draft**, not an automatic source of truth.
- No implementation decisions (language, storage format, platform adapter) are made in the
  specification; those belong to the planning phase.

## Development workflow

This project uses [spec-kit](https://github.com/github/spec-kit) for specification-driven
development. The `.specify/` directory holds the tooling, templates, and project memory;
`.dsh/skills/` holds the agent skills that drive each phase:

| Phase | Skill |
| ----- | ----- |
| Specification | `speckit-specify` |
| Clarification | `speckit-clarify` |
| Planning | `speckit-plan` |
| Task breakdown | `speckit-tasks` |
| Implementation | `speckit-implement` |
| Analysis / QA | `speckit-analyze`, `speckit-checklist`, `speckit-converge` |

Project-wide principles live in `.specify/memory/constitution.md`.

## Licence

To be determined.
