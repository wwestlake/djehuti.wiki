# JSON Interop

JSON is the first concrete interchange format for Djehuti.

It is intended for compatibility with scientific workflows: files should be easy to inspect, generate, archive, replay, diff, and exchange across languages.

The implementation is in `JsonInterop.fs`.

## Dataset Shape

A Djehuti JSON dataset has three top-level parts:

```json
{
  "source": {},
  "constants": {},
  "interactions": []
}
```

## Source

The `source` object identifies where the data came from:

```json
{
  "source": {
    "id": "json-source",
    "kind": "replay-file",
    "name": "lab replay",
    "metadata": {
      "instrument": "djehuti"
    }
  }
}
```

Supported source kinds:

- `live-provider`
- `replay-file`
- `benchmark-harness`
- `manual-transcript`
- `message-queue`
- any other string as an unknown source kind

## Constants

The `constants` object carries configuration, calibration constants, run-level settings, or protocol knobs:

```json
{
  "constants": {
    "distanceMetric": "cosine",
    "epsilon": 0.01,
    "strictWindowCheck": true,
    "labels": ["calibration", "smoke"]
  }
}
```

Djehuti preserves constants as a general JSON value model:

```fsharp
type JsonValue =
    | JsonNull
    | JsonString of string
    | JsonNumber of float
    | JsonBoolean of bool
    | JsonArray of JsonValue list
    | JsonObject of Map<string, JsonValue>
```

This avoids forcing all scientific configuration into string metadata.

## Interactions

The `interactions` array contains ordered prompt-response observations:

```json
{
  "interactions": [
    {
      "turnId": "turn-0",
      "sessionId": "session-1",
      "modelId": "model-a",
      "sequenceIndex": 0,
      "observedAt": "2026-06-17T12:00:00Z",
      "promptId": "prompt-0",
      "prompt": "Define entropy.",
      "responseId": "response-0",
      "response": "Entropy measures uncertainty.",
      "strategy": "natural",
      "priorShockCount": 0,
      "metadata": {
        "run": "A"
      }
    }
  ]
}
```

Required fields:

- `sessionId`
- `modelId`
- `sequenceIndex`
- `prompt`
- `response`

Optional fields:

- `turnId`
- `observedAt`
- `promptId`
- `responseId`
- `strategy`
- `priorShockCount`
- `metadata`

If omitted:

- `turnId` defaults to `turn-{sequenceIndex}`
- `promptId` defaults to `prompt-{sequenceIndex}`
- `responseId` defaults to `response-{sequenceIndex}`
- `strategy` defaults to `natural`
- `priorShockCount` defaults to `0`

## Strategy Values

Supported JSON strategy strings:

- `natural`
- `shock`
- `interleaved-with-history`

## Reader

```fsharp
JsonInterop.readDataSetFromString json
JsonInterop.readDataSetFromFile path
JsonInterop.eventsFromString json
```

The reader parses JSON into:

```fsharp
type JsonInteractionDataSet =
    { Source: DataSourceDescriptor
      Constants: Map<string, JsonValue>
      Interactions: InteractionRecord list }
```

The interactions can then become `InteractionObserved` ingestion events.

## Writer

```fsharp
JsonInterop.writeDataSetToString dataSet
JsonInterop.writeDataSetToFile path dataSet
```

The writer emits the same compatible dataset shape.

## JSON Data Source

`JsonDataSource` implements `IDataSource`:

```fsharp
let source = JsonDataSource(json) :> IDataSource
```

This means JSON can feed the same ingestion pipeline as live or replay sources:

```fsharp
Ingestion.ingestDataSource source cancellationToken
```

## Design Notes

The JSON format is deliberately plain:

- no provider-specific envelope
- no dependency on wall-clock timing
- no requirement for token-level data
- no model-internal state
- constants preserved as real JSON values
- interactions ordered by integer logical time

This makes it suitable for notebooks, scripts, repositories, lab archives, and cross-language scientific tooling.
