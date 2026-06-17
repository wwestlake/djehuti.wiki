# Calibration Before Measurement

Some Djehuti measurements are only valid after calibration.

The most important early example is local effective-mass or energy measurement. Before attempting it, Djehuti must know whether a usable local perturbation window exists.

## Required Calibration Concepts

The current model includes:

- `epsilon`: noise floor
- `lambda_min(epsilon)`: minimum shock intensity above noise
- `delta`: local validity radius
- `lambda_max(delta)`: maximum shock intensity that remains local
- `lambda_quantum(x_t)`: discrete token granularity floor

These are stored in `CalibrationRecord`.

## Window Inequality

The feasibility condition is:

```text
max(lambda_min(epsilon), lambda_quantum(x_t)) <= lambda_max(delta)
```

If this fails, local measurement should be refused.

## Why Refusal Is Correct

Returning a number when the measurement window is invalid would make the result look more certain than it is.

Djehuti should prefer:

```text
Measurement refused: local window infeasible. Use global calibration fallback.
```

over a misleading numeric result.

## In The Code

Relevant pieces:

- `CalibrationRecord`
- `CalibrationEstimate`
- `WindowFeasibility`
- `Measurement.checkWindowFeasibility`
- `MeasurementBasis.Refused`
- `AssumptionFlag.GlobalCalibrationFallback`

## Example

```fsharp
match Measurement.checkWindowFeasibility calibration with
| Feasible _ -> proceedWithLocalMeasurement()
| Infeasible(_, _, recommendation) -> refuseAndReport recommendation
| MissingCalibration fields -> requestCalibration fields
```

## Related Pages

- [[Measurement.fs|Measurement-fs]]
- [[Domain.fs|Domain-fs]]
- [[Measurement Core]]
