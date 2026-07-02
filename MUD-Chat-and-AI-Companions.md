# MUD Chat and AI Companions

This page defines the social chat model and AI companion character model for the LagDaemon MUD.

It is a companion page to the multi-character roster system.

## Core Principle

Chat identity is the character.

Every character is socially distinct in the world.

That means:

- chat is never account-bound
- public identity is never account-bound
- a player's characters should not be linkable to one another through normal chat surfaces
- a medieval character and a sci-fi character owned by the same account should appear to other players as unrelated people

This matters because the roster system only works if each character feels like a separate life.

## Identity Separation Rules

The social layer should preserve character separation by default.

The system should not expose:

- account-level identity in chat
- account-linked name history in public channels
- cross-character profile joins visible to normal players
- public UI that reveals two characters belong to the same owner

Admins may still need audit visibility, but the player-facing social surface should remain character-first.

## Channel Types

The first chat model should support these channel categories:

### Realm or Local Chat

Visible to characters near one another within the same realm and local area.

Examples:

- tavern
- keep hall
- ship deck
- trading post

### Global or General Chat

A broader character-based channel not tied to immediate proximity.

This may be:

- realm-wide
- server-wide

The important rule is that the speaker is still the character, not the account.

### Party or Group Chat

Scoped to the character's active group.

### Whisper or Direct Message

Private character-to-character communication.

### Guild or Faction Chat

Scoped to faction or guild membership if those systems exist.

## Moderation Model

Moderation should also be character-first at the gameplay layer.

The system should support:

- block
- mute
- report
- spam throttling
- profanity filtering
- admin review logs

These controls should operate on the speaking character while still preserving admin-level audit linkage behind the scenes.

## Chat Persistence

The system should be built so chat persistence can be explicit rather than accidental.

The implementation should support a clear decision between:

- persistent scrollback per channel or character
- ephemeral session-only chat
- hybrid retention by channel type

This should be decided intentionally because it affects moderation, privacy, and roleplay continuity.

## AI Companion Characters

Paid tiers should eventually unlock AI companion characters.

An AI companion is not an extra pet or helper object bolted onto the player.

It is a real character slot occupied by an AI-driven character.

## Companion Rules

The AI companion model should follow these rules:

- slot-bound, not additional
- the companion occupies one real character slot
- the companion has its own inventory
- the companion has its own currency balances
- the companion has its own room presence
- the companion speaks and acts under its own character identity

This keeps companions compatible with the roster system rather than creating a second inconsistent model.

## Sociability Toggle

Players should control whether their AI companion is socially active.

The first design should support at least two modes:

- social
- solitary

### Social Mode

The companion may:

- chat
- trade
- interact with other player characters

### Solitary Mode

The companion may:

- move
- gather
- craft
- act in the world

But it should not initiate or respond to player-facing social interaction.

This should be a live setting the player can change, not a one-time setup choice.

## Realm Boundaries Still Apply

AI companions do not override realm rules.

That means:

- no cross-realm wealth transfer
- no cross-realm item transfer
- no cross-realm character transfer

If the companion uses a character slot in a realm, it remains bound by that realm's economy and movement rules just like any other character.

## Concurrency

The system should leave room for one of two operating models:

1. offline-only companion activity
2. simultaneous companion activity alongside the player's active character

This is a major design choice because it affects balance, server activity, and trust in the social layer.

The first implementation should not assume both without an explicit policy decision.

## Disclosure

The biggest policy question is whether an AI-controlled character must be visibly disclosed.

Possible approaches:

- clearly tagged as AI in chat and trade surfaces
- visible only in selected contexts
- not disclosed to normal players

This is not just a UI question. It directly affects trust, moderation, and social expectations.

## Guardrails

If AI companions can speak to real players, the system needs hard guardrails.

Minimum design needs:

- rate limiting
- spam prevention
- moderation review
- block and mute support
- anti-harassment controls
- limits on trade or market manipulation if companions participate economically

## First Implementation Direction

The first implementation slice does not need to ship the full AI companion system immediately.

It should first establish the social foundation:

- character-first chat identity
- channel model
- moderation hooks
- character-scoped social settings

Then later slices can add:

- AI companion slot occupation
- sociability toggle
- companion activity windows
- chat participation rules

## Open Decisions

The following decisions still need explicit resolution:

- whether AI companions must be visibly disclosed
- whether companions can act while the player is online
- whether companions can trade with real players
- how strict the social-mode safety rules must be before release
- whether chat history is persistent, ephemeral, or mixed by channel type

## Related Pages

- [[MUD Multi-Character System|MUD-Multi-Character-System]]
- [[MUD Server|MUD-Server]]
- [[Community Personas System|Community-Personas-System]]
- [[Forum AI Personas Plan|Forum-AI-Personas-Plan]]
- [[Heartbeat Task Dispatch Architecture|Heartbeat-Task-Dispatch-Architecture]]
- [[Project Plan|Project-Plan]]
