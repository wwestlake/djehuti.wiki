# Feature Finder

The Feature Finder is a rule-based detector for locating interesting points in a conversation.

It is not an AI interpretation system. It does not call a model. It uses the text and metrics already produced by Djehuti analysis.

## What It Answers

The Feature Finder answers:

> Where should I look in this conversation?

It does not yet answer:

> What is the final scientific interpretation of this event?

That distinction matters. The detector is an inspection tool, not an oracle.

## Current Detectors

### High Velocity

Flags turns where velocity from the previous turn is high.

This can indicate:

- abrupt topic movement
- a correction
- a strong transition
- possible instability

### Low Prompt-Response Alignment

Flags turns with low prompt-response cosine similarity.

This can indicate:

- response drift
- indirect answering
- topic shift
- lexical mismatch

Low cosine is not automatically bad. Sometimes a good answer uses different words than the prompt.

### Large Word-Count Delta

Flags large differences between prompt length and response length.

This can identify:

- expansion
- compression
- unusually terse responses
- unusually verbose responses

### Short Response

Flags very short responses.

This is useful for finding collapsed, incomplete, or minimal turns.

### Repeated Prompt

Flags repeated or nearly identical prompts after normalization.

Repeated prompts can indicate:

- retry behavior
- correction attempts
- attractor testing
- dataset duplication

### Topic Markers

The current topic detector looks for historically relevant markers in prompt or response text:

- Descartes
- Gassendi
- pineal gland
- vortex theory
- dualism

These are low-severity by default. They are concept locators, not error signals.

## Severity

### High

Likely important metric event.

Examples:

- high velocity
- low prompt-response alignment

### Medium

Structurally notable.

Examples:

- short response
- repeated prompt
- large word-count delta

### Low

Concept marker or contextual locator.

Examples:

- topic terms
- named concepts

## Feature Rail

The rail plots detected features over integer logical time.

- left to right: sequence index
- rows: severity
- dots: detected features

Clicking a dot selects the corresponding turn in the inspector.

## Feature Table

The table provides:

- `t`: sequence index
- `feature`: detector name
- `source`: prompt, response, transition, or metrics
- `severity`: high, medium, or low
- `evidence`: short explanation or text snippet

## How To Use It

Recommended workflow:

1. Run analysis.
2. Scan the rail for clusters.
3. Start with high-severity detections.
4. Click a detection.
5. Read the prompt and response in the inspector.
6. Compare with velocity and timeline behavior.

## Future Direction

Feature definitions should become data-driven.

A future version should allow detectors to be configured through JSON, for example:

- threshold values
- topic marker sets
- severity mapping
- feature groups
- project-specific lexicons

That would let Djehuti treat feature detection as part of the scientific protocol rather than fixed dashboard code.
