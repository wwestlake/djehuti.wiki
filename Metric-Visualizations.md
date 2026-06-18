# Metric Visualizations

The dashboard contains several views over the same analyzed dataset.

Each view emphasizes a different question.

## Summary Tiles

Question:

> Is the run basically healthy?

Shows:

- turn count
- velocity count
- average prompt-response cosine
- gap count

Use this first to catch obvious data issues.

## Velocity Chart

Question:

> Where does the conversation change sharply?

Velocity is computed between adjacent response states. Spikes often indicate transitions, corrections, or discontinuities.

## Metric Timelines

Question:

> How do major metrics evolve over logical time?

Current timelines include:

- prompt-response cosine
- velocity
- Jaccard similarity
- word delta
- response length

Use these to locate trends and transitions.

## Turn Metrics Table

Question:

> What exactly happened at this turn?

The table shows per-turn values in a scannable format. Selecting a row opens the turn in the inspector.

## Turn Inspector

Question:

> What are the actual prompt and response behind this measurement?

The inspector is essential because metrics alone can mislead. Always inspect the source text before drawing conclusions.

## Feature Finder

Question:

> Which turns deserve attention?

The feature finder marks notable turns using rule-based detectors.

## 3D Phase Space

Question:

> What shape does the conversation trajectory make in measurement space?

The 3D view makes global structure visible:

- paths
- loops
- jumps
- occupied volume
- deformation surfaces

## Reading Across Views

The strongest workflow is cross-view:

1. Start with summary health.
2. Look for spikes in timelines.
3. Use the feature finder to locate suspicious turns.
4. Inspect the raw prompt-response text.
5. Use 3D modes to understand global structure.

No single view should carry the full interpretation.
