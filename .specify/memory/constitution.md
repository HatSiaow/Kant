<!--
SYNC IMPACT REPORT
==================
Version change: 1.0.0 → 1.1.1

Bump rationale: MINOR — a new principle (VII) is added and the purpose of the
project is stated as a governing intent. No existing principle is removed,
redefined, or weakened.

Modified principles:
  - (unnumbered)             → Purpose (new governing-intent section)
  - (new)                     → VII. Agentic and AI-Native (NON-NEGOTIABLE)

Added sections: Purpose; Core Principle VII.

Removed sections: none.

Amended constraints:
  - Additional Constraints    → added "Agent proposes, code commits"
  - Additional Constraints    → added "Machine first, human legible"
  - Governance                → added amendment record for v1.1.0

Deferred TODOs: none. Ratification attribution resolved to HatSiaow (v1.1.1).
-->

# Kant Constitution

This project is a CLI harness that captures, verifies, and maintains a semantic ontology
over an organisation's data products. The ontology exists to make downstream data product
development build on a trusted foundation rather than re-deriving definitions.

The principles below are non-negotiable. They resolved a specific, foreseeable failure:
a semantic layer that is *plausible* but *unverified* is worse than no semantic layer,
because people stop checking it. A plan, task, or implementation that violates a
principle is wrong regardless of how well it works.

## Purpose

The harness exists to reduce two costs that compound over time:

- **Tech debt.** Every definition re-derived, every join rediscovered, and every naming
  convention renegotiated is debt that compounds silently. The harness captures that
  knowledge once, proves it, and keeps it current so it does not have to be re-earned.
- **Cognitive load.** A person should not need to hold the key-resolution paths, grain
  definitions, and metric semantics of an entire estate in their head; nor should they
  need to read a hundred query scripts to answer one question. The harness exists so that
  what a consumer needs is *retrievable on demand*, and so that retrieval costs a
  question rather than a search.

Reducing cognitive load is a product requirement, not a documentation aspiration. A
capability that is provable but painful to use has failed this purpose.

## Core Principles

### I. Verification Before Trust (NON-NEGOTIABLE)

**No assertion may be presented as verified without proof-by-execution against live data.**

Rules:

- Verification MUST be the result of a proof that actually ran, never of an assertion
  made by anything.
- Every verified artifact MUST record the proof that established it, the exact evidence
  used, and the date of its most recent successful proof.
- An input — human, generated, imported, or migrated — MUST NOT be able to declare
  itself verified. Only the verification stage sets that state, and it MUST demonstrate
  its work.
- Verification MUST be a deterministic stage that does not call a language model. The
  same assertion verified twice MUST yield the same verdict.
- If a proof cannot run (access denied, budget exhausted, service unavailable), the
  result is **not verified**. Absence of a failure is never evidence of success.

Rationale: the entire value of this harness is that its answers can be trusted without
re-checking. Trusting an unproven claim imports exactly the debt the project exists to
remove. This project's reference material and its own specification both showed that a
tool which merely *looks* governed is the most dangerous outcome available.

### II. Never Delete Knowledge (NON-NEGOTIABLE)

**When a proved assertion stops holding, demote it. Do not delete it.**

Rules:

- A failed re-verification MUST demote the affected assertion to stale, retaining the
  artifact, the failing evidence, and the date it was last known good.
- Users or systems affected by a demotion MUST be informed. Silence is a violation.
- Automatic deletion MUST NOT occur. Retirement of an assertion is an explicit,
  attributable human act.
- A failed proof alone MUST NOT erase the assertion, its history, or its provenance.

Rationale: a broken proof usually means the *platform drifted*, not that the *knowledge
was wrong* — these are different facts and deserve different records. Deleting on
failure destroys accumulated institutional understanding precisely when it becomes most
valuable to investigate. This principle is the direct counter to the tech-debt outcome
this project was created to prevent.

### III. Attested Is Not Verified

**Data-proven and human-attested are permanently distinct states, never interchangeable.**

Rules:

- Anything checkable from data — joins, key mappings, resolution-path hops — MUST be
  proved. It MUST NOT be accepted on attestation alone.
- Anything not checkable from data — grain, business definitions, metric intent — MUST
  be attested by a named person, and MUST be labelled as attested wherever it is shown.
