# Pure Observability

Pure Observability is the central constraint of Djehuti.

It means every value produced by the instrument must be derivable from externally observable interaction data:

- prompt text
- response text
- integer sequence order
- optional timestamps
- provider-exposed metadata, when available
- calibration records
- replayable measurement protocols

Djehuti does not use model internals.

## What Is Out Of Scope

The core measurement record must not depend on:

- weights
- activations
- attention patterns
- hidden sampling state
- random seeds not externally exposed
- provider-private runtime information
- claims about the model's internal architecture

Those may be interesting, but they are outside Djehuti's measurement boundary.

## Why It Matters

Pure Observability keeps the instrument honest.

Many tempting claims about LLM behavior are really claims about unobserved internals. Djehuti can describe external behavior and carefully labeled estimates, but it should not present hidden causes as measured facts.

## Example

Allowed:

```text
The response trajectory changed by this observed text-distance measure between turn 3 and turn 4.
```

Not allowed:

```text
The model's internal state moved through this latent activation path.
```

## In The Code

The domain model supports this through:

- `Prompt`
- `Response`
- `Turn`
- `MeasurementSource`
- `MeasuredValue`
- `AssumptionFlag`

Any computed quantity should point back to observed records or calibration records.

## Related Pages

- [[Domain.fs|Domain-fs]]
- [[Measurement.fs|Measurement-fs]]
- [[Home]]
