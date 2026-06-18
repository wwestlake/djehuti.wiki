# Application Overview

Djehuti currently has two working application layers around the F# core:

- a .NET API that exposes dataset and analysis endpoints
- a React dashboard that lets a user load JSON data, run analysis, and inspect visualizations

The application is still an instrument workbench, not a polished product. Its purpose is to make prompt-response trajectories observable, inspectable, and testable while the measurement formalism evolves.

## Runtime Shape

```text
data/datasets/*.json
  -> Djehuti.Api
  -> Djehuti.Core
  -> JSON analysis DTO
  -> Djehuti.Dashboard
  -> tables, timelines, feature rail, 3D views
```

The dashboard does not call an AI provider. It receives already-recorded prompt-response data. This preserves the architectural boundary:

> Djehuti measures observations; it does not require knowledge of how the observations were acquired.

## Main Projects

```text
src/
  Djehuti.Core/
  Djehuti.Api/
  Djehuti.Dashboard/
data/
  datasets/
tests/
  Djehuti.Core.Tests/
```

### Djehuti.Core

The F# measurement core. It defines the domain model, ingestion protocol, JSON interop, storage abstraction, and measurement primitives.

### Djehuti.Api

The HTTP boundary used by the dashboard. It loads datasets, runs analysis, and returns compact DTOs for visualization.

### Djehuti.Dashboard

The React/Vite frontend. It provides the interactive workbench: JSON input, dataset loading, metric summaries, tables, feature detection, and 3D geometry.

### data/datasets

The local dataset library. It stores reusable JSON datasets and a manifest that makes them visible in the dashboard selector.

## Current User Workflow

1. Start the API.
2. Start the dashboard.
3. Load a dataset or paste JSON.
4. Run analysis.
5. Inspect metrics, feature detections, and geometry views.
6. Use results to refine datasets, protocols, or measurements.

## Design Intent

The application exists to make the instrument tangible:

- developers can see whether ingestion is working
- researchers can inspect metric behavior over logical time
- protocol designers can find suspicious or interesting turns
- visualization work can reveal structure not obvious in raw tables

The UI should be treated as a scientific cockpit. It is not merely decorative; every view should correspond to a measurable or protocol-relevant object.