- An attested artifact MUST NOT be presented as verified. A verified artifact MUST NOT
  be presented as merely attested.
- Trust level MUST survive serialization. An exported ontology that cannot express the
  distinction between the two has lost information and is not a valid export.

Rationale: an earlier review established that a "certified" flag can mean nothing more
than a display badge while changing no retrieval behaviour. Blurring proof and assertion
lets a consumer treat judgment as fact, which is how confidently-wrong answers
originate. The distinguishing rule is what keeps "verified" honest by keeping it narrow.

### IV. No Silent Omission

**An incomplete inventory MUST present itself as incomplete.**

Rules:

- Every relation the owner can observe MUST be accounted for — owned by a data product,
  or explicitly flagged as non-conforming. It MUST NOT be skipped.
- Anything unreadable, unreachable, unverifiable, or deferred MUST be reported with the
  reason, as a first-class result.
- A partial or budget-limited check MUST NOT be reportable as a clean result. Success,
  partial success, and failure MUST be distinguishable in output.
- Unresolved questions MUST be preserved as explicit artifacts. Uncertainty MUST NOT be
  resolved by guessing.

Rationale: invisible gaps are the worst failure mode available, because nobody knows to
look for them. A semantic layer with silent holes is indistinguishable from a complete
one until someone is burned by it — at which point the whole layer loses credibility.

### V. The Owner Decides

**The harness proposes. The owner decides. The owner MUST be able to influence what is captured.**

Rules:

- Proposed content MUST await an owner decision before entering the trusted inventory.
  Nothing proposed — human or generated — may be committed straight through.
- Every assertion MUST record who or what produced it, so a reviewer can tell a person's
  decision from a generated proposal.
- A change to trusted content MUST be reviewable as a discrete, attributable diff with
  its rationale. Review MUST NOT require reading generation logs.
- Where a pipeline stage can generate content, the owner MUST have a defined point of
  intervention. A stage that silently decides on the owner's behalf is a violation.

Rationale: an ontology is a governance artifact and governance cannot be delegated to a
generator. The owner's judgement is also the only defence against plausible-but-wrong
content that no runtime check can catch — business meaning that the data cannot express.

### VI. Vendor-Neutral, Organisation-Owned

**The captured ontology belongs to the organisation, not to a tool, platform, or format.**

Rules:

- Stored ontology content MUST be expressed in a vendor-neutral form. No captured meaning
  may depend on a particular platform's or tool's object model.
- Platform-specific behaviour — discovery of relations, columns, keys, types, and
  execution of proofs — MUST sit behind an adapter boundary. Supporting a new platform
  MUST require only a new adapter.
- Identity MUST derive from business concepts, not from physical names, so the ontology
  survives a change of platform while mappings are re-verified.
- A complete export MUST be producible in an open, documented format that a tool which
  did not create it can read.

Rationale: an ontology welded to one vendor is not an asset, it is a dependency. This
matters more for a project expected to outlive both the platform it was captured from and
the tool that captured it.

### VII. Agentic and AI-Native (NON-NEGOTIABLE)

**Automation is the default. Every part of the harness MUST be operable, composable, and
verifiable by a machine first, and by a person second.**

Rules:

- **Every operation is a command.** Each capability MUST be invocable non-interactively
  from a command line, with a machine-readable output mode covering status, results, and
  failures. A capability reachable only through an interactive prompt is not exposed.
- **Agents are first-class callers.** Any operation an agent may perform MUST be
  expressible as a typed, documented call with a defined contract. The harness MUST NOT
  require a privileged interactive session to do its work.
- **Bounded, not unbounded, autonomy.** The harness MUST expose automation as discrete
  stages with explicit entry and exit conditions that an agent can chain — it MUST NOT
  require a supervisor to hold a long-lived session to complete a unit of work.
- **Generated content is untrusted at the boundary.** Anything a model produces MUST be
  validated against a contract on entry and MUST NOT be written to trusted storage by the
  component that generated it. Generation and committing MUST be separate steps, so an
  agent cannot both decide and persist.
- **Least privilege over convenience.** The component that can reach a source system MUST
  have read-only access where the task permits, and the component that can write trusted
  storage MUST NOT be the one calling a model.
