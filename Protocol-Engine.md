# Protocol Engine

The protocol engine is the part of Djehuti that turns raw observations into measurement records that preserve basis, assumptions, refusal status, and provenance.

This page tracks the implementation beyond basic ingestion and dashboard visualization.

## Implemented Core Pieces

### Observable Vector Construction

Djehuti can now construct an `ObservableVector` for a turn from externally observable text metrics.

Current mapped components:

- `alpha`: prompt-response cosine similarity
- `beta`: Jaccard similarity
- `gamma`: normalized edit similarity
- `delta`: word-count delta
- `v`: response-transition velocity when a previous turn is available

The remaining formal components are represented but not fully computed:

- `kappa`
- `tau`
- `zeta4`

### Calibration Record Building

Djehuti can build a `CalibrationRecord` from observed calibration samples:

- null-trial displacements for noise floor `epsilon`
- homogeneity scan samples for local-validity radius `delta`
- single-token edit displacement samples for `lambda_quantum`

The token granularity aggregation statistic is explicit:

- minimum
- median
- mean

### Window Inequality Decision

Djehuti can now make an explicit local measurement decision:

```text
max(lambda_min(epsilon), lambda_quantum(x_t)) <= lambda_max(delta)
```

If the inequality passes, the local measurement is allowed with a local calibration basis.

If it fails or calibration is missing, Djehuti returns a refused measured value instead of silently producing an unreliable local value.

### Refusal-Aware Energy Computation

Energy computation now refuses invalid input:

- refused measured values
- NaN values
- infinite values

This prevents invalid `m_eff`, velocity, or potential-energy inputs from flowing into `E(t)`.

### Typed Marginal Estimates

Djehuti can now produce marginal summaries from typed observations rather than string metadata.

This preserves the marginal-only reporting rule and avoids fabricating per-instance joint pairings.

### Delta Psi

Djehuti can compute `Delta Psi` across shared observable vector components.

This supports the 3-LLM interferometer direction at the measurement-record level, though full multi-model protocol orchestration remains future work.

### Structured Reports

Djehuti now has structured report items that preserve:

- name
- optional numeric value
- measurement basis
- sources
- assumptions
- refusal reason

The API exposes these reports from `/api/analyze` in addition to the dashboard-friendly metric rows.

### Forked Replication Planning

Djehuti can now produce provider-agnostic forked replication plans.

A plan contains separate task lists for:

- natural continuations
- shock trials

Shock planning is gated by calibration. If local calibration is missing or fails the Window Inequality, shock trial plans are marked refused instead of being silently scheduled as valid local measurements.

### Forked Replication Aggregation

Djehuti can aggregate completed natural and shock observations into independent marginal summaries.

The aggregation produces:

- natural velocity marginal
- perturbation velocity marginal
- effective mass marginal
- structured report items
- warnings that no natural/shock per-instance joint pairing has been synthesized

This implements the marginal-only reporting rule at the protocol-result level.

### Provider-Agnostic Execution Ports

Djehuti now defines provider-agnostic execution boundaries:

- `IPromptExecutor`
- `IShockPromptBuilder`
- `IAiConnection`
- `IDjehutiAnalyst`

These ports let protocol code describe and execute prompt submissions and analyst requests without depending on a specific provider, model host, or API.

No real provider adapter is implemented in the core. Tests use fake executors and fake AI connections so the protocol boundary remains deterministic. The API layer now includes a backend OpenAI Responses adapter for the embedded analyst.

The embedded Djehuti analyst uses the AI connection boundary differently from shock execution. It receives recorded app analysis context and a framework-grounded system prompt so it can help interpret measurements without claiming access to hidden model internals.

### Minimal Token-Edit Shock Construction

Djehuti includes a deterministic minimal token-edit shock builder.

It can generate candidate prompt edits by:

- deleting one token
- replacing one token
- inserting one candidate token

Candidates are scored by the selected text distance metric, and the minimal nonzero displacement candidate is selected.

This is the first implementation of the Note 4 minimal token-edit shock concept. It is intentionally simple and provider-independent.

### Shock Execution Boundary

