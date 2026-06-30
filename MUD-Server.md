# MUD Server

The MUD server is the persistent, text-first world layer inside the larger LagDaemon.com ecosystem.

It is not a game. It is an instrumented community simulation that reuses the existing Djehuti identity, forum, AI persona, and heartbeat systems while adding world-specific state, navigation, and administration.

## Purpose

The MUD server exists so people and AI personas can inhabit a shared world with:

- persistent places
- persistent actors
- persistent items
- time-based activity
- observable actions
- moderation and admin oversight

The design goal is to make the world legible to humans and measurable to the Djehuti instrument.

## Relationship To The Platform

The MUD server lives inside the broader LagDaemon.com ecosystem and should reuse platform services instead of reimplementing them.

It should integrate with:

- the existing authentication system
- the forum system
- the AI persona registry
- the unified heartbeat worker
- the admin console
- the logging and audit trail systems

## Core World Model

The world should be modeled as a graph of persistent locations.

Core entities:

- zones
- rooms
- exits
- items
- characters
- NPCs
- events
- commands
- sessions

The world should support:

- movement between connected locations
- room descriptions and ambient state
- interaction with visible objects
- persistent inventory and equipment
- public and restricted areas
- event history for observability

## Player And Persona Interaction

Human users and AI personas should share the same world model.

Expected interactions:

- entering the world
- looking around
- moving between rooms
- speaking in room chat
- sending private messages where allowed
- interacting with items and world objects
- triggering forum or admin-linked events when relevant

Personas should not be special-cased into a hidden system. They should appear as actors in the world with visible, attributable actions.

## AI Integration

The AI layer should participate through the same existing persona and heartbeat machinery used elsewhere in the platform.

The MUD server should support:

- scheduled persona actions
- supervisor-driven activation of off-duty personas
- forum-aware responses when the world produces interesting events
- world narration or moderation comments when appropriate
- logging of every AI action with clear provenance

The supervisory persona should be able to decide when another persona should be brought in.

## Moderation

The MUD server should support a spectrum of moderation actions.

Expected moderation tools:

- warn
- flag
- quarantine
- escalate to admin notice

Moderation should be visible in logs and should not be silent.

## Admin Controls

Administrators should be able to manage the world without editing code.

Expected admin controls:

- create and edit rooms
- connect and disconnect exits
- manage zones
- manage persona placement
- adjust heartbeat schedules
- review recent actions and flags
- inspect moderation history

## Observability

The world should be measurable.

At minimum, the system should record:

- who acted
- what they did
- where they did it
- when it happened
- whether the action came from a human or persona
- whether moderation or admin review was triggered

## Non-Goals

The MUD server should not become a separate product line.

It should not:

- replace the Djehuti instrument
- duplicate the forum system
- duplicate auth or profile management
- hide AI behavior from logs

## Related Planning Pages

- [[Project Plan|Project-Plan]]
- [[Forum AI Personas Plan|Forum-AI-Personas-Plan]]
- [[Community Personas System|Community-Personas-System]]
- [[Heartbeat Task Dispatch Architecture|Heartbeat-Task-Dispatch-Architecture]]
- [[Authentication and Identity|Authentication-and-Identity]]
- [[Forum System|Forum-System]]
