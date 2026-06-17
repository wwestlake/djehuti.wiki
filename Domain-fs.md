# Domain.fs

`Domain.fs` defines the language of Djehuti.

This file is where the measurement instrument says what kinds of things exist before it says how to store, import, or compute them. It should stay mostly pure, stable, and independent of providers, databases, file formats, and UI concerns.

## Main Responsibility

`Domain.fs` models the entities Djehuti records and reasons over:

- sessions
- turns
- prompts
- responses
- shock trials
- forked replication batches
- calibration records
- observable vectors
- attractor events
- measured values
- provenance and assumptions

The important design move is that Djehuti does not treat a measurement as a naked number. A measured value carries source and validity context.

## Key Ideas

### Typed Identifiers

Identifiers are wrapped in domain-specific types:

```fsharp
SessionId "session-1"
TurnId "turn-42"
ModelId "gpt-example"
```

This prevents accidentally passing a response id where a session id is expected.

### Prompt And Response

Prompts and responses are separate types with text and metadata:

```fsharp
let prompt = Domain.prompt "p1" "Explain entropy."
let response = Domain.response "r1" "Entropy measures uncertainty."
```

Separating them matters because Djehuti compares prompt-to-response, prompt-to-prompt, and response-to-response pairs.

### Turn

A turn is one observed prompt-response exchange at integer sequence index `t`:

```fsharp
let turn =
    Domain.turn
        "t1"
        "s1"
        0
        prompt
        response
        timestamp
        Natural
        0
```

The `SamplingStrategy` and `ContaminationDepth` are part of the turn because a clean natural trajectory, a shocked trajectory, and an interleaved trajectory are not equivalent measurement objects.

### MeasuredValue

The heart of the file is this idea:

```fsharp
{ Value = 0.42
  Basis = MarginalEstimate
  Sources = [ FromShockTrial shockId ]
  Assumptions = [ ContinuityOfPerturbationVelocity ] }
```

A downstream report should never lose this context.

## What Belongs Here

Add new types here when they describe the stable measurement domain:

- new observable records
- new provenance categories
- new assumption flags
- new protocol entities

## What Does Not Belong Here

Avoid putting these in `Domain.fs`:

- JSON parsing
- database code
- HTTP/provider clients
- workflow orchestration
- metric algorithms
- UI or CLI behavior

Those belong in other layers.

## Related Pages

- [[Domain Model]]
- [[Measurement Core]]
- [[Storage Monad]]
