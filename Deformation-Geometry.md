# Deformation Geometry

Deformation Geometry is the dashboard's experimental view of how a conversation bends its measurement space.

It extends the 3D phase-space view beyond points, paths, and volumes.

## Core Idea

A conversation is not only a sequence of points.

It can also be treated as a source of local stress on a measurement surface.

Each turn contributes influence to nearby regions of the graph. The accumulated influence produces a warped surface.

## Current Deform Mode

The current Deform mode creates a grid mesh and displaces it according to nearby turns.

Each turn contributes a smooth local deformation based on:

- transition velocity
- alignment stress
- word-count delta intensity
- distance from the mesh point

Nearby mesh cells are affected more strongly than distant cells.

## Why This Is Useful

The deformation surface makes structure visible:

- stable regions appear smoother
- high-velocity transitions create stronger bends
- low alignment adds stress
- large word shifts increase local intensity
- clusters of events create broader terrain features

This view is helpful when a table has too many rows and a timeline shows too many overlapping changes.

## Relationship To ISD

The deformation view is a visualization of observable metric behavior. It is not yet a formal ISD energy surface.

However, it points toward an energy-landscape interpretation:

- stable alignment may correspond to lower deformation
- abrupt changes may correspond to higher local energy
- repeated structures may suggest attractor-like regions
- drift may appear as a stretched or sloped region

The current implementation should be understood as a visual heuristic.

## Difference From Envelope Mode

Envelope mode asks:

> What region did the trajectory occupy?

Deform mode asks:

> How did the trajectory warp the surrounding field?

Envelope is about occupied volume. Deform is about induced geometry.

## Future Directions

Possible next steps:

- bind deformation directly to feature severity
- add time animation so the surface evolves turn by turn
- expose deformation constants in JSON configuration
- support multiple surfaces for different metric families
- compute formal scalar fields in the F# core
- export geometry snapshots for reports

The long-term goal is to make geometric deformation a reproducible measurement view, not merely a visual effect.
