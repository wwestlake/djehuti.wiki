# Semantic Graph Phase 2: Local Embeddings and Storage

This page defines Phase 2 of the local semantic graph program for Djehuti.

Phase 1 established the local preprocessing direction:

- local chunking
- local token handling
- local provenance-aware retrieval preparation

Phase 2 adds the first true semantic storage layer:

- local embedding generation
- vector persistence in PostgreSQL
- nearest-neighbor retrieval against stored chunk vectors

The goal is to keep semantic preparation local, fast, and reusable across Djehuti's analysis, community, and MUD surfaces.

## Purpose

Phase 2 moves the system from text-only preprocessing into vector-backed semantic retrieval.

It exists to:

- generate embeddings locally with zero per-call external token cost
- persist chunk vectors in the primary application database
- support nearest-neighbor semantic lookup before any external generative call
- prepare the foundation for later graph traversal and polysemy splitting

## Scope

This phase covers:

- local ONNX model loading in the F# backend
- local tokenization and inference execution
- PostgreSQL schema changes for vector storage
- `pgvector` enablement
- data-access functions for writing chunk embeddings
- semantic nearest-neighbor retrieval using cosine distance
- admin-side automation controls for proposal preview, targeted apply, batch apply, audit history, and manual worker triggering

This phase does not yet complete:

- heterogeneous graph node construction
- lexical dispersion scoring
- semantic node splitting
- dual-stage graph traversal
- cross-surface continuous background indexing

Those remain in later semantic graph phases.

## Core Constraints and Technologies

- **Backend language**: F# on .NET
- **Embedding model**: `all-MiniLM-L6-v2`
- **Target vector size**: `384`
- **Inference engine**: `Microsoft.ML.OnnxRuntime`
- **Primary datastore**: PostgreSQL
- **Vector extension**: `pgvector`

## Functional Requirements

### 1. Native F# ONNX Inference

The embedding pipeline must run inside the existing F# backend.

Requirements:

- load the `all-MiniLM-L6-v2` model in ONNX format
- avoid introducing a separate Python microservice
- tokenize string chunks locally for model input
- expose an asynchronous function that accepts a chunk and returns a `float32 array` of length `384`

### 2. Vector Storage Schema

The database must support first-class semantic vector persistence.

Requirements:

- enable the `pgvector` extension
- create storage for chunk text and chunk embeddings
- preserve chunk provenance back to source records
- type the embedding column as `vector(384)`

### 3. Persistence Layer

The application data-access layer must support semantic writes.

Requirements:

- insert new chunks and their embeddings into PostgreSQL
- update existing embeddings when source content changes
- preserve metadata required for later graph expansion

### 4. Retrieval Layer

The application must support fast semantic lookup over stored vectors.

Requirements:

- query by cosine distance using `pgvector`
- return the nearest semantic neighbors for a target vector
- support top-`k` retrieval
- preserve source identity and chunk identity in results

## Proposed Data Model

Phase 2 should introduce or extend records with at least:

- source type
- source key
- document identifier
- chunk identifier
- chunk position
- chunk text
- embedding vector
- token count
- timestamps
- metadata JSON

## Integration Targets

The first consumers of Phase 2 retrieval should be:

- Djehuti analyst context reduction
- forum-thread semantic indexing
- blog-article semantic indexing
- later MUD text indexing

## Acceptance Criteria

| Criteria Area | Success Measure |
| --- | --- |
| Inference execution | The system tokenizes and embeds a chunk entirely inside the .NET runtime with no external API call. |
| Vector persistence | A `384`-dimensional embedding is stored in PostgreSQL next to its chunk metadata. |
| Retrieval | A semantic query returns the top `k` nearest chunk matches using `pgvector` cosine-distance math. |
| Reusability | The same stored chunk can be retrieved for more than one product surface. |

## Delivery Plan

### Step 1: Model Runtime

- add ONNX runtime package support
- stage the embedding model for backend use
- implement local tokenization and inference

### Step 2: Database Foundation

- add migration to enable `pgvector`
- add vector-backed storage tables
- add indexes needed for retrieval speed

### Step 3: Repository Layer

- add write paths for chunk-plus-vector persistence
- add lookup paths for semantic nearest neighbors
- keep source provenance attached to query results

### Step 4: Application Integration

- feed semantic retrieval into analyst evidence selection
- add admin indexing and verification endpoints
- expand to background indexing jobs in later phases

## Relationship to the Larger Program

Phase 2 is the storage and vector-retrieval bridge between:

- [[Semantic Graph Preprocessing Engine]]
- later graph construction and traversal work
- the trajectory-aware control concepts outlined in [[ISD-LiteSemRAG-Coupling-Roadmap]]

Without Phase 2, the semantic graph remains conceptual.
With Phase 2, Djehuti gains a concrete local vector substrate that later graph logic can build on.

## Current Implementation Status

The current Djehuti implementation has already moved beyond the original Phase 2 minimum in several practical ways.

Completed or substantially in place:

- local embedding generation inside the F# backend
- vector-backed chunk storage in PostgreSQL
- nearest-neighbor semantic retrieval
- semantic split proposal generation
- admin preview of semantic split proposals
- targeted application of individual proposals
- batch application of selected proposal scopes
- semantic admin audit history
- worker status visibility and manual automation triggering

This means the next highest-value work is no longer basic storage plumbing.

The next step is trajectory-aware retrieval behavior:

- query-session state
- drift-aware split sensitivity
- curvature-aware retrieval weighting
- isolated recovery routing for unstable traversals
- multi-turn evaluation and benchmark harnesses

## Follow-On Phases

After Phase 2, the next major layers are:

1. lexical dispersion scoring
2. semantic-node differentiation for overloaded terms
3. heterogeneous graph construction
4. dual-stage retrieval over graph neighborhoods plus weak-link sweep
5. background incremental indexing across all product surfaces

## Related Pages

- [[Semantic Graph Preprocessing Engine]]
- [[ISD LiteSemRAG Coupling Roadmap|ISD-LiteSemRAG-Coupling-Roadmap]]
- [[System Architecture]]
- [[AI Connections]]
- [[Project Plan|Project-Plan]]
