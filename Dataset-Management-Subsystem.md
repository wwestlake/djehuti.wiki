# Dataset Management Subsystem

## Current State and Limitations

Datasets are currently stored as JSON files in `data/datasets/` with a `manifest.json` index file. The API resolves the directory relative to its working directory at runtime and reads the manifest on each request.

This approach has several limitations:

- **Fragile path resolution** — the API searches multiple candidate paths; deployment mismatches silently produce an empty catalog
- **Manual manifest maintenance** — adding or removing a file requires editing `manifest.json` by hand
- **No search** — finding a dataset requires knowing its name; there is no way to filter by turn count, source kind, date, or content
- **No versioning** — no record of when a dataset was added, by whom, or whether it has been analyzed
- **Cannot store analysis results** — attractor events, measurement reports, and analysis run metadata have no home adjacent to the source data

---

## Proposed Architecture: PostgreSQL

The server already runs PostgreSQL. The Dataset Management Subsystem will use it as the primary store for all dataset metadata, interaction records, and analysis results.

PostgreSQL's JSONB column type allows storing variable-length interaction payloads while still supporting indexed queries inside the document — the best of both relational and document storage for this use case.

---

## Data Model

### `datasets`

Stores dataset-level metadata.

| Column | Type | Description |
|--------|------|-------------|
| `id` | `uuid` | Primary key |
| `name` | `text` | Human-readable name |
| `source_id` | `text` | Original source identifier |
| `source_kind` | `text` | e.g. `prompt-response-log`, `live-lab`, `manual-transcript` |
| `model_id` | `text` | Model identifier from source, if uniform |
| `turn_count` | `int` | Number of interactions |
| `distance_metric` | `text` | e.g. `cosine` |
| `conversation_type` | `text` | Optional tag from constants |
| `status` | `text` | `complete`, `partial`, `truncated` |
| `created_at` | `timestamptz` | When imported |
| `notes` | `text` | Free-text annotation |

### `interactions`

Stores individual prompt-response turns, linked to a dataset.

| Column | Type | Description |
|--------|------|-------------|
| `id` | `uuid` | Primary key |
| `dataset_id` | `uuid` | Foreign key → `datasets` |
| `session_id` | `text` | Session identifier within the dataset |
| `model_id` | `text` | Model for this turn |
| `sequence_index` | `int` | Integer logical time index |
| `prompt` | `text` | Prompt text (indexed for full-text search) |
| `response` | `text` | Response text (indexed for full-text search) |
| `metadata` | `jsonb` | Any extra fields from the source |

### `analysis_runs`

Records each time a dataset is run through the measurement pipeline.

| Column | Type | Description |
|--------|------|-------------|
| `id` | `uuid` | Primary key |
| `dataset_id` | `uuid` | Foreign key → `datasets` |
| `run_at` | `timestamptz` | When the analysis was run |
| `turn_count_analyzed` | `int` | Turns included in this run |
| `constants` | `jsonb` | Constants/config used |
| `summary` | `jsonb` | High-level metric summary |

### `attractor_events`

Persists detected attractor-approach events (currently held only in memory during a run).

| Column | Type | Description |
|--------|------|-------------|
| `id` | `uuid` | Primary key |
| `analysis_run_id` | `uuid` | Foreign key → `analysis_runs` |
| `dataset_id` | `uuid` | Denormalized for fast lookup |
| `sequence_index` | `int` | Turn at which event was detected |
| `kind` | `text` | Event classification |
| `stability_margin` | `float` | Stability margin at detection |
| `torsional_accumulation` | `float` | Torsional accumulation at detection |
| `basis` | `text` | Measurement basis description |
| `payload` | `jsonb` | Full event record |

---

## Dataset Browser Page

A new dashboard page — **Data Library** — will replace the current dropdown with a full dataset management interface:

- **Search** by name, source kind, model, or full-text across prompts and responses
- **Filter** by turn count range, date imported, status, conversation type
- **Sort** by name, turn count, date, or number of analysis runs
- **Preview** — click a dataset to see the first few turns and summary stats before loading
- **Import** — drag-drop or paste JSON to ingest a new dataset directly from the browser
- **Delete** — remove datasets with confirmation
- **Analysis history** — see past analysis runs for a dataset and reload a previous result

---

## Migration Plan

1. Provision a `djehuti` database and user in the existing PostgreSQL instance
2. Write F# migrations (or a migration script) to create the schema
3. Write a one-time import utility to read the existing `data/datasets/` files into the database
4. Replace the `DataLibrary` filesystem module in `Program.fs` with a PostgreSQL-backed adapter behind the same interface
5. Update the deploy workflow to pass database connection string as an environment variable
6. Build the Data Library dashboard page
7. Remove the filesystem dataset path resolution once the database adapter is stable

---

## Connection to ISD Roadmap

Persistent attractor event storage and structured measurement report export are both listed as known near-term work in the README. This subsystem provides the storage layer those features require. The `analysis_runs` and `attractor_events` tables in particular unlock:

- cross-run trajectory comparison
- attractor-event review surfaces in the dashboard
- longitudinal studies across multiple sessions with the same model
