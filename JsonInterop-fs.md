# JsonInterop.fs

`JsonInterop.fs` implements Djehuti's first concrete scientific interchange format.

It reads and writes plain JSON datasets and exposes JSON data as an `IDataSource`.

## Main Responsibility

This file provides:

- JSON dataset parser
- JSON dataset writer
- constants/config object support
- JSON-backed data source
- conversion from JSON interactions to ingestion events

## Dataset Shape

The standard shape is:

```json
{
  "source": {},
  "constants": {},
  "interactions": []
}
```

This is deliberately simple so notebooks, scripts, and other languages can produce it easily.

## Constants

The `constants` object supports real JSON values:

```json
{
  "distanceMetric": "cosine",
  "epsilon": 0.01,
  "strictWindowCheck": true,
  "labels": ["calibration", "smoke"]
}
```

In F#, constants are represented as `JsonValue`, preserving strings, numbers, booleans, arrays, objects, and nulls.

## Interactions

Each interaction contains at minimum:

- `sessionId`
- `modelId`
- `sequenceIndex`
- `prompt`
- `response`

Optional fields include ids, timestamp, strategy, prior shock count, and metadata.

## Reader

Typical usage:

```fsharp
let dataSet = JsonInterop.readDataSetFromFile "run.json"
let events = JsonInterop.eventsFromDataSet dataSet
```

## Writer

Typical usage:

```fsharp
let json = JsonInterop.writeDataSetToString dataSet
JsonInterop.writeDataSetToFile "run.out.json" dataSet
```

## JSON Data Source

`JsonDataSource` connects JSON directly to ingestion:

```fsharp
let source = JsonDataSource(json) :> IDataSource
let operation = Ingestion.ingestDataSource source cancellationToken
```

## Current Limits

Malformed JSON currently raises parser exceptions for some required fields. A later version may wrap parse failures in `DjehutiError` so import errors use the same typed error flow as storage and ingestion.

## Related Pages

- [[JSON Interop]]
- [[Ingestion.fs|Ingestion-fs]]
- [[JSON scientific interchange|JSON-scientific-interchange]]
