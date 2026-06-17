# System Architecture

Djehuti is organized as a measurement instrument with a small F# functional core.

The current implementation lives in one .NET library, `Djehuti.Core`, but the internal structure already follows the boundaries expected of a larger system:

```text
Djehuti.Core
  Domain.fs
  TextAnalysis.fs
  Measurement.fs
  Storage.fs
  Ingestion.fs
  JsonInterop.fs
```

The guiding architectural rule is:

> Djehuti receives observations. It does not require knowledge of how those observations were acquired.

Provider adapters, replay tools, benchmark harnesses, notebooks, and future UIs can all feed the same ingestion boundary.

## Layer Responsibilities

### Domain

`Domain.fs` defines the stable vocabulary of the instrument:

- sessions
- turns
- prompts
- responses
- shock trials
- forked replication batches
- calibration records
- observable vectors
- measured values
- provenance
- assumption flags
- contamination depth

This layer should remain pure, storage-agnostic, and provider-agnostic.

### Text Analysis

`TextAnalysis.fs` decomposes text into low-level features and computes basic comparison metrics:

- word counts
- sentence counts
- line counts
- word frequencies
- lexical diversity
- Jaccard similarity
- cosine similarity
- normalized edit similarity

These are useful primitives, but they are not the entire measurement protocol.

### Measurement

`Measurement.fs` contains protocol-level calculations:

- distance
- velocity
- perturbation velocity
- effective mass proxy
- Window Inequality feasibility
- marginal summaries
- energy states
- dissipation checks

This layer is where measurement validity starts becoming explicit.

### Storage

`Storage.fs` defines the storage monad and persistence ports. It lets protocol code compose storage operations without knowing the backing store.

The current shape is:

```fsharp
StorageContext -> Async<Result<'a, DjehutiError>>
```

This is effectively Reader + Async + Result:

- Reader for dependency/context access
- Async for IO
- Result for typed failure

### Ingestion

`Ingestion.fs` defines the boundary where data enters Djehuti.

The input model is an ordered stream of events:

- session started
- interaction observed
- shock trial observed
- calibration observed
- observable vector observed
- attractor event observed
- session ended

The most important event today is `InteractionObserved`, which carries a normalized prompt-response pair at an integer logical time.

### JSON Interop

`JsonInterop.fs` is the first concrete interchange tool.

It provides:

- a JSON reader
- a JSON writer
- a JSON-backed `IDataSource`
- constants/config object support
- compatibility with scientific workflows

## Current Flow

```text
JSON / replay / external source
  -> IDataSource
  -> IngestionEvent stream
  -> Ingestion validation
  -> Storage<'a>
  -> Djehuti.Core records
  -> Measurement functions
  -> reports / exports
```

## What Is Deliberately Not In Core Yet

The core does not yet contain:

- provider API clients
- database-specific persistence
- UI code
- benchmark-specific adapters
- notebook-specific logic
- direct model invocation

Those should attach at the boundary, not leak into the measurement semantics.

## Future Split

As the system grows, the likely project split is:

```text
Djehuti.Domain
Djehuti.Measurement
Djehuti.Protocols
Djehuti.Persistence
Djehuti.Json
Djehuti.Providers
Djehuti.Reporting
```

For now, one library keeps early iteration fast while the core concepts settle.
