# Storage Monad

Djehuti uses a storage monad to keep persistence composable without committing the core to a specific database.

The current implementation is in `Storage.fs`.

## Shape

The central type is:

```fsharp
type Storage<'a> =
    | Storage of (StorageContext -> Async<StorageResult<'a>>)
```

Where:

```fsharp
type StorageResult<'a> = Result<'a, DjehutiError>
```

This is Reader + Async + Result:

- Reader: access configured stores and services through `StorageContext`
- Async: support IO
- Result: preserve typed errors

## Why A Monad Here

Djehuti's storage is not incidental persistence. It is part of auditability.

Protocol operations need to:

- save turns
- retrieve calibration records
- append shock trials
- load observable vectors
- preserve provenance
- stop on validation errors

The storage monad gives protocol code a single composition model for those operations.

## Errors

```fsharp
type DjehutiError =
    | NotFound of entity: string * id: string
    | Conflict of entity: string * id: string * reason: string
    | ValidationFailure of message: string
    | StorageFailure of message: string
```

Errors short-circuit the computation expression.

## Context

```fsharp
type StorageContext =
    { Sessions: ISessionStore
      Turns: ITurnStore
      ShockTrials: IShockTrialStore
      ForkedReplicationBatches: IForkedReplicationBatchStore
      CalibrationRecords: ICalibrationRecordStore
      ObservableVectors: IObservableVectorStore
      AttractorEvents: IAttractorEventStore
      Clock: unit -> DateTimeOffset }
```

The context is the dependency bundle for storage-backed protocol work.

## Store Ports

The current ports are:

- `ISessionStore`
- `ITurnStore`
- `IShockTrialStore`
- `IForkedReplicationBatchStore`
- `ICalibrationRecordStore`
- `IObservableVectorStore`
- `IAttractorEventStore`

These are interfaces, not storage-engine decisions.

## Computation Expression

The storage computation expression allows:

```fsharp
storage {
    do! StorageOps.saveTurn turn
    let! loaded = StorageOps.getTurn turn.Id
    return loaded
}
```

This reads like a normal workflow while still carrying context, async execution, and typed failure.

## In-Memory Adapter

`InMemoryStorage.createContext` provides a working in-memory implementation.

It is used for:

- unit tests
- protocol design
- early experiments
- avoiding premature database selection

## Future Storage Backends

Likely future backends:

- JSONL for append-only scientific logs
- SQLite for local reproducible runs
- Postgres for multi-user or service deployment
- object storage for large replay datasets

Those should implement the store ports without changing the domain or protocol semantics.
