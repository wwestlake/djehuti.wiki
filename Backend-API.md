# Backend API

`Djehuti.Api` is the HTTP surface used by the dashboard.

It is intentionally small. Most endpoints read local datasets, invoke the F# core, and return analysis results. The embedded analyst endpoint can call OpenAI from the backend when `OPENAI_API_KEY` is configured.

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
- `reports`
- `attractorEvents`
- `warnings`

### POST /api/analyst/ask

Asks the embedded Djehuti analyst to interpret a dataset.

The request body is:

```json
{
  "datasetJson": "{...raw dataset JSON...}",
  "question": "Where does this conversation start to drift?",
  "model": "",
  "temperature": 0.1,
  "maxOutputTokens": 900
}
```

The backend rebuilds the Djehuti analysis context, packages turns, observable vectors, reports, constants, warnings, and attractor events as evidence, and sends that context through the configured AI connection.

Configuration:

```text
OPENAI_API_KEY=...
DJEHUTI_ANALYST_MODEL=gpt-4.1
```

`DJEHUTI_ANALYST_MODEL` is optional. If it is not set, the API uses `gpt-4.1`.

The API key is read only by the backend. It must not be placed in the React dashboard or committed to the repository.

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
- backend-only analyst AI calls

It should not become:

- a place for frontend-visible API keys
- a database-specific protocol layer
- a place for hidden measurement assumptions
- a place where speculative interpretation is relabeled as observation
