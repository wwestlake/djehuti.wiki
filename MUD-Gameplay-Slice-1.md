# MUD Gameplay Slice 1

This page defines the first real gameplay slice for the LagDaemon MUD.

The goal of Slice 1 is not to finish the whole game. The goal is to move from a movement test shell to a playable micro-loop with rooms, objects, reading, inspection, and a few small discoveries.

## Slice Goal

Give a player enough to do that the world feels like a game within the first few minutes.

That means the player should be able to:

- enter the world
- look around
- move through several rooms
- notice objects
- inspect objects
- read objects
- carry at least one item
- use commands that feel like MUD commands instead of debug commands

## Starter Area

Slice 1 uses the existing keep layout:

- Gatehouse
- Watch Tower
- North Hall
- Bell Chamber
- Throne Room

This is enough space for a first playable loop without overbuilding.

## First Command Set

Slice 1 command priority:

- `look`
- `examine <thing>`
- `read <thing>`
- `inventory`
- `say <text>`
- `emote <action>`
- movement commands

These commands are enough to create exploration, inspection, and expression.

## First Objects

Slice 1 should include a small set of memorable starter objects:

- `brass-ledger` in the Gatehouse
- `survey-map` in the Watch Tower
- `bronze-bell` in the Bell Chamber
- `sealed-notice` in the Throne Room

These objects should support at least one of:

- description
- readable text
- portability
- hinting at future routes or mechanics

## First Player Loop

The intended first-session loop is:

1. arrive in the Gatehouse
2. `look`
3. notice the brass ledger
4. `examine ledger`
5. `read ledger`
6. move to another room
7. find the survey map
8. read the survey map and learn the room layout
9. continue into the keep
10. discover at least one room-specific object with lore or a hint

This is enough to establish place, tone, and command expectations.

## Tone

Slice 1 should communicate:

- old keep
- strange institution
- AI-research-adjacent culture
- records, notices, maps, bells, and machinery
- curiosity over combat

The player should feel like they entered a world with history, not a blank prototype.

## Not In Slice 1

Do not overload this slice with:

- combat systems
- classes
- stats complexity
- crafting
- full faction systems
- deep inventory rules
- puzzles that require large supporting systems

Slice 1 is about making the world feel real and playable quickly.

## Follow-On Slice

Slice 2 should add:

- `get` and `drop`
- simple usable objects
- doors or locked routes
- a first small puzzle chain
- visible occupants
- persona presence in-world
