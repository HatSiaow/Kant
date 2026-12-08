# Contract: Platform adapter boundary

**Feature**: 001-ontology-harness | **Constitution VI, C1**

This is the only interface through which the harness may touch a data platform. Every
platform-specific name, dialect, and quirk lives behind an implementation of this protocol.
Adding a platform means adding an adapter and nothing else.

## Design rule: read-only by construction

The protocol exposes **no** write capability. Not a disabled parameter, not an option flag,
not a method that raises — the vocabulary for modification does not exist at this boundary.
A capability that cannot be expressed cannot be accidentally called (Constitution C1).

Consequence: any feature request that needs to write to a source system is a request to
change this contract, which is a constitution amendment. That is the intended friction.

## Protocol

```python
class PlatformAdapter(Protocol):
    name: str                       # e.g. "snowflake", "snowsql", "sqlite"

    def capabilities(self) -> AdapterCapabilities: ...

    def list_relations(
        self, *, schema: str | None = None, pattern: str | None = None
    ) -> list[RelationInfo]: ...

    def describe_relation(self, relation: str) -> RelationSchema: ...

    def execute_readonly(
        self, sql: str, *, timeout_s: float, row_limit: int = 1000
    ) -> ReadResult: ...
```

### `AdapterCapabilities`

What the adapter honestly supports, so upstream stages can degrade rather than guess:

| Field | Meaning |
|---|---|
| `query_history` | bool — exposes a statement history (drives proposal quality, never correctness) |
| `constraint_metadata` | bool — exposes declared PK/FK |
| `distinct_probe` | bool — permits cheap `DISTINCT` sampling |
| `identifier_quoting` | `ansi` / `backtick` / `bracket` |
| `max_rows` | int — practical row cap per read |

A stage that needs a capability the adapter lacks reports the gap in `deferred[]`. It never
substitutes a guess (Constitution IV).

### `RelationInfo` / `RelationSchema`

```python
RelationInfo:  { schema, name, kind: "table" | "view" | "external", rows_estimate: int | None }
RelationSchema: { relation, columns: [ColumnInfo], primary_key: [str], foreign_keys: [ForeignKeyRef] }
ColumnInfo:    { name, data_type, nullable: bool, is_foreign_key_target: bool }
ForeignKeyRef: { source_column, target_relation, target_column, declared_name: str | None }
```

`describe_relation` returning a partial result is **not** permitted to look complete: missing
metadata must be represented explicitly (e.g. `foreign_keys: None` meaning "not exposed by
this platform" vs `[]` meaning "exposed and empty"). This distinction is what lets `verify`
report "could not check" rather than "checked and found nothing".

### `ReadResult`

```python
ReadResult: { columns: [str], rows: [tuple], row_count: int, truncated: bool, duration_ms: int }
```

`truncated: true` must be surfaced to the caller and, where it could affect a conclusion,
into `deferred[]`. A truncated result silently treated as complete is the failure mode
Constitution IV exists to prevent.

## Required implementations

| Adapter | Environment | Status |
|---|---|---|
| `sqlite_fixture` | tests, local dev | required first — proves the protocol over real SQL |
| `snowsql` | enterprise Snowflake via `snow sql` CLI | required for first release |
| `snowflake` | Snowflake via `snowflake-connector-python` | optional; equivalent semantics |

## Parity contract

Both real adapters MUST pass the same suite in `tests/parity/`:

1. Listing relations returns the same set for the same schema.
2. Describing a relation returns the same column set, ordered consistently.
3. A join probe that succeeds on one succeeds on the other with the same verdict.
4. A missing relation raises the same typed error, not a driver-specific one.
5. `truncated` is reported correctly under the same row limit.

Dialect differences (identifier quoting, cast syntax) MUST be handled inside the adapter,
never leaked to a stage. A stage that contains the string `snowflake` or a platform dialect
quirk fails review — and, for imports, fails the build via `.importlinter`.

## Credential handling

Credentials come exclusively from the environment or the operator's existing CLI
configuration (e.g. an established `snow sql` connection profile). The adapter MUST NOT
read, write, log, or transmit a credential to the ontology repository. Any code path that
would serialise a connection string into a rendered file is a Constitution C5 violation and
must be rejected in review.
