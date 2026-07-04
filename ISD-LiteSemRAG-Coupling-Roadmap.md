# ISD-LiteSemRAG Coupling Roadmap

This page translates the paper **“Coupling Information Space Dynamics with LLM-Free Semantic Graph Retrieval: A Kinematic Control Layer for Graph-Based RAG”** into an implementation roadmap for Djehuti.

The core idea is simple:

- **LiteSemRAG-style local semantic retrieval** gives Djehuti a deterministic graph and embedding substrate
- **ISD** gives Djehuti externally observable trajectory signals
- the combined system becomes **trajectory-aware retrieval without reintroducing LLM reasoning into the retrieval layer**

## Why This Matters

The current semantic graph work is already useful:

- local chunking and provenance
- local embeddings
- local nearest-neighbor retrieval
- lexical dispersion analysis
- token split rules and proposals
- background indexing and semantic admin operations

But today the system is still mostly **corpus-aware** rather than **conversation-aware**.

The paper identifies the next step:

- use drift to decide when existing semantic identifiers are no longer enough
- use curvature to decide when historical co-occurrence structure should be trusted less
- use torsion and stability criteria to detect semantic attractor capture and force recovery through a different retrieval channel

## Coupling Summary

### 1. Drift-Coupled Anomaly Threshold

Use accumulated reference drift to lower the threshold for classifying an incoming semantic embedding as anomalous.

Practical effect:

- stable conversations keep the current threshold behavior
- drifting conversations become more sensitive to new sense formation
- token splits become responsive to conversational motion, not just corpus statistics

### 2. Curvature-Dampened Co-Occurrence Weighting

Use turning curvature to discount historical graph weight after a strong thematic pivot.

Practical effect:

- low-curvature sessions behave like current graph retrieval
- sharp pivots trust static graph neighborhoods less
- weakly connected but semantically relevant nodes get a fairer chance after topic turns

### 3. Torsion-Triggered Shock and Isolated Recovery

Use ISD’s stability criterion to detect when retrieval is stuck in a semantic attractor and route the query through the isolated recovery path instead of the dominant co-occurrence graph.

Practical effect:

- repeated retrieval collapse becomes detectable
- recovery becomes formalized rather than ad hoc
- the retrieval stack gains an explicit escape path

## Implementation Phases

### Phase 2A — Foundation and Operator Controls

This phase is largely underway or already delivered.

Delivered or mostly delivered:

- local embeddings in the F# backend
- chunk embedding persistence in PostgreSQL
- semantic nearest-neighbor retrieval
- lexical dispersion scoring
- manual split rules
- automatic split proposals
- semantic admin preview/apply/apply-all flows
- semantic automation worker status
- semantic action history

### Phase 2B — Conversational State Layer

Add lightweight session-state tracking for semantic retrieval.

Deliverables:

- query-session identity for multi-turn semantic retrieval
- rolling state store for drift, pivot, and stall metrics
- safe defaults when no session history exists
- admin-visible telemetry for state-aware retrieval decisions

Exit criteria:

- a semantic query can be evaluated with or without prior turn history
- the system can compute and persist trajectory-aware retrieval state per session

### Phase 2C — Drift-Coupled Splitting

Apply ISD drift to semantic split sensitivity.

Deliverables:

- accumulated drift signal for semantic query sessions
- configurable drift-to-threshold function
- drift-aware split proposal generation
- drift-aware anomaly handling in background semantic automation

Exit criteria:

- split proposals differ measurably between stable and drifting query sessions
- the original static threshold remains available as a baseline mode

### Phase 2D — Curvature-Aware Retrieval Weighting

Apply curvature to co-occurrence weighting at query time.

Deliverables:

- per-session turning-curvature calculation
- curvature-dampened graph weighting
- bounded fallback behavior to prevent over-discounting
- side-by-side evaluation mode against static weighting

Exit criteria:

- strong pivots reduce dependence on stale graph neighborhoods
- low-curvature sessions remain close to current retrieval behavior

### Phase 2E — Attractor Detection and Recovery Routing

Apply the ISD stability criterion to retrieval collapse.

Deliverables:

- retrieval-attractor detection heuristic grounded in drift and torsion observables
- shock-trigger condition for semantic recovery
- isolated recovery reroute path as an explicit policy
- admin visibility into shock-triggered retrieval events

Exit criteria:

- repeated graph-collapse scenarios can be detected
- reroute events are logged and reviewable
- isolated recovery can be forced under stability-trigger conditions

### Phase 2F — Multi-Turn Evaluation Harness

The paper is hypothesis-driven, so Djehuti needs an evaluation harness rather than a one-shot implementation.

Deliverables:

- multi-turn retrieval benchmark harness
- drift-heavy, pivot-heavy, and attractor-heavy test cases
- Recall@10 and MRR@10 comparisons across static vs coupled modes
- latency and prompt-size measurements

Exit criteria:

- each coupling hypothesis has a measurable A/B comparison path
- the coupled system can be rejected, tuned, or accepted based on evidence rather than preference

## Recommended Build Order

The practical order for Djehuti should be:

1. **Conversational state layer**
2. **Drift-coupled splitting**
3. **Curvature-aware weighting**
4. **Attractor detection and isolated recovery routing**
5. **Multi-turn evaluation harness**

This order matters because:

- drift-aware splitting is the safest first coupling
- curvature-aware retrieval changes ranking behavior more directly
- attractor escape is most valuable once state signals and fallback channels are already trustworthy

## What This Does Not Claim

This roadmap does **not** claim that the ISD couplings are already validated laws.

It treats them as:

- implementation hypotheses
- observable control-layer experiments
- configurable retrieval policies that can be measured against baselines

That matches both:

- Djehuti’s observability discipline
- the paper’s own falsifiability framing

## Current Program Status

As of the current semantic graph work:

- foundational semantic graph implementation is substantially in place
- operator and automation surfaces are now strong enough to support controlled experiments
- the next meaningful leap is **trajectory-aware retrieval**, not more static admin tooling

## Related Pages

- [[Semantic Graph Preprocessing Engine]]
- [[Semantic Graph Phase 2: Local Embeddings and Storage|Semantic-Graph-Phase-2-Local-Embeddings-and-Storage]]
- [[Project Plan|Project-Plan]]
- [[System Architecture]]
- [[AI Connections]]
