# Testing And Current Status

Djehuti is early, but the current core has executable coverage for the main working parts.

## Test Project

Tests live in:

```text
tests/
  Djehuti.Core.Tests/
    Tests.fs
```

The test project uses xUnit.

## Current Verification Command

```text
dotnet test Djehuti.sln
```

At the time this page was updated, the suite covered 48 tests.

## Covered Areas

### Domain

Tests cover:

- turn creation
- sampling strategy
- contamination depth

### Text Analysis

Tests cover:

- word extraction
- sentence extraction
- line extraction
- word frequencies
- typed prompt-response comparisons
- corpus-level comparison aggregation

### Measurement

Tests cover:

- Window Inequality infeasibility
- calibration-record construction from observed samples
- local-measurement allow/refuse decisions
- observable-vector construction
- effective mass as a marginal estimate
- typed marginal estimates without string metadata dependence
- forked replication planning
- shock planning refusal when calibration is missing
- marginal-only forked replication aggregation
- minimal token-edit shock construction
- provider-agnostic shock execution with fake executor
- shock execution refusal short-circuit
- full forked replication runner through fake provider ports
- execution warning preservation for natural failures and shock refusals
- discrete curvature for straight and bent observable trajectories
- curvature refusal for missing shared coordinates
- Hermite interpolation endpoint behavior
- zeta4 diagnostic norm and refusal behavior
- formal Identity 1/2/3 diagnostic scaffolding
- formal identity refusal behavior for missing coordinates
- measured torsional resistance from escape-threshold observations
- refusal behavior for invalid torsional resistance values
- hypothesis-marked qualitative torsional resistance estimates
- attractor-approach detection from stability-margin and torsional-accumulation thresholds
- no-event behavior when attractor thresholds do not pass
- refusal-aware energy computation
- dissipation violation detection
- Delta Psi comparison across shared observable components
- structured report items preserving refused measurements

### Storage

Tests cover:

- storage computation expression
- save/load through `StorageContext`
- ordered turn listing
- latest calibration lookup
- error short-circuiting

### Ingestion

Tests cover:

- ordered integer-time ingestion
- source metadata preservation
- forward gap reporting
- duplicate logical-time rejection
- out-of-order logical-time rejection

### JSON Interop

Tests cover:

- JSON dataset parsing
- source parsing
- constants parsing
- interaction parsing
- JSON-backed data source ingestion
- JSON writer round trip
- dashboard-facing dataset analysis path

## Current Working Parts

Implemented:

- .NET solution
- F# core library
- domain model
- text analysis
- measurement primitives
- storage monad
- in-memory storage
- ingestion event boundary
- JSON reader/writer
- JSON-backed data source
- xUnit tests
- HTTP API for health, dataset catalog, dataset loading, and analysis
- React dashboard with dataset loading, metric timelines, feature finder, and 3D geometry modes
- protocol helpers for calibration, observable vectors, typed marginals, Delta Psi, and structured reports
- forked replication planner and result aggregator
- provider-agnostic prompt execution ports and minimal token-edit shock builder
- full forked replication runner from plan to executable results
- trajectory geometry helpers for curvature and Hermite interpolation
- zeta4 and formal identity diagnostic scaffolding
- measured and estimated torsional resistance helpers
- attractor-approach diagnostic event detection
- API export of detected attractor events from `/api/analyze`
- dashboard feature-finder markers for exported attractor events

## Known Technical Debt

The following items have been identified during review:

- `checkWindowFeasibility` should require raw epsilon and delta calibration estimates, not only derived lambda bounds.
- `marginalEstimate` should not depend on string metadata for natural velocity.
- Derived protocol calculations should consistently apply the same refusal-aware behavior now used by `computeEnergy`.
- `StateTransition` comparisons should either be implemented with turn resolution or removed from the public comparison union.
- JSON parsing currently throws exceptions for malformed required fields; later versions may convert these to `DjehutiError`.
- JSON metadata is currently stringified for arbitrary metadata objects; constants preserve richer JSON values.

## Near-Term Implementation Targets

Recommended next work:

1. Harden measurement refusal behavior.
2. Introduce typed natural velocity records for marginal estimation.
3. Add JSONL append-only logs.
4. Add schema documentation and example files.
5. Add a simple CLI import command.
6. Add structured report export.
7. Add persistent database-backed attractor-event storage.
8. Add dedicated attractor-event dashboard review surfaces.
9. Add provider adapter interfaces outside the core.

## Status Summary

The current system can:

- receive ordered prompt-response observations
- preserve source identity
- ingest JSON datasets
- store observations through the storage monad
- compute basic text metrics
- compute early measurement primitives
- preserve measurement basis and assumptions
- represent measured and hypothesis-dependent torsional resistance
- detect first-pass attractor-approach signatures
- export attractor diagnostics through API analysis JSON
- surface attractor diagnostics in the dashboard feature finder

It is now a small pure-core protocol runner with deterministic provider ports. The next phase is persistence, export, and real provider adapters outside the core.
