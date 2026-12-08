# Feature Specification: Data Product Ontology Harness

**Feature Branch**: `001-ontology-harness`

**Created**: 2026-02-14

**Status**: Draft

**Input**: User description: "create a copilot SDK CLI harness that encodes ontologies. As a Data Product Owner, I want a rich semantic view of the current data product inventory and how it relates to each other. That way specialised queries such as mapping a surrogate or foreign key to a table in order to determine a customer party id can be stored. This enables future data product development to build ontop of the foundation of previous data products and their ontology."

## Clarifications

### Session 2026-02-14

- Q: Which assertions must be proven against live platform data before they can be marked verified? → A: Checkable-from-data assertions require proof; judgment calls (grain, business definitions, metric intent) require human attestation and are marked attested, never "verified".
- Q: When the owner captures a resolution path, how much of it must the harness work out for itself? → A: The owner states intent; the harness proposes candidate hops from platform metadata and query history; the owner picks or edits; verification proves the result.
- Q: When a previously verified assertion fails re-verification, what should happen to it and to the products that depend on it? → A: Demote to stale, never delete. Retain the asset, the failing evidence, and the last-known-good date; report dependent products as needing attention.
- Q: How large will the inventory be, and how should the design anticipate growth? → A: Design target ~2,000 relations across tens of products, with an explicit seam to 10×. Identity is business-derived, storage is vendor-neutral, and platform specifics sit behind an adapter boundary.
- Q: Can a product consume another product's verified assets before that product is published? → A: No — publication is a hard gate, but lightweight: a named owner publishes a product's verified assets in one action rather than through a review board.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Capture and verify how a key resolves to a business identifier (Priority: P1)

A Data Product Owner has a fact table carrying a surrogate key, `customer_sk`. Analysts repeatedly ask "who is this customer, really?" and today the answer lives in one person's head or in a query pasted into a chat. The owner asks the harness to record that `fact_sales.customer_sk` joins to `dim_customer.customer_sk`, and that `dim_customer` carries the authoritative `party_id`. The harness only accepts the claim after it has proven the relationship against the live data, then stores it as a durable, reviewable asset that any future consumer can look up.

**Why this priority**: This is the load-bearing value of the whole feature. If a key-resolution path cannot be captured and trusted, the semantic layer is just documentation, and the "foundation for future data products" promise is unfulfilled. Every other story builds on it.

**Independent Test**: Record a surrogate-to-party resolution path on a single real data product, then ask the harness to resolve that surrogate key. Verify the returned path is correct, and verify the path is refused or flagged when the underlying relationship is deliberately broken.

**Acceptance Scenarios**:

1. **Given** a data product with a surrogate key and a related dimension carrying a party identifier, **When** the owner submits the resolution path, **Then** the harness proves the path against the platform, records it as verified with the date and the evidence used, and marks it available to consumers.
2. **Given** a submitted resolution path, **When** the claimed relationship does not hold in the data, **Then** the path is recorded as rejected with the reason, and it is never offered to consumers as a valid resolution.
3. **Given** a verified resolution path, **When** a consumer asks how to obtain the party identifier for a given surrogate key, **Then** the harness returns the complete path, plus the date each hop was last verified, without contacting any language model.
4. **Given** a verified resolution path whose underlying relationship has since changed, **When** the owner re-runs verification, **Then** the path is demoted from verified with the reason stated, rather than silently remaining trusted.

---

### User Story 2 - See the whole data product inventory and its relationships (Priority: P2)

The owner needs one place that shows every data product under their remit, what each contains, and how each depends on the others — without reading a hundred query scripts. They ask the harness for the inventory view and get a navigable picture: which products exist, which entities and metrics each publishes, and which products build on which.

**Why this priority**: The owner's stated goal is a "rich semantic view of the current data product inventory and how it relates to each other." It is P2 only because it is a view over the assets created in P1; it delivers no value on its own if the underlying assets are untrustworthy.

**Independent Test**: With ontologies captured for two products where one consumes the other, request the inventory view and confirm both appear, with the dependency direction correct and each product's contents listed.

**Acceptance Scenarios**:

1. **Given** ontologies captured for several data products, **When** the owner requests the inventory view, **Then** every product is listed with its owner, its contents, its publication state, and the products it depends on.
2. **Given** a product that consumes another product's entity, **When** the owner views either product, **Then** the relationship is visible in both directions.
3. **Given** a data product present in the platform but carrying no captured ontology, **When** the owner requests the inventory, **Then** that product appears explicitly as uncaptured rather than being absent from the inventory.

---

### User Story 3 - Build a new data product on a previous product's foundation (Priority: P3)

