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

These ports let protocol code describe and execute prompt submissions without depending on a specific provider, model host, or API.

No real provider adapter is implemented in the core. Tests use fake executors so the protocol boundary remains deterministic.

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

## Still Remaining

The following are not complete yet:

- concrete provider adapters for actually administering shocks
- richer minimal token-edit shock search over provider tokenizers
- persistent execution orchestration for forked replication batches
- full `kappa`, `tau`, and `zeta4` computation
- formal identities 1, 2, and 3
- cubic Hermite interpolation and contour diagnostics
- attractor event detection
- persistent database-backed storage
- full structured export files

The important shift is that the core now has a safer protocol substrate. The remaining work can build on explicit calibration, refusal, marginal, and report semantics.
