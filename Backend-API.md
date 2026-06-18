# Backend API

`Djehuti.Api` is the HTTP surface used by the dashboard.

It is intentionally small. The API does not run model calls or manage provider credentials. It reads local datasets, invokes the F# core, and returns analysis results.

## Default Address

During development the API runs at:

```text
http://localhost:5087
```

The dashboard development server proxies `/api` requests to that address.

## Endpoints

### GET /api/health

Returns a simple health response.

Use this to confirm that the backend is alive before debugging the dashboard.

Example:

```text
GET http://localhost:5087/api/health
```

Expected response:

```text
ok
```

### GET /api/datasets

Returns the dataset catalog from `data/datasets/manifest.json`.

The dashboard uses this endpoint to populate the dataset selector.

Each catalog item includes:

- `id`
- `name`
- `description`
- `file`
- `sourceKind`
- `turnCount`
- `declaredTurnCount`
- `status`

### GET /api/datasets/{id}

Returns the raw JSON for one dataset in the local dataset library.

The dashboard uses this when the user clicks **Load Data**.

### POST /api/analyze

Runs the current JSON dataset through Djehuti analysis.

The request body is:

```json
{
  "datasetJson": "{...raw dataset JSON...}"
}
```

The response includes:

- `summary`
- `turns`
- `velocities`
- `constants`
- `warnings`

## Analysis Output

The dashboard consumes turn-level metrics such as:

- prompt word count
- response word count
- word-count delta
- shared word count
- prompt-response cosine similarity
- Jaccard similarity
- edit similarity
- velocity from previous turn
- strategy
- contamination depth

This output is deliberately presentation-friendly. It is not a replacement for the richer F# domain model.

## Boundary Rule

The API is allowed to orchestrate:

- dataset lookup
- JSON parsing
- ingestion
- measurement calculation
- DTO shaping

It should not become:

- a provider adapter
- a database-specific protocol layer
- a place for hidden measurement assumptions
- a place where speculative interpretation is relabeled as observation
