# Storage.fs

`Storage.fs` defines the persistence boundary for Djehuti.

The file does not choose a database. Instead, it defines a storage monad, store interfaces, typed errors, and an in-memory implementation for tests and early development.

## Main Responsibility

`Storage.fs` lets protocol code compose persistence operations without caring where the data lives.

The core type is:

```fsharp
StorageContext -> Async<Result<'a, DjehutiError>>
```

This gives Djehuti:

- context/dependency access
- async IO
- typed error handling

## Storage Context

The context contains store ports:

- sessions
- turns
- shock trials
- forked replication batches
- calibration records
- observable vectors
- attractor events

It also carries a clock function.

## Computation Expression

The `storage { ... }` computation expression lets workflows read cleanly:

```fsharp
storage {
    do! StorageOps.saveTurn turn
    let! loaded = StorageOps.getTurn turn.Id
    return loaded
}
```

If an operation returns `Error`, later operations do not run.

## In-Memory Storage

`InMemoryStorage.createContext` creates a complete in-memory storage context.

This is useful for:

- tests
- examples
- protocol development
- avoiding premature database decisions

## Future Backends

Likely future implementations:

- JSONL append-only logs
- SQLite local experiment store
- Postgres service store
- object storage for larger replay archives

These should implement the same ports.

## Related Pages

- [[Storage Monad]]
- [[Ingestion.fs|Ingestion-fs]]
- [[JSON Interop]]