Djehuti can execute a `ShockTrialPlan` through the provider-agnostic interfaces.

The result is one of:

- executed shock trial result
- refused shock execution
- failed shock execution

Refused shock plans short-circuit before builder or executor calls, preserving the calibration-before-measurement rule.

### Full Forked Replication Runner

Djehuti can now run a complete `ForkedReplicationPlan` through provider-agnostic ports.

The runner executes:

- natural continuation plans
- shock trial plans

It returns:

- successful natural observations
- successful shock observations
- natural failures
- shock refusals
- shock failures
- warnings

The successful observations feed directly into forked replication aggregation.

This completes the current pure-core loop:

```text
plan -> execute through ports -> collect results -> aggregate marginals
```

### Trajectory Geometry

Djehuti now has an observable-space trajectory geometry layer.

Implemented pieces:

- `TrajectoryPoint`
- discrete curvature over three consecutive points
- refusal behavior for missing or unusable shared coordinates
- `HermiteSegment`
- cubic Hermite interpolation over shared measured coordinates

Curvature is currently computed as a discrete geometric approximation over shared observable coordinates and is explicitly tagged with the isotropic embedding curvature approximation.

Hermite interpolation is treated as a contour-style diagnostic approximation. It preserves the assumption flag rather than presenting interpolated states as directly observed turns.

### Zeta4 And Formal Identities

Djehuti now has first-pass formal diagnostic scaffolding for:

- `zeta4`
- Identity 1 stability criterion
- Identity 2 cumulative leakage functional
- Identity 3 torsional accumulation

`zeta4` is currently computed as a four-component diagnostic norm over:

- `alpha`
- `beta`
- `gamma`
- `delta`

The formal identities are deliberately marked hypothesis-dependent. They preserve the coupling-hypothesis flags from the ISD framework rather than presenting the diagnostics as empirically validated laws.

Current diagnostic definitions:

- Identity 1: stability margin `alpha - v`
- Identity 2: cumulative leakage `sum(abs(delta))`
- Identity 3: torsional accumulation `sum(abs(tau))`, with `kappa` fallback while measured `tau` is not yet available

Missing or refused inputs produce refused measured values.

### Torsional Resistance And Attractor Events

Djehuti now has first-pass helpers for representing torsional resistance `tau`.

The core distinguishes three cases:

- measured escape-threshold tau
- qualitative tau estimate
- architecturally inherited tau estimate

A measured escape-threshold value is recorded as a direct observation when the escape threshold is positive and finite. Qualitative and architectural estimates are allowed, but they are marked hypothesis-dependent and carry explicit assumption flags. Invalid values are refused rather than coerced into ordinary measurements.

The protocol layer can also detect an attractor-approach signature from already-computed trajectory points. The diagnostic currently checks:

- Identity 1 stability margin below a configured maximum
- Identity 3 torsional accumulation above a configured minimum

When both thresholds pass, Djehuti emits an `AttractorEvent` with qualitative torsional-resistance status. This is intentionally not treated as proof of a latent basin. It is a reproducible external-behavior signature that can be stored, reviewed, and compared across runs.

The API analysis path now exports detected attractor events in `/api/analyze`. During analysis, Djehuti builds interior trajectory points with curvature-backed `kappa` coordinates, applies the attractor detector over local windows, saves the resulting events through the attractor-event storage port, and returns them in the response JSON.

The dashboard consumes those exported events as high-severity feature-finder markers. Each marker carries the event description, torsional-resistance value when available, torsional-resistance basis, and torsional-resistance kind.

## Still Remaining

The following are not complete yet:

- concrete provider adapters for actually administering shocks
- richer minimal token-edit shock search over provider tokenizers
- persistent execution orchestration and resumable run state
- production-grade `kappa`, `tau`, and `zeta4` computation
- empirically calibrated formal identity definitions
- persistent database-backed storage
- persistent database-backed attractor event storage
- dedicated attractor-event dashboard review surfaces
- additional AI provider adapters for the embedded analyst
- dashboard chat UI for the embedded analyst
- full structured export files

The important shift is that the core now has a safer protocol substrate. The remaining work can build on explicit calibration, refusal, marginal, and report semantics.