A team starting a new data product needs to reuse an existing product's customer definition and key-resolution paths rather than re-deriving them. The owner publishes the existing product's ontology so the new team can consume it, and the new product's ontology declares its dependency on the published foundation.

**Why this priority**: This is the payoff the owner described — "future data product development to build on top of the foundation of previous data products." It is P3 because it requires P1's trusted assets and P2's inventory awareness to be meaningful.

**Independent Test**: Publish one product, start a second product that declares a dependency on it, and confirm the second product can resolve a key through the first product's published paths, and cannot do so through the first product's unpublished drafts.

**Acceptance Scenarios**:

1. **Given** a product with verified assets, **When** the owner publishes it, **Then** its verified entities and resolution paths become consumable by other products.
2. **Given** a product that is not published, **When** another product attempts to resolve a key through it, **Then** the attempt is refused and the reason states that the foundation is unpublished.
3. **Given** a new product declaring a dependency on a published foundation, **When** the foundation later changes one of its verified paths, **Then** the consuming product is surfaced as needing attention rather than continuing to rely on a stale assumption.
4. **Given** the owner requests the inventory, **When** a dependency points at an unpublished or missing foundation, **Then** the inconsistency is reported.

---

### User Story 4 - Keep captured semantics from degrading over time (Priority: P4)

Months after capture, the platform schemas have drifted: a column was renamed, a table moved between products, a join no longer holds. The owner needs to learn which captured assertions are no longer true, rather than discovering it when a downstream report is wrong.

**Why this priority**: The owner's explicit goal is that this work produces "little tech debt." An ontology that silently rots *is* tech debt. It is P4 because it is a maintenance capability layered on top of P1–P3.

**Independent Test**: Verify a set of assertions, alter the underlying platform object, run the audit, and confirm the altered assertions are reported as stale with the specific evidence that failed.

**Acceptance Scenarios**:

1. **Given** captured assertions that were previously verified, **When** the owner runs an audit, **Then** each assertion whose evidence no longer holds is reported with what failed and when it was last known good.
2. **Given** an audit that finds nothing stale, **When** the audit completes, **Then** the owner receives positive confirmation and the verification dates are refreshed.
3. **Given** a source object renamed or removed, **When** an audit runs, **Then** affected assertions are reported rather than silently orphaned.

---

### Edge Cases

- **A table that matches no product naming convention**: the harness must report it rather than skipping it. Silently skipping a relation is how a semantic layer acquires invisible gaps; the inventory must always be able to account for every relation the owner can see in the platform.
- **Two products claiming the same entity** (a shared dimension): ownership must resolve deterministically and be visible, not resolved by whichever was captured last.
- **A claim with no supporting evidence**: assertions rest on evidence (declared constraints, profiling, or executed queries). A claim the owner cannot ground must be recorded as an open question rather than accepted as fact.
- **A key that resolves through a chain where one hop is stale**: the consumer must be told which hop is untrustworthy rather than receiving a confident answer.
- **Grain asserted but unverifiable from data**: the harness must keep "attested by a person" and "proven against the data" as permanently distinct states, never presenting one as the other.
- **A path that resolves to more than one candidate party**: an ambiguous resolution must not silently pick one.
- **Empty or brand-new product**: the harness must handle a product with no captured ontology without error.
- **The owner has no read access to part of the platform**: the harness must report what it could not see rather than presenting an incomplete inventory as complete.
- **The owner rejects every proposed hop**: the harness must record the intent and the rejection as an open question, not as a failed assertion.
- **A relation is renamed on the platform**: assertions attached to it must be reported for attention, with their business identity preserved so the knowledge is not lost.
- **A product is unpublished after downstream products already depend on it**: dependants must be reported as needing attention, and their previously captured paths must not be silently invalidated.
- **A durability check hits its budget**: the harness must state what it deferred, so a partial audit is never mistaken for a clean one.

## Requirements *(mandatory)*

### Functional Requirements

**Capture**

- **FR-001**: Users MUST be able to submit a proposed assertion about the platform — a key-resolution path, an entity definition, a relationship, a metric, or a product dependency — without that assertion entering the trusted inventory immediately.
- **FR-002**: The system MUST validate every submitted assertion against a defined contract before accepting it, and MUST reject malformed or internally inconsistent submissions with a reason the submitter can act on.
- **FR-003**: The system MUST derive the storage identity of every captured assertion from its validated business identity (not from physical platform naming), so that repeated capture of the same concept updates one asset rather than creating duplicates, and so that the same concept survives a change of platform.
- **FR-004**: The system MUST record, for every assertion, its lifecycle state and MUST NOT allow an assertion to reach a trusted state without the evidence required for that state.
- **FR-005**: The system MUST record for every assertion which product owns it, and MUST account for every platform relation the owner can see — either as owned by a product or as explicitly non-conforming.
- **FR-025**: When an owner states an intent to resolve a target identifier from a given key, the system MUST propose candidate hops drawn from declared keys, platform metadata, and query history, and MUST allow the owner to accept, edit, or reject each proposed hop before verification.
- **FR-026**: The system MUST NOT capture a resolution path that the owner could not have influenced — proposed hops are always presented for owner decision, never committed straight to the trusted inventory.

