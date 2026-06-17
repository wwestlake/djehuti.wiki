# Marginal-only Reporting

Djehuti must distinguish marginal estimates from impossible per-instance joint measurements.

This rule comes from the measurement complementarity problem: at a given context, a single trajectory can observe either the natural continuation or a shock response, but not both for the same concrete instance.

## The Problem

At logical time `t`, the instrument can submit one next prompt:

```text
natural prompt -> natural response
shock prompt   -> shock response
```

Submitting one branch prevents observing the other branch for that same instance.

## What Djehuti Can Estimate

With forked replications, Djehuti can estimate:

- marginal distribution of natural velocity
- marginal distribution of perturbation velocity
- marginal effective mass proxy

These are legitimate because each is computed from externally observed branches across repeated contexts.

## What Djehuti Must Not Claim

Djehuti must not report:

```text
(v_t, m_eff(t))
```

as if both values were jointly measured on the same single instance.

The correct label is something like:

```text
natural velocity marginal + shock-derived effective mass marginal
```

## In The Code

Relevant types:

- `ForkedReplicationBatch`
- `ForkedReplicationMember`
- `MarginalEstimate`
- `MeasuredValue`
- `MeasurementBasis`

The `MeasurementBasis.MarginalEstimate` label should survive into reports.

## Example

Good report language:

```text
Effective mass is estimated from the perturbation marginal for this context class.
```

Bad report language:

```text
This turn has directly measured natural velocity and effective mass.
```

## Related Pages

- [[Measurement.fs|Measurement-fs]]
- [[Measurement Core]]
- [[Domain Model]]
