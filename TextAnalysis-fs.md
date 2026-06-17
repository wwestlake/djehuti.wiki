# TextAnalysis.fs

`TextAnalysis.fs` contains the low-level text decomposition and comparison functions used by the measurement core.

It is intentionally modest. These metrics are useful primitives, not the full ISD measurement protocol.

## Main Responsibility

This file turns prompt and response text into simple observable features:

- characters
- words
- sentences
- lines
- word frequencies
- lexical diversity
- basic similarity values

## Decomposition

The `Decompose` module extracts reusable parts:

```fsharp
let parts = Decompose.parts "Hello world. Hello again."
```

The resulting `TextParts` includes:

- character count
- normalized words
- sentence list
- non-empty lines
- word frequency map

## Text Metrics

The `TextMetrics` module computes:

- word count
- unique word count
- sentence count
- line count
- lexical diversity
- average word length
- average sentence length

It also computes comparison metrics:

- Jaccard similarity
- cosine similarity over word-frequency vectors
- normalized edit similarity

## Typed Comparisons

`TextComparison` comes from the domain layer and supports:

```fsharp
PromptToResponse(prompt, response)
PromptToPrompt(promptA, promptB)
ResponseToResponse(responseA, responseB)
```

`TextAnalysis.fs` turns those into `TextComparisonMetrics`.

## Example

```fsharp
let comparison = PromptToResponse(prompt, response)
let metrics = TextMetrics.comparisonMetrics "comparison-1" comparison
```

This produces a typed result with left/right text metrics and similarity values.

## Current Limitations

The current implementation is text-level only. It does not yet include:

- embedding-based distance
- token distribution distance
- Jensen-Shannon divergence
- provider-supplied logprob metrics
- language-aware segmentation

Those may be added later as interchangeable distance protocols.

## Related Pages

- [[Domain.fs|Domain-fs]]
- [[Measurement.fs|Measurement-fs]]
- [[Measurement Core]]
