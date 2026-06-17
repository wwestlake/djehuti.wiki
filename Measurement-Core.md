# Measurement Core

The measurement core contains functions that compute values from recorded observations while preserving measurement basis, provenance, and assumptions.

The current implementation is in `Measurement.fs`.

## Distance Metrics

The current core supports three distance modes:

```fsharp
type DistanceMetric =
    | JaccardDistance
    | CosineDistance
    | NormalizedEditDistance
```

These are early text-level metrics. They provide a working substrate while the project decides which distance metric should become the default scientific protocol.

## Velocity

Velocity is currently computed from consecutive turn responses:

```fsharp
velocityFromTurnPair metric previousTurn currentTurn
```

The result is a `MeasuredValue` with:

- direct observation basis
- source turn identifiers
- no hidden model state

## Perturbation Velocity

Perturbation velocity is computed from a context prefix and a shock trial:

```fsharp
perturbationVelocity metric prefix trial
```

It is labeled with the `ContinuityOfPerturbationVelocity` assumption because it participates in the effective-mass approximation.

## Effective Mass Proxy

The current proxy is:

```text
m_eff ~= 1 / v_perturb
```

In code:

```fsharp
effectiveMassFromPerturbationVelocity perturbationVelocity
```

If perturbation velocity is zero or negative, Djehuti refuses the measurement rather than returning a misleading number.

## Window Inequality

Before local pointwise effective-mass or potential-energy measurement, Djehuti checks:

```text
max(lambda_min(epsilon), lambda_quantum(x_t)) <= lambda_max(delta)
```

The current function is:

```fsharp
checkWindowFeasibility calibrationRecord
```

It returns:

```fsharp
type WindowFeasibility =
    | Feasible of lowerBound: float * upperBound: float
    | Infeasible of lowerBound: float * upperBound: float * recommendation: string
    | MissingCalibration of missingFields: string list
```

The intended behavior is refusal when local measurement is not justified.

## Marginal Summaries

`marginalEstimate` summarizes values from a `ForkedReplicationBatch`.

This is where Djehuti represents the distinction between:

- natural continuation velocity
- perturbation velocity
- effective mass proxy

The batch is explicitly a marginal-estimation object. It must not be used to fabricate a per-instance joint measurement.

## Energy State

Energy is represented as:

```fsharp
type EnergyState =
    { TurnId: TurnId
      PotentialEnergy: MeasuredValue
      EffectiveMassExpectation: MeasuredValue
      Velocity: MeasuredValue
      TotalEnergy: MeasuredValue }
```

The theory expects effective mass to be a calibrated expectation, not a directly paired per-instance value.

## Dissipation Check

```fsharp
type DissipationCheck =
    | NonIncreasing
    | Violation of previous: EnergyState * current: EnergyState * delta: float
    | InsufficientEnergyStates
```

The current check flags positive energy deltas.

## Current Review Notes

Known areas to improve:

- Require the raw epsilon and delta calibration estimates in addition to derived lambda bounds.
- Remove metadata-string dependence from natural velocity marginal summaries.
- Prevent refused or NaN-valued measurements from flowing into energy calculations.
- Make state-transition comparison either fully supported or impossible to construct in unsupported contexts.
