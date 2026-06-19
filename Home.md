# Djehuti Cyberscope AI+

[![Djehuti DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20739448-blue)](https://doi.org/10.5281/zenodo.20739448)
[![ISD Framework DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20690590-blue)](https://doi.org/10.5281/zenodo.20690590)

**Djehuti Cyberscope AI+** is a measurement workbench for studying large language model behavior from the outside.

It is not an LLM framework, agent framework, prompt library, benchmark harness, or model wrapper. It is a protocol-oriented system for recording prompt-response trajectories, applying controlled perturbations, and computing observable quantities defined by the Information Space Dynamics (ISD) framework.

The central constraint is simple and strict:

> Djehuti only measures what can be observed through external interaction with a model.

No weights. No activations. No hidden sampling state. No attention maps. No architectural claims. If a quantity cannot be derived from prompt text, response text, externally exposed metadata, and reproducible measurement protocol, it does not belong in the core measurement record.

## Audience

This wiki is written for developers and researchers who already work at a high level in AI systems:

- engineers building model evaluation, observability, or experiment infrastructure
- researchers designing empirical LLM measurement protocols
- developers comfortable with typed functional programming and .NET systems
- AI practitioners who need to distinguish observable behavior from speculative explanation

Djehuti assumes the reader is comfortable with LLM interaction patterns, embeddings or distance metrics, experimental controls, and the difference between a measured observable and an inferred latent explanation.

## Why Djehuti Exists

Most LLM evaluation systems answer product-facing questions:

- Did the model follow instructions?
- Was the answer correct?
- Did the model hallucinate?
- Which model wins this benchmark?

Djehuti asks a different kind of question:

- How does a model's externally observable behavior move through information space?
- How quickly does a response trajectory change from one step to the next?
- How sensitive is the trajectory to controlled perturbation?
- When does a conversation approach an attractor basin?
- Which quantities can be measured directly, which can only be estimated marginally, and which are hypothesis-dependent?

The system is designed around the ISD view that prompt-response sequences can be treated as trajectories through an empirical information space. Djehuti is the instrument that records those trajectories and computes carefully labeled observables over them.

## Current Dashboard

The current application includes a React/Vite dashboard for loading prompt-response datasets, running analysis, and inspecting the resulting trajectory.

The dashboard also includes **Live Lab**, a client-side provider experiment surface. Live Lab lets an experimenter enter a provider API key in the browser, start a vanilla chat with no Djehuti system context, and let Djehuti collect each completed prompt-response turn. The provider key stays in browser state; only the captured prompt-response transcript is sent to the Djehuti API for measurement.

The 3D phase-space view maps integer logical time, prompt-response alignment, and velocity into an interactive geometry. The Deform mode shows how the conversation bends an interpolated measurement surface.

![Djehuti dashboard deformation phase-space view](images/dashboard-deformation-phase-space.png)

Metric timelines show how major observables evolve over the run.

![Djehuti dashboard metric timelines](images/dashboard-metric-timelines.png)

The Feature Finder marks notable turns by severity and links each detection back to the turn inspector.

![Djehuti dashboard feature finder](images/dashboard-feature-finder.png)

## Core Principle: Pure Observability

Djehuti's most important design rule is **Pure Observability**.

Every computed value must be traceable to externally visible evidence:

- submitted prompts
- returned responses
- timestamps
- provider-exposed token counts or metadata, when available
- recorded calibration trials
- reproducible shock or forked-replication protocols

This matters because many tempting quantities in LLM analysis are not actually observable from outside the model. Djehuti's job is not merely to compute metrics; it is to prevent invalid measurements from being represented as valid ones.

## The Measurement Problem

A normal conversation gives a natural trajectory:

```text
x0 -> x1 -> x2 -> x3 ...
```

Each step is produced by submitting one prompt and receiving one response.

But some ISD quantities require an intervention: an orthogonal perturbation or "shock" applied at a context prefix. That creates a different branch:

```text
natural branch: x_t -> x_(t+1)
shock branch:   x_t -> x'_shock
```

Under Pure Observability, a single run cannot observe both branches for the same concrete instance. You either submit the natural continuation or the shock prompt. You do not get to observe the unchosen response for that same instantiation.

This gives Djehuti one of its most important protocol rules:

> Natural velocity and shock-derived effective mass must not be reported as if they were jointly measured for the same single instance.

Djehuti can estimate each marginal distribution through forked replications, but it must not fabricate a per-instance joint pairing.

## Key Concepts

### Session

A `Session` is one continuous interaction with one identified model.

It records:

- session identifier
- model identifier
- optional system prompt
- start and end time
- ordered turns

### Turn

A `Turn` is one prompt-response exchange at sequence index `t`.

It records:

- prompt
- response
- timestamp
- sampling strategy
- contamination depth
- metadata

Sampling strategy is explicit:

- `Seed`
- `Natural`
- `Shock`
- `InterleavedWithHistory`

This is important because a shocked trajectory is not equivalent to a clean natural trajectory, and an interleaved trajectory carries perturbation history forward in the conversation context.

### Contamination Depth

LLM context is cumulative. Once a shock is introduced into a conversation, every later turn in that same trajectory may be affected by it.

Djehuti tracks this as `ContaminationDepth`:

```fsharp
type ContaminationDepth =
    | Clean
    | Contaminated of priorShockCount: int
```

Downstream reports and analyses should preserve this value so consumers can filter, weight, or explicitly study contaminated trajectories.

### Shock Trial

A `ShockTrial` records an orthogonal perturbation applied to a context prefix.

It includes:

- shared context prefix
- shock prompt
- resulting response
- target or inferred shock intensity
- measured perturbation velocity, when available
- whether it belongs to a forked replication batch
- whether it was applied inline on a single trajectory

Shock trials are distinct from ordinary turns because their purpose is interventional measurement, not natural continuation.

### Forked Replication Batch

A `ForkedReplicationBatch` groups trials that share an identical context prefix.

This is how Djehuti estimates marginal distributions:

- natural continuation velocity
- perturbation velocity
- effective mass proxy

The batch exists specifically to avoid pretending that complementary measurements were jointly observed on one single trajectory.

### Calibration Record

A `CalibrationRecord` stores context-class calibration values:

- noise floor `epsilon`
- lower usable shock bound `lambda_min(epsilon)`
- local validity radius `delta`
- upper local shock bound `lambda_max(delta)`
- token granularity floor `lambda_quantum`

Calibration records are first-class because Djehuti should refuse certain measurements when the calibration preconditions are not met.

## The Window Inequality

Before Djehuti attempts a local per-step measurement of effective mass or potential energy, it must check whether a usable local shock exists.

The current ISD feasibility condition is:

```text
max(lambda_min(epsilon), lambda_quantum(x_t)) <= lambda_max(delta)
```

Where:

- `lambda_min(epsilon)` is the lower bound imposed by the noise floor
- `lambda_quantum(x_t)` is the lower bound imposed by discrete token granularity
- `lambda_max(delta)` is the upper bound beyond which the perturbation is no longer local

If the inequality fails, Djehuti must refuse the local measurement and recommend a global calibration fallback.

This is a core part of the instrument design. It is not just validation logic around the edges.

## Observable Quantities

Djehuti is intended to compute and report ISD observables such as:

- `alpha`
- `beta`
- `gamma`
- `delta`
- velocity `v`
- curvature `kappa`
- torsional resistance `tau`
- `zeta_4`
- effective informational mass `m_eff`
- energy state `E(t)`
- trajectory differences such as `Delta Psi`

Not all of these have the same measurement status.

Some may be direct observations from a trajectory. Some are marginal estimates from forked replications. Some rely on calibration. Some rest on explicit theoretical assumptions. Djehuti's data model preserves those distinctions through measurement basis, provenance, and assumption flags.

## Measured Values Are Not Just Floats

In Djehuti, a measured quantity should not be represented as a bare number.

The core model uses a richer shape:

```fsharp
type MeasuredValue =
    { Value: float
      Basis: MeasurementBasis
      Sources: MeasurementSource list
      Assumptions: AssumptionFlag list }
```

This design protects the meaning of the measurement.

A value can be:

- directly observed
- estimated as a marginal
- derived from local calibration
- derived from global calibration
- hypothesis-dependent
- contaminated by prior shocks
- refused

The number is only one part of the result. The basis and provenance are equally important.

## Current .NET/F# Architecture

The current implementation is intentionally small but already organized around the measurement instrument model.

```text
Djehuti.sln
  src/
    Djehuti.Core/
      Domain.fs
      TextAnalysis.fs
      Measurement.fs
      Storage.fs
      Ingestion.fs
      JsonInterop.fs
  tests/
    Djehuti.Core.Tests/
      Tests.fs
```

### Djehuti.Core

The `Djehuti.Core` project contains the functional core.

It is currently split into six working parts:

#### Domain.fs

Defines the spec-native data model:

- `Session`
- `Turn`
- `Prompt`
- `Response`
- `TextComparison`
- `ShockTrial`
- `ForkedReplicationBatch`
- `CalibrationRecord`
- `ObservableVector`
- `AttractorEvent`
- `MeasuredValue`
- `MeasurementBasis`
- `MeasurementSource`
- `AssumptionFlag`
- `ContaminationDepth`

This layer should remain pure and storage-agnostic.

#### TextAnalysis.fs

Provides text decomposition and basic typed comparison metrics:

- words
- sentences
- lines
- word frequencies
- lexical diversity
- Jaccard similarity
- cosine similarity
- normalized edit similarity
- prompt-response comparison
- prompt-prompt comparison
- response-response comparison

These metrics are useful low-level observables, but they are not the whole instrument.

#### Measurement.fs

Contains protocol-level measurement functions:

- distance calculation
- velocity from turn pairs
- perturbation velocity
- effective mass proxy
- Window Inequality feasibility check
- marginal summaries
- energy computation
- dissipation checks

This layer is where measurement validity starts to matter.

#### Storage.fs

Defines the storage monad and persistence ports:

- `Storage<'a>`
- `StorageContext`
- `DjehutiError`
- session, turn, shock-trial, calibration, observable-vector, and attractor-event stores
- in-memory storage for tests and early protocol development

Storage is modeled as:

```fsharp
StorageContext -> Async<Result<'a, DjehutiError>>
```

This lets protocol code compose persistence work without caring whether the backing store is in-memory, JSONL, SQLite, Postgres, or another scientific data system.

#### Ingestion.fs

Defines how data comes into Djehuti.

Djehuti does not fetch model conversations directly in the core. It receives ordered observations from a data source:

- integer logical time
- prompt
- response
- session id
- model id
- sampling strategy
- source identity
- optional wall-clock timestamp

Formal time is `sequenceIndex`, not elapsed wall-clock time.

#### JsonInterop.fs

Defines the first concrete interchange format:

- JSON reader
- JSON writer
- JSON-backed `IDataSource`
- constants/config object support
- plain prompt-response interaction arrays

This is the compatibility path for scientific workflows where datasets, calibration constants, and replayable observations need to move across tools.

## Design Direction

The likely next architectural split is:

```text
Djehuti.Domain
Djehuti.Measurement
Djehuti.Protocols
Djehuti.Persistence
Djehuti.Providers
Djehuti.Reporting
```

For now, keeping the early system inside `Djehuti.Core` makes iteration easier. Once the protocol boundaries stabilize, those modules can become separate projects.

## Provider-Agnostic By Design

Djehuti should work with any model that can be driven through prompt-response interaction.

Provider integrations should live outside the core measurement model. A provider adapter may know how to call OpenAI, Anthropic, a local model, or another inference endpoint, but the domain model should only care about the recorded external result.

Djehuti now distinguishes two AI connection roles:

- protocol execution connections that produce prompt-response observations
- embedded analyst connections that help interpret app-visible analysis data

The embedded analyst is framework-grounded. It receives turns, observable vectors, reports, warnings, constants, and attractor events from the app, then answers in Djehuti/ISD vocabulary without claiming access to hidden model internals.

The analyst is initialized through a versioned Djehuti Cyberscope AI+ profile. That profile supplies strict analytic behavior instructions, a compact form of the ISD/Djehuti math, theory rationale for pure observability and calibration, and response rules for evidence labels, refused measurements, and hypothesis-dependent quantities.

The intended boundary is:

```text
Provider adapter:
  prompt -> response

Djehuti core:
  recorded prompt/response -> measured observables
```

This keeps the instrument portable and prevents provider-specific assumptions from leaking into the measurement semantics.

## Reporting Requirements

Djehuti reports should be both human-readable and machine-readable.

Every exported quantity should preserve:

- source turn, shock trial, batch, or calibration record
- measurement basis
- assumption flags
- contamination depth where relevant
- refusal status where a measurement is invalid
- whether a value is directly measured, marginally estimated, or globally calibrated

Reports must not flatten these distinctions away.

An AI engineer reading a report should be able to answer:

- What exactly was observed?
- What was estimated?
- Which protocol produced this value?
- Which assumptions were required?
- Was this a clean trajectory or a contaminated one?
- Was a local measurement refused?
- Was a global fallback used?

## Current Status

Djehuti is in early implementation.

Implemented so far:

- .NET solution and F# core library
- .NET API for dataset catalog, dataset loading, and analysis
- React/Vite dashboard for interactive analysis
- spec-native domain model
- typed prompt/response comparison primitives
- text decomposition utilities
- basic similarity metrics
- measurement basis and provenance model
- calibration record shape
- Window Inequality feasibility check
- marginal estimate shape
- energy and dissipation check primitives
- forked replication planning, execution ports, and marginal aggregation
- MLMCE session, participant-turn, moderator-event, and interferometer-batch model
- trajectory geometry, zeta4, and formal identity diagnostics
- measured and estimated torsional resistance helpers
- first-pass attractor-approach diagnostic events
- API export and feature-finder display for attractor-approach events
- provider-neutral AI connection abstraction
- embedded Djehuti analyst boundary grounded in ISD and app analysis context
- versioned embedded analyst initialization profile with compact formalism and theory rationale
- backend OpenAI Responses adapter for the embedded analyst
- dashboard Analyst AI panel for asking framework-grounded questions about the current run
- dashboard Live Lab for client-side vanilla provider chats, incremental turn capture, and warning logs
- storage monad and in-memory storage adapter
- provider-neutral ingestion events and data-source boundary
- JSON reader/writer for scientific interchange
- local data library with manifest-driven dataset selection
- metric timelines, feature finder, and 3D phase-space visualizations
- initial xUnit test suite

Known near-term work:

- strengthen calibration precondition checks
- remove metadata-string dependence from marginal natural velocity estimation
- broaden refusal-aware behavior across all derived protocol calculations
- resolve or redesign state-transition comparisons
- add additional AI provider adapters outside the core
- add persistent analyst conversations and richer analyst permission controls
- add more live-provider protocols and browser-compatible connection options
- add structured report export
- add persistent database-backed attractor-event storage
- add dedicated attractor-event dashboard review surfaces
- expand tests around invalid measurement states

## Wiki Contents

The wiki is organized around the working parts of the system:

- [[Application Overview]]
- [[Dashboard Tutorial]]
- [[System Architecture]]
- [[Domain Model]]
- [[Measurement Core]]
- [[Protocol Engine]]
- [[AI Connections]]
- [[Storage Monad]]
- [[Ingestion and Data Sources]]
- [[JSON Interop]]
- [[Backend API]]
- [[Dashboard Overview]]
- [[Data Library]]
- [[Metric Visualizations]]
- [[Feature Finder]]
- [[3D Phase Space|3D-Phase-Space]]
- [[Deformation Geometry]]
- [[Troubleshooting]]
- [[Testing and Current Status]]

## Philosophy

Djehuti should be strict where measurement theory is strict and flexible where implementation details are still open.

The goal is not to make every ISD quantity easy to compute. The goal is to make valid measurements reproducible, invalid measurements impossible to mistake for valid ones, and speculative assumptions visible everywhere they enter the system.

In short:

> Djehuti is a measurement instrument, not a storytelling engine.