**Verification**

- **FR-006**: The system MUST prove a claimed relationship by executing it against the live platform data before the relationship can be marked verified; a claim that is not proved MUST NOT be presented to consumers as valid.
- **FR-007**: The system MUST record, for each verified assertion, the exact evidence used and the date of the most recent successful proof.
- **FR-008**: The system MUST distinguish assertions proven against data from assertions asserted by a person and reviewed, and MUST make that distinction visible to consumers.
- **FR-009**: The system MUST NOT permit a submitted assertion to declare itself verified; verification MUST be the result of proof, not of assertion.
- **FR-027**: The system MUST require proof-by-execution for every assertion that is checkable from platform data — at minimum joins, key mappings, and resolution-path hops — and MUST refuse that class of assertion any trusted state that implies proof.
- **FR-028**: The system MUST allow assertions that are not checkable from data — grain, business definitions, and metric intent — to reach a trusted state only through explicit human attestation by a named person, and MUST label such assets as attested rather than verified everywhere they are presented.

**Lookup**

- **FR-010**: Users MUST be able to ask how to obtain a target business identifier from a given key, and receive the full resolution path with the verification status and date of each hop.
- **FR-011**: The system MUST answer key-resolution lookups without depending on a language model, so that the same question returns the same answer every time.
- **FR-012**: The system MUST report when a resolution path is ambiguous, incomplete, or contains an unverified hop, instead of returning a partial answer as if it were complete.

**Inventory and relationships**

- **FR-013**: Users MUST be able to view the complete data product inventory, showing for each product its owner, contents, publication state, and dependencies.
- **FR-014**: The system MUST make relationships between data products visible from both the consuming and the providing product.
- **FR-015**: The system MUST allow a named product owner to publish a product's verified entities and resolution paths in a single action, without requiring an external review process, making them immediately consumable by other products.
- **FR-016**: The system MUST refuse consumption of an unpublished product's assets by another product, and MUST state that reason.
- **FR-017**: The system MUST surface cross-product inconsistencies — dependencies on unpublished, missing, or altered foundations — to the product owner.

**Durability**

- **FR-018**: The system MUST allow the owner to re-check previously verified assertions and identify those whose evidence no longer holds.
- **FR-019**: The system MUST report the outcome of a durability check such that the owner can tell a clean result from a check that did not run or did not cover everything.
- **FR-020**: The system MUST report platform relations it could not inspect, so an incomplete inventory is never presented as complete.
- **FR-021**: The system MUST record unresolved business questions raised during capture, so that uncertainty is preserved as an explicit artifact rather than resolved by guessing.
- **FR-029**: When a previously verified assertion fails re-verification, the system MUST demote it to a stale state while retaining the asset, the failing evidence, and the date it was last known good; it MUST NOT delete the assertion.
- **FR-030**: The system MUST report every product that depends on a stale assertion as needing attention, so downstream consumers are never left relying on a silently invalidated foundation.
- **FR-031**: The system MUST perform durability checks incrementally, re-checking only assertions whose sources or evidence have changed or whose verification has aged past a declared threshold, and MUST report what it deferred.

**Governance**

- **FR-022**: The system MUST ensure any change to the trusted inventory, from any stage, is reviewable as a discrete change with its rationale and provenance.
- **FR-023**: The system MUST prevent a proposed or unverified assertion from entering the trusted inventory as though it were reviewed.
- **FR-024**: The system MUST record who or what produced each assertion, so that a later reviewer can tell a person's decision from a generated proposal.

**Ownership and portability**

- **FR-032**: The system MUST express the stored ontology in a vendor-neutral form, so that the captured meaning is owned by the organization rather than by any tool, platform, or export format.
- **FR-033**: The system MUST confine all platform-specific behaviour — discovery of relations, columns, keys, and types, and execution of proofs — behind an adapter boundary, so that supporting a different data platform requires only a new adapter and no change to captured meaning.
- **FR-034**: The system MUST be able to produce an export of the ontology in an open, documented format that a different tool could read, so that the ontology remains recoverable and portable.
- **FR-035**: The system MUST design for an inventory of roughly 2,000 relations across tens of products, and MUST NOT embed assumptions in lookup, indexing, or durability checking that would require redesign at an order of magnitude more.

### Key Entities