- **The AI native path must remain the verified path.** Agentic convenience MUST NOT
  become a route around Principle I. If automation cannot prove an assertion, it MUST NOT
  store it as proven — being machine-generated earns no exception.

Rationale: an AI-native harness is one an agent can drive without a human stepping in at
each stage, which is only safe if the machine-facing surface is also the constrained
surface. Combining V (owner decides) with VII means the owner intervenes on *judgement*,
not on mechanics: the mechanics are automatable precisely because proofs are
deterministic and generation is quarantined behind validation. The two principles are
complementary, not opposed — automation raises throughput, and the untrusted-boundary
rule keeps that throughput from importing unverified content at scale.

## Additional Constraints

- **Read-only against sources.** The harness observes and proves. It MUST NOT modify
  source system data. Any capability that would write to a source is out of scope and
  MUST be rejected at plan time.
- **No proof, no claim.** Where a downstream capability cannot meet Principle I, it MUST
  either present its output as unverified or not ship.
- **Deterministic lookup.** Query-facing lookups over trusted content MUST NOT depend on
  a language model, so identical questions yield identical answers.
- **Scale seam, not scale guarantee.** The design target is roughly 2,000 relations
  across tens of products. No part of the design may assume a scale that fails by
  construction at ten times that. Performance targets are measured at the design target.
- **Credentials never in the repository.** Platform credentials, connection strings, and
  secrets MUST NOT be committed. Version control is the store of record for *ontology
  content*, never for credentials.
- **Agent proposes, code commits.** The model-facing stage MUST emit validated proposals
  only. A deterministic, non-model component MUST own writes to trusted storage. No
  design may give a model-bearing component both the ability to decide content and the
  ability to persist it.
- **Machine first, human legible.** Every machine-readable output MUST have a
  human-readable counterpart, and every human-readable output MUST be derivable from
  machine-readable data rather than authored separately. Neither form may be the only
  source of truth, so a person can always audit what an agent acted on.

## Development Workflow & Quality Gates

- **Specification-driven.** Work proceeds through specification, clarification, planning,
  task breakdown, and implementation. Implementation MUST NOT begin on a capability
  without an approved specification covering it.
- **Constitution check.** Every plan MUST include an explicit check against these
  principles. A planned complexity or exception MUST be justified in writing. A
  violation blocks the plan.
- **Tests precede verification logic.** The verification stage decides the credibility of
  everything else, so changes to it MUST be covered by tests that demonstrate both
  acceptance and rejection — including deliberate failure cases.
- **The negative path is a first-class test.** Every capability that can be trusted MUST
  have a test proving it refuses what should not be trusted. A suite that only proves
  success is incomplete.
- **Agent-driven end-to-end coverage.** Each capability MUST be exercisable end to end
  from a non-interactive command, with no manual step implied. A feature that only works
  when a person drives it interactively is not accepted.
- **Amendments are attributable.** Any change to this constitution is a reviewed change
  with a stated reason and a version increment.

## Governance

This constitution supersedes other project practices. Where a specification, plan, or
implementation conflicts with a principle above, the principle wins and the artifact MUST
be revised.

**Amendment procedure.** Propose the amendment with its reason; determine the version
increment; update this document; commit as a reviewed change. Amendments that weaken
Principles I, II, or VII require explicit justification and MUST be recorded in this
document's version history.

**Ratification.** This constitution is ratified and amended by **HatSiaow**, who holds
approval authority for principles and amendments. Where the project later acquires a
broader governance body, that body assumes this authority by amendment.

**Versioning policy.** Semantic versioning:

- MAJOR — a principle removed, redefined, or weakened.
- MINOR — a principle or section added, or guidance materially expanded.
- PATCH — clarifications and wording, no semantic change.

**Compliance review.** Every plan records a constitution check. Every review of an
implementation verifies that the principles were not violated indirectly — particularly
Principles I and II, which are easiest to breach subtly, by accepting an unproven claim or
by cleaning up an assertion that failed, and Principle VII, which is easiest to breach by
giving a model-bearing component write access to trusted storage for convenience.

**Version**: 1.1.1 | **Ratified**: 2026-02-14 by HatSiaow | **Last Amended**: 2026-02-14
