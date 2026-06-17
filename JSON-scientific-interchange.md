# JSON Scientific Interchange

JSON is Djehuti's first compatibility format for scientific workflows.

The goal is not to make the most compact storage format. The goal is to make data easy to generate, inspect, exchange, replay, and archive.

## Why JSON

JSON works well across:

- F#
- Python
- JavaScript
- R
- notebooks
- command-line tools
- lab archives
- Git repositories

It is not the only format Djehuti may support, but it is a practical first standard.

## Dataset Shape

```json
{
  "source": {
    "id": "source-1",
    "kind": "replay-file",
    "name": "experiment replay"
  },
  "constants": {
    "distanceMetric": "cosine",
    "epsilon": 0.01
  },
  "interactions": [
    {
      "sessionId": "s1",
      "modelId": "model-a",
      "sequenceIndex": 0,
      "prompt": "Define entropy.",
      "response": "Entropy measures uncertainty."
    }
  ]
}
```

## Constants And Configuration

The `constants` object can carry protocol settings or calibration values:

- selected distance metric
- epsilon estimate
- aggregation statistic
- context class label
- run parameters

These are preserved as structured JSON values rather than flattened into strings.

## Data Source Connection

`JsonDataSource` lets JSON plug directly into ingestion:

```fsharp
let source = JsonDataSource(json) :> IDataSource
let ingest = Ingestion.ingestDataSource source cancellationToken
```

## What JSON Is Not

The JSON file is not meant to encode hidden model internals.

It should contain externally observable data and explicit configuration:

- prompt text
- response text
- sequence index
- optional timestamp
- sampling strategy
- source metadata
- constants

## Related Pages

- [[JsonInterop.fs|JsonInterop-fs]]
- [[JSON Interop]]
- [[Ingestion.fs|Ingestion-fs]]