- **Data Product**: A unit of ownership in the inventory, distinguished by a naming convention. Carries an owner, a publication state, and a set of contained assets.
- **Entity**: A business concept represented in the platform, tied to the physical relations that hold it. Carries a grain and a set of attributes.
- **Attribute**: A business-meaningful property of an entity, mapped to physical storage, with the business meaning made explicit.
- **Resolution Path**: A stored, ordered sequence of hops from a source key to a target business identifier, each hop independently evidenced and independently verified. This is the entity that makes surrogate-to-party lookups durable.
- **Relationship**: A proven connection between two entities or attributes, carrying the evidence that grounds it.
- **Metric**: A named, reviewed calculation with its owner and definition, reusable so the same measure is computed the same way everywhere.
- **Assertion Lifecycle State**: proposed → verified (proven against data) or attested (asserted by a named person) → stale / rejected. Data-proven and human-attested are permanently distinct states, not interchangeable steps.
- **Open Question**: An unresolved business decision surfaced during capture, preserved with context and owner.
- **Dependency**: A declared reliance of one data product on another product's published assets.
- **Business Identity**: The vendor-neutral identifier of a concept (for example `party` or `net-revenue`), from which storage identity is derived and to which physical mappings attach. This is what survives a change of platform.
- **Platform Adapter**: The boundary that isolates everything platform-specific — relation discovery and proof execution — so captured meaning never depends on a particular data platform.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A product owner can capture and prove a surrogate-key-to-party-identifier resolution path in under 15 minutes, from first command to a trusted, consumable asset.
- **SC-002**: 100% of resolution paths offered to consumers have been proven against live data, and carry the date of that proof.
- **SC-003**: Asking how to obtain a business identifier from a given key returns an answer in under 2 seconds, and returns an identical answer for an identical question on repeated runs.
- **SC-004**: The inventory accounts for 100% of platform relations the owner can see, with every relation either owned by a product or explicitly flagged as non-conforming — zero silent omissions.
- **SC-005**: When a proof underlying a trusted assertion is deliberately broken, a follow-up durability check identifies every affected assertion — zero missed detections on the test set.
- **SC-006**: A second data product can be built on a published foundation without re-deriving that foundation's definitions, demonstrated by resolving a key through the published foundation alone.
- **SC-007**: Every assertion in the trusted inventory traces to a named producer and a recorded reason, with zero assertions of unknown origin.
- **SC-008**: A reviewer can review a proposed change to the trusted inventory without reading generation logs, by inspecting the change itself.
- **SC-009**: No asset labelled verified is ever found on inspection to lack proof-by-execution; and no attested asset is presented to a consumer as proven — zero mislabelled trust levels.
- **SC-010**: When a verified assertion is deliberately broken, it is reported stale with its last-known-good date and its dependent products are named — with zero assertions deleted by the check.
- **SC-011**: Lookup latency and durability-check duration remain within the stated targets at the design target of ~2,000 relations, with no design element that fails by construction at 20,000 — demonstrated by measurement at the design target and by review of the growth seam.
- **SC-012**: A complete export of the ontology can be produced and read by a tool that did not create it, with no loss of asserted meaning.

## Assumptions

- The organization permits the use of a coding-agent assistant and command-line access to the data platform; both are available today.
- Platform access is read-only for this feature. The harness observes and proves assertions; it does not modify platform data.
- A naming convention already distinguishes data products in the platform, and that convention can be written down precisely enough to be applied mechanically.
- Every relation the owner can see is reachable through the harness's platform access; where it is not, the feature reports the gap rather than approximating.
- Data products are owned by identifiable people, and publication requires a named owner.
- The durable store of record is version-controlled text under review, not a database, so that every change to the trusted inventory has an attributable history.
- Capture is performed by a product owner working from platform metadata, existing documentation, and query history; it is a first draft that a person then attests, not an automatic source of truth.
- Business logic that the platform's structure cannot express (for example how revenue is recognized) is expected to require human attestation rather than automated proof.
- The design target for the first release is roughly 2,000 relations across tens of data products. Growth to 10× that size is expected eventually and is treated as a design seam, not a first-release requirement.
- The organization owns the captured ontology, and the ontology must remain meaningful independently of any single platform, tool, or vendor.
- Proof-by-execution is assumed affordable at the design target: a check that would take longer than a short interactive wait for a single assertion is expected to be exceptional rather than routine.

## Dependencies

- The organization's data platform metadata and query history are accessible for capture.
- A version-controlled location is available to serve as the durable store of record for captured ontologies.
- Downstream data product teams agree to consume published foundations rather than re-deriving them; this feature enables that behaviour but cannot enforce it culturally.
- An open, documented semantic-model format exists or can be adopted to satisfy the portability requirement; if none is suitable, one is defined and documented as part of this feature.
