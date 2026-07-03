# AI Connections

Djehuti now has a provider-neutral AI abstraction for connecting model services to the application without mixing provider details into the measurement core.

This layer is separate from prompt-response measurement. A provider adapter may call an external AI service, a local model, or a future in-process model, but Djehuti's measurement records remain grounded in externally observable data.

## Core Boundary

The core abstraction is `IAiConnection`.

It accepts an `AiRequest` and returns an `AiResponse` or a typed `AiConnectionError`.

An AI request contains:

- connection id
- optional conversation id
- optional model id
- ordered messages
- optional temperature
- optional max output tokens
- metadata

The abstraction deliberately avoids provider-specific terms such as API keys, deployment names, streaming chunks, tool-call JSON, or hosted endpoint URLs. Those belong in adapter projects outside the core.

## Embedded Djehuti Analyst

The most important consumer is the embedded Djehuti analyst.

The analyst is intended to help users interpret a loaded analysis run from inside the app. It receives app-visible data:

- turns
- observable vectors
- measurement reports
- attractor events
- constants
- warnings

It does not receive model internals, hidden state, provider-private metadata, or anything outside the application's recorded analysis context.

## Framework Grounding

The analyst prompt is grounded in the Djehuti and Information Space Dynamics framework.

It is instructed to:

- use only externally observable data supplied by the app
- preserve measurement basis distinctions
- identify refused measurements
- identify hypothesis-dependent quantities
- avoid claims about weights, activations, attention maps, hidden sampling state, or private provider runtime details
- explain results in Djehuti/ISD vocabulary without treating formal diagnostics as validated laws unless the supplied evidence supports that claim

This makes the embedded AI a framework-conversant analysis assistant, not a source of new measurements.

## Analyst Initialization

The embedded analyst now has a first-class initialization profile.

The default profile is named:

```text
Djehuti Cyberscope AI+ embedded analyst
```

The profile is versioned and is applied before each analyst request. It contains four parts:

- behavior instructions
- compact formalism
- theory rationale
- answer discipline

The behavior instructions give the model its analytic posture. The analyst is told to use a strict analytic style, stay inside app-visible evidence, avoid hidden-internals claims, and separate observation, estimate, diagnostic, and interpretation.

The compact formalism gives the model a compressed working map of the math:

- conversations are integer-time trajectories
- a turn is a prompt-response observation
- the observable vector carries components such as alignment, similarity, word delta, velocity, curvature, torsional resistance, and zeta4
- `Delta Psi` compares shared observable components across trajectories
- formal identity diagnostics are treated as scaffolds with explicit basis and refusal behavior
- forked replication batches estimate independent marginals rather than fabricated per-instance joint values

The theory rationale explains why the formalism is used:

- Djehuti treats prompt-response records as empirical trajectories in information space
- pure observability prevents the instrument from claiming access to weights, activations, hidden sampling state, or private provider runtime
- calibration and the Window Inequality determine when local measurements should be allowed or refused
- diagnostic quantities are useful only when their measurement basis, assumptions, and refusal status remain visible

The answer discipline tells the analyst how to respond. It should cite evidence labels from the supplied package, call out refused or hypothesis-dependent values, prefer metric-grounded explanations, and say what data is missing when the question asks for something outside the supplied context.

This initialization profile is not provider-specific. The OpenAI adapter receives it through the same `IAiConnection` boundary a local model or future provider adapter would receive.

## Evidence Packaging

The analyst service converts app data into compact evidence labels.

Examples:

```text
turn 0: prompt="Why did the response drift?" response="The answer changed topic..."
observable 0: alpha=0.221 (direct observation), delta=42.000 (direct observation)
attractor turn=example-turn-12: Attractor-approach signature...
warning: 1 logical-time gap detected.
```

The answer returned by the analyst can then be displayed with the evidence list that was supplied to the model.

## What Is Not Implemented Yet

The current implementation defines the core boundary, the versioned analyst initialization profile, the framework-grounded analyst service, a backend OpenAI Responses API adapter, and a basic dashboard Analyst AI panel.

The OpenAI adapter is configured with:

```text
OPENAI_API_KEY=...
DJEHUTI_ANALYST_MODEL=gpt-4.1
```

`DJEHUTI_ANALYST_MODEL` is optional. The API key is read by the backend only and should never be exposed to the dashboard.

Still remaining:

- additional local-model or other provider adapters
- streaming response support
- tool-call mediation
- persistent analyst conversation history
- permission controls for what app data the analyst may see
- model/provider selection controls in the dashboard

## Design Rule

Provider adapters may be smart, but measurement semantics stay in Djehuti.

The AI can explain, summarize, and help navigate analysis results. It should not silently create new empirical claims that are not backed by stored data, measurement basis, provenance, and assumptions.

## Local Preprocessing Direction

For scaling and context control, Djehuti is moving toward a local semantic preprocessing layer that performs chunking, embedding, graph structuring, and retrieval before the external generative call.

That architecture is defined in:

- [[Semantic Graph Preprocessing Engine]]
- [[Semantic Graph Phase 2: Local Embeddings and Storage|Semantic-Graph-Phase-2-Local-Embeddings-and-Storage]]
