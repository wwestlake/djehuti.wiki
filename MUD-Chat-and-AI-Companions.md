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

The platform should support two companion operating models:

- platform-managed companion AI
- BYO OpenAI key companion AI

## Companion Rules

The AI companion model should follow these rules:

- slot-bound, not additional
- the companion occupies one real character slot
- the companion has its own inventory
- the companion has its own currency balances
- the companion has its own room presence
- the companion speaks and acts under its own character identity

This keeps companions compatible with the roster system rather than creating a second inconsistent model.

## BYO OpenAI Key Support

Paid users should be able to bring their own OpenAI API key and attach it to a companion-capable character.

This should be treated as a premium configuration option, not the default requirement for using the MUD.

### Core BYO Rules

- the player provides their own OpenAI API key
- the key is used only for that player's companion features
- the companion still consumes a normal character slot
- BYO key support does not bypass realm, roster, moderation, or logging rules
- the player should be able to enable, disable, rotate, or remove the key

### Why Support BYO

BYO support gives players:

- more control over model cost
- more control over model usage
- a path to higher-activity companion play without making the platform absorb every token cost
- a premium personalization feature for serious players

### Security Requirements

Player-provided API keys are sensitive credentials and must be treated that way.

The implementation should require:

- encrypted storage at rest
- masked display in the UI
- no plaintext echo after save
- clear owner-only access controls
- server-side use only
- audit logging for add, remove, and rotate events

The key should never be exposed to other players, never embedded in client code, and never shown back in full after initial entry.

### Scope Control

BYO key usage should be scoped only to companion behaviors explicitly covered by the product.

Examples:

- chat responses
- autonomous gathering or crafting decisions
- scheduled offline actions
- character-flavored roleplay speech

It should not become an unrestricted raw model playground through the MUD UI.

### Product Positioning

The cleanest first product model is:

- paid tier unlocks eligibility for AI companion features
- BYO OpenAI key is an optional add-on configuration for those eligible users

That means the player is paying for the feature surface and platform integration, while optionally supplying their own model spend.

### Usage Controls

The BYO model should define:

- which actions are allowed to invoke the model
- per-character activity limits
- optional token or action budgeting
- online vs offline usage windows
- emergency kill switch for abusive or runaway behavior

### Failure Behavior

If a BYO key fails, expires, hits quota, or is removed:

- the companion should fail gracefully
- the character should remain intact
- the player should get a clear status message
- the system should stop autonomous AI activity rather than degrade into broken spammy behavior

### Moderation Still Applies

BYO does not weaken trust and safety rules.

Even when the player supplies the model key:

- moderation applies
- logging applies
- disclosure policy applies
- social-mode guardrails apply
- rate limits apply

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

- whether BYO OpenAI key support is available at the first companion launch or in a follow-on slice
- whether BYO is limited to certain paid tiers or any paid tier with companion access
- whether platform-managed AI and BYO AI can coexist on the same account
- whether BYO usage needs separate per-day or per-character caps even when the player pays the model bill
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
