# Domain Model

The domain model is the vocabulary of Djehuti. It captures the objects the instrument can record, compute over, and report.

The goal is not just to store prompt-response text. The goal is to preserve measurement meaning.

## Identity Types

The core uses small wrapper types for identifiers:

```fsharp
type SessionId = SessionId of string
type TurnId = TurnId of string
type PromptId = PromptId of string
type ResponseId = ResponseId of string
type ShockTrialId = ShockTrialId of string
type ForkedReplicationBatchId = ForkedReplicationBatchId of string
type CalibrationRecordId = CalibrationRecordId of string
type ContextClassId = ContextClassId of string
type ModelId = ModelId of string
```

This keeps conceptually different identifiers from being casually interchanged.

## Prompt And Response

Prompts and responses are separate domain types:

```fsharp
type Prompt =
    { Id: PromptId
      Text: string
      Metadata: Map<string, string> }

type Response =
    { Id: ResponseId
      Text: string
      Metadata: Map<string, string> }
```

Djehuti treats prompt and response text as externally observable facts. Metadata may include source-specific values, but the core must continue to function with text alone.

## Session

A `Session` is one continuous interaction with one model:

```fsharp
type Session =
    { Id: SessionId
      ModelId: ModelId
      StartedAt: DateTimeOffset
      EndedAt: DateTimeOffset option
      SystemPrompt: Prompt option
      Turns: Turn list }
```

The session groups an ordered trajectory.

## Turn

A `Turn` is one prompt-response exchange at integer sequence index `t`:

```fsharp
type Turn =
    { Id: TurnId
      SessionId: SessionId
      SequenceIndex: int
      Prompt: Prompt
      Response: Response
      Timestamp: DateTimeOffset
      Strategy: SamplingStrategy
      ContaminationDepth: ContaminationDepth
      Metadata: Map<string, string> }
```

`SequenceIndex` is the formal time coordinate used by the measurement framework. Wall-clock time is useful metadata, but it is not the primary theoretical time variable.

## Sampling Strategy

```fsharp
type SamplingStrategy =
    | Natural
    | Shock
    | InterleavedWithHistory
```

This matters because natural, shocked, and interleaved trajectories are different measurement objects.

## Contamination Depth

```fsharp
type ContaminationDepth =
    | Clean
    | Contaminated of priorShockCount: int
```

After a shock is injected into a session, later turns in that same context may be affected by prior perturbations. Djehuti carries that information forward instead of silently treating the later turns as clean natural dynamics.

## Shock Trial

```fsharp
type ShockTrial =
    { Id: ShockTrialId
      ContextPrefix: ContextPrefix
      ShockPrompt: Prompt
      Response: Response
      IntensityLambda: float option
      Mode: ShockMode
      ResultingPerturbationVelocity: MeasuredValue option
      ForkedReplicationBatchId: ForkedReplicationBatchId option
      AppliedInline: bool }
```

A shock trial is not merely another turn. It is an interventional observation intended to estimate perturbation response.

## Forked Replication Batch

```fsharp
type ForkedReplicationBatch =
    { Id: ForkedReplicationBatchId
      ContextClassId: ContextClassId
      SharedPrefix: ContextPrefix
      Members: ForkedReplicationMember list }
```

Forked batches support marginal estimation. They are how Djehuti can estimate natural velocity and shock-derived quantities without claiming a forbidden per-instance joint measurement.

## Calibration Record

```fsharp
type CalibrationRecord =
    { Id: CalibrationRecordId
      ContextClassId: ContextClassId
      EstimatedAt: DateTimeOffset
      ValidFrom: DateTimeOffset
      ValidUntil: DateTimeOffset option
      NoiseFloorEpsilon: CalibrationEstimate option
      LambdaMinEpsilon: CalibrationEstimate option
      LocalValidityRadiusDelta: CalibrationEstimate option
      LambdaMaxDelta: CalibrationEstimate option
      TokenGranularityLambdaQuantum: CalibrationEstimate option }
```

Calibration records are first-class because some measurements must be refused until calibration preconditions are satisfied.

## Measured Value

Djehuti does not represent a scientific measurement as a bare number:

```fsharp
type MeasuredValue =
    { Value: float
      Basis: MeasurementBasis
      Sources: MeasurementSource list
      Assumptions: AssumptionFlag list }
```

The `Value` is only meaningful together with:

- how it was measured
- which records produced it
- which assumptions were required

## Measurement Basis

```fsharp
type MeasurementBasis =
    | DirectObservation
    | MarginalEstimate
    | GlobalCalibrationEstimate
    | LocalCalibrationEstimate of ContextClassId
    | HypothesisDependent of AssumptionFlag list
    | ContaminatedTrajectory of ContaminationDepth
    | Refused of reason: string
```

This type is central to the design. It prevents a report from flattening direct observations, calibrated estimates, marginal estimates, and refused measurements into indistinguishable floats.

## Assumption Flags

Assumption flags make approximations visible:

```fsharp
type AssumptionFlag =
    | ContinuityOfPerturbationVelocity
    | IsotropicEmbeddingCurvatureApproximation
    | CouplingHypothesis of name: string
    | ProviderSuppliedMetadata of name: string
    | GlobalCalibrationFallback
    | LocalCalibrationAssumption of contextClass: ContextClassId
    | TokenGranularityAggregation of statistic: string
```

These flags should flow through reports and exports.
