# Data Library

The data library stores reusable prompt-response datasets for local analysis.

It currently lives in:

```text
data/
  datasets/
    manifest.json
    *.json
```

## Manifest

`manifest.json` tells the API and dashboard which datasets are available.

Example:

```json
[
  {
    "id": "descartes-synthetic-partial",
    "name": "Descartes synthetic run",
    "description": "Partial import from a larger simulated run.",
    "file": "descartes-synthetic-partial.json",
    "sourceKind": "prompt-response-log",
    "turnCount": 154,
    "declaredTurnCount": 2000,
    "status": "partial"
  }
]
```

## Dataset Status

Recommended status values:

- `complete`: the dataset is whole and ready for analysis
- `partial`: the dataset is valid but known to be incomplete
- `draft`: the dataset is being edited
- `invalid`: the dataset is retained for debugging but should not be used as normal input

## Dataset Files

Each dataset file should follow the JSON scientific interchange shape described in [[JSON Interop]].

At minimum, a dataset needs:

- source metadata
- constants/config object
- ordered interactions

## Why Keep Data Local?

The local data library makes repeatable analysis easier:

- known datasets can be loaded from the dashboard
- examples can be tested without pasting large JSON
- partial imports can be marked honestly
- scientific workflows can share data as files

## Adding A Dataset

1. Add a new `.json` file under `data/datasets`.
2. Add an entry to `data/datasets/manifest.json`.
3. Restart or refresh the API if needed.
4. Reload the dashboard.
5. Select the dataset and click **Load Data**.

The dashboard does not automatically infer datasets from files. The manifest is the source of truth.
