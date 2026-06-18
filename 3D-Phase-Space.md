# 3D Phase Space

The 3D Phase Space view projects the conversation trajectory into a geometric measurement space.

It is built with Three.js.

## Axes

The current axes are:

- X: integer logical time
- Y: prompt-response cosine alignment
- Z: velocity from previous turn

This means each turn becomes a point in a geometric space defined by observable quantities.

## Color

Point colors represent the current strategy label when available:

- Stable
- Expansive
- Corrective
- Drifting
- Unknown

These labels should be treated as coarse diagnostic categories, not final theoretical claims.

## Interaction

The view supports mouse interaction:

- drag to rotate
- scroll to zoom
- inspect shape from different angles

## Render Modes

### Points

Shows the sampled turn points and connecting trajectory.

This is the clearest mode for seeing the raw path.

### Solid

Turns the path into a smooth tube.

This makes the trajectory feel like a continuous object rather than isolated samples.

### Hybrid

Combines the tube with the original points.

This is useful when you want a continuous trajectory but still need discrete turn markers.

### Envelope

Builds a smoothed convex solid around the occupied phase-space region.

This asks:

> What volume of the measurement space did the conversation occupy?

The envelope is expanded using local metric intensity, including velocity and word-delta behavior.

### Deform

Builds a deformed surface underneath the trajectory.

This asks:

> How did the conversation bend the surrounding measurement geometry?

The mesh is locally warped by:

- velocity
- prompt-response alignment stress
- word-count delta
- proximity to each turn

## Sampling

For performance, large datasets may be sampled before rendering.

The graph is intended for interactive structure-finding, not exact numerical reading. Exact values remain available in the metric table and API output.

## Interpretation

Use the 3D view to find:

- abrupt jumps
- stable regions
- drift
- loops
- occupied volume
- deformation patterns

Then confirm details in:

- metric timelines
- feature finder
- turn inspector
- raw JSON

The geometry should guide attention. It should not replace measurement provenance.
