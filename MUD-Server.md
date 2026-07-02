# MUD Server

The MUD server is a real text-based multiplayer game inside the larger LagDaemon.com ecosystem.

It is not the science instrument itself. It is a game layer hosted by a science-and-AI site. The game should be fun to explore and play on its own, while also fitting the site's identity, themes, personas, and community.

## Purpose

The MUD exists to give the site a persistent playable world where:

- users can explore rooms and routes
- users can interact with objects and systems
- users can speak, emote, and leave traces of activity
- AI personas can appear as world actors
- admins can shape the world without editing code

The design goal is straightforward:

> Build a good, text-first game that belongs naturally inside a site about AI, research culture, and weird technical imagination.

## Relationship To The Platform

The MUD lives inside the broader LagDaemon.com ecosystem and should reuse platform services instead of reimplementing them.

It should integrate with:

- the existing authentication system
- the forum system
- the AI persona registry
- the unified heartbeat worker
- the admin console
- the logging and audit trail systems

The site is about science and AI. The MUD is the playable fiction and social layer that expresses that identity in game form.

## Game Identity

The MUD should feel like:

- a real game, not a demo shell
- text-first and command-driven
- persistent and social
- strange, thoughtful, and atmospheric
- shaped by research, archives, AI, laboratories, keeps, towers, machines, records, and hidden systems

It does not need to be a combat grinder or a clone of stock fantasy MUDs. It should have stronger world identity than that.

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
- visible occupants
- interaction with visible objects
- persistent inventory and equipment
- account-owned multi-character rosters with per-character state
- public and restricted areas
- event history and moderation history
- map-aware navigation and discovery
- multiple themed realms connected by shared hub logic

## Core Player Loop

The basic loop should be:

1. enter the world
2. look around
3. move through rooms
4. inspect objects and people
5. collect, use, read, open, unlock, or manipulate things
6. speak and emote
7. discover new routes, tools, secrets, and personas

This is the minimum loop that makes the MUD feel like a game rather than a static shell.

## Command Surface

The command surface should be rich enough to support actual play.

### Movement

- `north`, `south`, `east`, `west`, `up`, `down`, `in`, `out`
- `go <exit>`
- `enter <place>`
- `leave`

The exit model should also support typed travel links such as:

- stairs up / down
- elevators
- ladders
- portals
- gates

### Perception

- `look`
- `look <thing>`
- `look at <thing>`
- `examine <thing>`
- `read <thing>`
- `search`
- `scan`
- `where`

### Communication

- `say <text>`
- `whisper <person> <text>`
- `tell <person> <text>`
- `reply <text>`
- `shout <text>`
- `emote <action>`

The social identity on these channels should always be the active character, never the underlying account.

### Object Interaction

- `get <item>`
- `drop <item>`
- `put <item> in <container>`
- `give <item> to <person>`
- `use <item>`
- `open <thing>`
- `close <thing>`
- `lock <thing>`
- `unlock <thing>`
- `push <thing>`
- `pull <thing>`
- `turn <thing>`
- `press <thing>`

### Character State

- `inventory`
- `equipment`
- `status`
- `score`
- `help <topic>`
- `commands`

### Admin / Builder Commands

These should remain admin-only while the system is young:

- `goto <room>`
- `summon <player>`
- `teleport <player> <room>`
- `spawn <thing>`
- `echo <message>`

## Content Direction

The strongest content direction is not generic monsters-and-loot fantasy.

The strongest content direction is:

- keeps
- watch towers
- archives
- laboratories
- engine rooms
- libraries
- council chambers
- machine vaults
- sealed doors
- terminals, ledgers, bells, maps, and strange devices

The MUD should also support multiple realm styles under one unified world model, beginning with:

- medieval
- sci-fi

The site is about AI and science. The game should borrow that identity through setting, objects, factions, and characters, not through sterile jargon.

## Player And Persona Interaction

Human users and AI personas should share the same world model.

Expected interactions:

- entering the world
- looking around
- moving between rooms
- speaking in room chat
- sending private messages where allowed
- interacting with items and world objects
- encountering personas as visible inhabitants of the world
- triggering forum or admin-linked events when relevant

Personas should not be hidden machinery. They should appear in the world as characters with visible actions, locations, and style.

## Character Roster Model

The MUD should support more than one playable character per account.

Core expectations:

- free users can have one starter character in each realm
- paid tiers can unlock additional character slots
- paid extra slots can be placed in any realm
- each character has separate inventory, balances, progression, and room state
- characters do not transfer wealth, items, or identity across realm boundaries
- realm-specific currencies must remain compatible with the multi-character model

This is a roster system, not a shared account inventory pool.

## AI Integration

The AI layer should participate through the same existing persona and heartbeat machinery used elsewhere in the platform.

The MUD server should support:

- scheduled persona actions
- supervisor-driven activation of off-duty personas
- persona movement between rooms
- persona speech, emotes, and object interaction
- future AI companion characters occupying normal player character slots
- forum-aware responses when the world produces interesting events
- logging of every AI action with clear provenance

The supervisory persona should be able to decide when another persona should be brought in.

## Moderation

The MUD should support a spectrum of moderation actions.

Expected moderation tools:

- warn
- mute
- flag
- quarantine
- teleport out
- escalate to admin notice

Moderation should be visible to admins and supported by logs.

## Admin Controls

Administrators should be able to manage the world without editing code.

Expected admin controls:

- create and edit zones
- create and edit rooms
- connect and disconnect exits
- manage persona placement
- adjust heartbeat schedules
- review recent actions and flags
- inspect moderation history
- access a gameplay console for testing

## Non-Goals

The MUD should not:

- replace the Djehuti measurement instrument
- duplicate the forum system
- duplicate auth or profile management
- become a generic fantasy clone with no site identity
- hide AI behavior from admins

## Related Planning Pages

- [[Project Plan|Project-Plan]]
- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Multi-Character System|MUD-Multi-Character-System]]
- [[MUD Chat and AI Companions|MUD-Chat-and-AI-Companions]]
- [[Forum AI Personas Plan|Forum-AI-Personas-Plan]]
- [[Community Personas System|Community-Personas-System]]
- [[Heartbeat Task Dispatch Architecture|Heartbeat-Task-Dispatch-Architecture]]
- [[Authentication and Identity|Authentication-and-Identity]]
- [[Forum System|Forum-System]]
