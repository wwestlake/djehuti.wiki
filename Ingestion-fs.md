# Ingestion.fs

`Ingestion.fs` defines how observations enter Djehuti.

The core idea is that Djehuti does not need to know how an AI system was called. It receives normalized observations in sequence.

## Main Responsibility

This file defines:

- logical time
- data source identity
- normalized interaction records
- ingestion events
- ingestion summaries
- the `IDataSource` interface
- validation rules
- storage-backed ingestion functions

## Logical Time

Djehuti treats time as an integer sequence index:

```fsharp
LogicalTime 0
LogicalTime 1
LogicalTime 2
```

Wall-clock timestamps are optional. They are useful operational metadata, not the formal trajectory coordinate.

## Data Sources

A data source describes where observations came from:

- live provider
- replay file
- benchmark harness
- manual transcript
- message queue
- unknown source

The data source identity is preserved in turn metadata during ingestion.

## Interaction Record

An `InteractionRecord` is a normalized prompt-response observation:

```fsharp
{ SessionId = sessionId
  ModelId = modelId
  Clock = { SequenceIndex = LogicalTime 0; ObservedAt = None }
  Prompt = prompt
  Response = response
  Strategy = Natural
  Source = source }
```

This is the main input object for normal trajectory data.

## Ingestion Events

Ingestion events include:

- session start
- interaction observed
- shock trial observed
- calibration observed
- observable vector observed
- attractor event observed
- session end

The event stream makes ingestion extensible without coupling it to one file format.

## Validation

The ingestion layer currently checks:

- sequence index is not negative
- duplicate sequence index in a session is a conflict
- out-of-order sequence index is invalid
- forward gaps are reported but allowed
- missing sessions are auto-created

## Data Source Ingestion

Any `IDataSource` can be ingested:

```fsharp
Ingestion.ingestDataSource source cancellationToken
```

This is how JSON, replay files, and future live adapters all meet the same core.

## Related Pages

- [[Ingestion and Data Sources]]
- [[JsonInterop.fs|JsonInterop-fs]]
- [[Integer logical time|Integer-logical-time]]
