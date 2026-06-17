# Measurement.fs

`Measurement.fs` contains the first protocol-level measurement functions.

This file sits above text analysis and below future full protocol orchestration. It computes measurements while preserving basis, source, and assumption information.

## Main Responsibility

Current responsibilities include:

- distance calculation
- velocity from turn pairs
- perturbation velocity
- effective mass proxy
- Window Inequality feasibility
- marginal summaries
- energy state calculation
- dissipation checks

## Distance

The current distance modes are:

```fsharp
JaccardDistance
CosineDistance
NormalizedEditDistance
```

These are early working metrics over text. The architecture leaves room for stronger scientific distance metrics later.

## Velocity

Velocity is computed from consecutive observed turns:

```fsharp
let velocity =
    Measurement.velocityFromTurnPair CosineDistance previousTurn currentTurn
```

The result is a `MeasuredValue` with direct-observation basis and source turn ids.

## Perturbation Velocity

Shock trials produce perturbation velocity:

```fsharp
let vPerturb =
    Measurement.perturbationVelocity CosineDistance prefix shockTrial
```

This is marked with the continuity assumption needed by the effective-mass approximation.

## Effective Mass Proxy

The current approximation is:

```text
m_eff ~= 1 / v_perturb
```

The code refuses the measurement when perturbation velocity is zero or negative.

## Window Inequality

`checkWindowFeasibility` evaluates whether local measurement is allowed:

```text
max(lambda_min(epsilon), lambda_quantum(x_t)) <= lambda_max(delta)
```

It returns `Feasible`, `Infeasible`, or `MissingCalibration`.

## Energy And Dissipation

Energy states combine:

- potential energy
- effective mass expectation
- velocity

The dissipation check flags positive energy deltas.

## Design Note

This file should stay strict about measurement validity. If a value rests on assumptions, calibration, or marginal estimation, that status should stay attached to the result.

## Related Pages

- [[Measurement Core]]
- [[Calibration before measurement|Calibration-before-measurement]]
- [[Marginal-only reporting|Marginal-only-reporting]]
