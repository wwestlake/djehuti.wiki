# Integer Logical Time

Djehuti treats time as an integer sequence index.

Wall-clock time can be useful metadata, but the formal measurement time variable is:

```text
t = 0, 1, 2, 3, ...
```

## Why Not Wall-Clock Time

The time between prompt-response pairs may be unknown, inconsistent, provider-dependent, or irrelevant to the measured trajectory.

For the current ISD measurement model, what matters first is the ordered sequence of observed interactions.

## In The Code

`Ingestion.fs` defines:

```fsharp
type LogicalTime =
    | LogicalTime of int

type ObservationClock =
    { SequenceIndex: LogicalTime
      ObservedAt: DateTimeOffset option }
```

`SequenceIndex` is required. `ObservedAt` is optional.

## In JSON

The JSON format uses:

```json
{
  "sequenceIndex": 0,
  "observedAt": "2026-06-17T12:00:00Z"
}
```

Only `sequenceIndex` is required.

## Validation

Ingestion currently enforces:

- sequence index must not be negative
- duplicate sequence index in a session is a conflict
- out-of-order sequence index is invalid
- forward gaps are allowed but reported

## Example

Allowed:

```text
0, 1, 2, 5
```

This reports a gap from 2 to 5.

Rejected:

```text
0, 1, 1
```

This is a duplicate logical time for one session.

## Related Pages

- [[Ingestion.fs|Ingestion-fs]]
- [[Ingestion and Data Sources]]
- [[JSON Interop]]
