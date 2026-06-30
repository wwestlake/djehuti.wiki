# Project Idea Server

Working title for the next lagdaemon.com game layer.

Project Idea Server is a hybrid multiplayer online role-playing game built on top of the existing lagdaemon.com platform. It combines a low-poly 3D world with a text-first interface, forum integration, and AI-driven world management. The design goal is to preserve the depth and social texture of a classic MUD while making the world easier to understand, browse, and inhabit from a modern browser.

The game should not be treated as a separate site. It is a new application layer that reuses the current API, authentication, forum, AI persona, and heartbeat infrastructure, while adding its own game-specific endpoints, world model, and client UI.

## Product Goals

- Preserve the social depth of text-based games.
- Add a visual layer that makes the world easier to navigate.
- Keep the game asynchronous so it can support a persistent community world.
- Reuse the existing lagdaemon.com identity and community systems.
- Make AI a managed system component, not an isolated novelty.

## Design Principles

- The browser client should feel lightweight and readable.
- Text remains authoritative. The 3D view is a visualization layer, not the source of truth.
- World state must persist across sessions.
- Player action should be fast enough for casual play but deep enough for long-term progression.
- AI actions should be explainable, rate-limited, and visible in the logs.
- The game should degrade gracefully on modest hardware.

## User Experience

The core screen is split into two cooperating panes:

- a top 3D viewport for movement, item placement, avatars, and scene context
- a bottom text terminal for commands, descriptions, speech, and system feedback

The text terminal is the primary interaction surface. The 3D view supports:

- click-to-move navigation
- item highlighting
- room previews
- social presence
- persistent environmental objects

The terminal supports classic commands such as:

- `north`, `south`, `east`, `west`
- `look`
- `take`
- `drop`
- `say`
- `whisper`
- `use`
- `build`

## World Model

The world is composed of persistent rooms, items, entities, and messages.

### Rooms

Rooms are authored by players, AI, or the system. Each room has:

- a unique identifier
- a title
- a description
- tags
- coordinates or a zone reference
- ownership or stewardship metadata
- access rules

### Items

Items are tangible world objects with game meaning.

- Tools can unlock interactions.
- Materials can be consumed by crafting.
- Decorative objects can carry text labels or messages.
- Special items can store lore, instructions, or social status.

### Messages

Messages can be attached to objects, signs, buildings, or locations.

- A player can leave a carved stone with a warning.
- A sign can advertise an in-world event.
- A lantern could include a hidden note.
- A room can preserve history through layered messages.

## Gameplay Loop

The loop should support both short sessions and long-running participation.

1. Enter the world.
2. Read the room and inspect nearby objects.
3. Move, gather resources, or interact with other players.
4. Build, trade, craft, or explore.
5. Leave behind persistent traces for others to find.
6. Return later to see how the world changed.

The game should make it easy to:

- wander and discover
- build things for others
- leave messages or warnings
- join communal projects
- advance through earned resources

## AI System

The AI layer is split into two tiers.

### Supervisory AI

This is the server-side game master layer. It can:

- moderate room content
- respond to player assistance requests
- generate contextual NPC dialogue
- trigger events based on the economy or world state
- post world bulletins into a dedicated forum
- decide when a bot or persona should be activated

This AI should be observable through admin logs and heartbeat status.

### BYOB AI

BYOB means the player can provide their own API key for a personal bot companion.

BYOB capabilities can include:

- following the player as a sidekick
- helping automate routine tasks
- building rooms from player-approved prompts
- farming low-level resources
- speaking in a custom personality

BYOB should be opt-in, clearly labeled, and isolated from the supervisory AI.

## Authentication and Community Integration

The game uses the existing lagdaemon.com identity system.

- Player accounts are the same accounts used on the forum.
- Forum events can be cross-posted from the game.
- Game announcements can appear in the community feed.
- Game-specific discussions can live in dedicated forum categories.

This keeps the game anchored to the existing community rather than becoming a disconnected side project.

## Economy

The economy is intentionally throttled.

### Play Credits

Each user gets a baseline monthly allotment of play credits.

- credits limit world writes, builds, heavy actions, or AI calls
- credits encourage meaningful decisions
- credits keep the world from being spammed

### Backer Tiers

Existing support tiers can increase the monthly credit allotment.

- higher tiers can unlock larger build budgets
- premium zones can check status before entry
- supporters can receive quality-of-life advantages without breaking the game economy

### One-Time Purchases

Optional one-time purchases can support non-breaking premium items.

- cosmetic skins
- avatar variants
- title badges
- land deeds
- account credit packs

The game should avoid pay-to-win mechanics.

## Technical Architecture

The new app should sit beside the current web stack and reuse as much as possible.

### Reused Systems

- existing authentication
- existing forum system
- existing AI persona registry
- existing heartbeat dispatcher
- existing admin console patterns
- existing notification and moderation conventions

### New Systems

- world state tables
- room and zone management
- item and crafting rules
- movement and adjacency rules
- game-specific API endpoints
- browser client for the split UI

### Suggested Boundaries

- `ProjectIdea.Api`
- `ProjectIdea.Web`
- `ProjectIdea.Core`

The implementation should keep the game logic separate from the forum and dashboard logic, but share the platform services where sensible.

## Data Model Sketch

Likely entities include:

- players
- avatars
- zones
- rooms
- room connections
- items
- inventories
- recipes
- world events
- world messages
- credit balances
- bot profiles
- AI action logs

## Game AI and Heartbeat Ideas

The heartbeat system can manage the live game world.

- spawn periodic world events
- advance NPC schedules
- process async crafting queues
- run moderation on user-built content
- post system bulletins to the forum
- trigger BYOB companion tasks when players are offline

## Safety and Moderation

Because the game is user-authored and AI-assisted, safety has to be first-class.

- user-generated rooms should be moderated before becoming visible
- dangerous or abusive world content should be quarantined
- AI-generated text should be logged
- admin review should be available for escalations
- bot behavior should be rate-limited and auditable

## Phases

### Phase 1

- define world schema
- define player identity mapping
- define the split UI shell
- define the command protocol

### Phase 2

- implement room traversal
- implement inventory and items
- implement world persistence
- implement basic text descriptions

### Phase 3

- add AI supervision
- add BYOB support
- add world event posting
- add admin controls

### Phase 4

- add crafting
- add resource economy
- add social systems
- add premium zones and backer logic

## Creative Extensions

These are worth discussing before implementation:

- A shared in-world "town bulletin" board that mirrors major events to the forum.
- Seasonal world states that change the available resources or NPC behavior.
- Player-built districts with local governance and signage.
- Relic objects that record a short history of their ownership chain.
- A mentor system where experienced players can sponsor new players into a starting zone.
- A "dream layer" or astral zone that is mostly text-driven and lightly visual, for AI-driven exploration.
- A cartographer role that can map discovered rooms and publish maps to the forum.
- A world radio or messenger system that creates in-character news broadcasts.

## Open Questions

- Should rooms be strictly grid-based, or can they use graph connections with optional coordinates?
- Should BYOB companions consume credits on a timer, per action, or both?
- How much of the world should be fully persistent versus resettable seasonal content?
- Should premium zones be purely convenience, cosmetic, or gated by both support tier and in-world progression?
- Should the game’s AI supervise only content and events, or also moderate player economy anomalies?

## Relationship To Existing Docs

This spec extends the existing platform ideas documented in:

- [[Application Overview]]
- [[System Architecture]]
- [[Forum System]]
- [[Community Personas System]]
- [[Heartbeat Task Dispatch Architecture|Heartbeat-Task-Dispatch-Architecture]]

