# Ingestion And Data Sources

Djehuti separates data acquisition from data ingestion.

The core does not need to know how prompt-response pairs were obtained. They may come from a live model adapter, a replay file, a benchmark harness, a manual transcript, a message queue, or a future UI.

Once they reach Djehuti, they enter through a normalized ingestion boundary.

## Core Principle

> Djehuti receives observations. It does not fetch conversations in the core.

This keeps provider details out of the measurement model.

## Logical Time

Formal time is an integer sequence index:

```fsharp
type LogicalTime =
    | LogicalTime of int
```

Djehuti may carry wall-clock timestamps, but they are optional:

```fsharp
type ObservationClock =
    { SequenceIndex: LogicalTime
      ObservedAt: DateTimeOffset option }
```

This matches the ISD framing where time is a discrete step index over observed interactions.

## Data Source Identity

Each imported observation carries source identity:

```fsharp
type DataSourceDescriptor =
    { Id: DataSourceId
      Kind: DataSourceKind
      Name: string
      Metadata: Map<string, string> }
```

Current source kinds:

```fsharp
type DataSourceKind =
    | LiveProvider
    | ReplayFile
    | BenchmarkHarness
    | ManualTranscript
    | MessageQueue
    | UnknownSource of string
```

The source descriptor is preserved during ingestion so reports can answer where an observation came from.

## Interaction Record

The primary normalized data object is:

```fsharp
type InteractionRecord =
    { TurnId: TurnId
      SessionId: SessionId
      ModelId: ModelId
      Clock: ObservationClock
      Prompt: Prompt
      Response: Response
      Strategy: SamplingStrategy
      PriorShockCount: int
      Source: DataSourceDescriptor
      Metadata: Map<string, string> }
```

This represents one externally observed prompt-response pair.

## Ingestion Events

Data enters as events:

```fsharp
type IngestionEvent =
    | SessionStarted of Session
    | InteractionObserved of InteractionRecord
    | ShockTrialObserved of ShockTrial
    | ForkedReplicationBatchObserved of ForkedReplicationBatch
    | CalibrationObserved of CalibrationRecord
    | ObservableVectorObserved of ObservableVector
    | AttractorEventObserved of AttractorEvent
    | SessionEnded of SessionId * endedAt: DateTimeOffset option
```

This lets one stream carry raw observations, calibration data, and higher-level measurement records.

## Data Source Interface

```fsharp
type IDataSource =
    abstract Descriptor: DataSourceDescriptor
    abstract Read: CancellationToken -> IAsyncEnumerable<IngestionEvent>
```

This boundary works for:

- JSON files
- live adapters
- replay logs
- queues
- test fixtures
- future import formats

## Ingestion Validation

The ingestion layer currently enforces:

- logical time must not be negative
- duplicate sequence indexes in a session are conflicts
- out-of-order sequence indexes are validation failures
- forward gaps are allowed but reported
- source identity is copied into turn metadata
- missing sessions are auto-created from interaction records

## Summary

`IngestionSummary` reports what happened during ingestion:

```fsharp
type IngestionSummary =
    { SessionsStarted: int
      InteractionsObserved: int
      ShockTrialsObserved: int
      ForkedReplicationBatchesObserved: int
      CalibrationsObserved: int
      ObservableVectorsObserved: int
      AttractorEventsObserved: int
      SessionsEnded: int
      Gaps: IngestionGap list }
```

This makes imports auditable and useful for scientific replay.
