# MUD Multi-Character System

This page defines the roster-based character system for the LagDaemon MUD.

The goal is simple:

- one player account
- one or more distinct characters
- each character lives as an independent in-world identity
- each realm gives free players a starter character
- paid tiers unlock additional character lives, not just cosmetic slots

This is not meant to be a throwaway alt system. It is meant to support households, specialists, stashes, and separate stories inside the same larger universe.

## Core Concept

Players do not just create a single avatar. They build a roster.

Each account can hold one or more characters. Every character is a separate in-world life with:

- its own name
- its own inventory
- its own balance or balances
- its own rank, reputation, and progression
- its own room placement and play history

Nothing should be shared automatically.

Characters do not move wealth, items, or identity across realm boundaries.

## Realm-First Character Model

The roster system should be realm-aware from the start.

Core rule set:

- each realm grants one free starter character
- players may create characters in any available realm
- every additional character beyond the free realm starters uses the paid slot pool
- characters are locked to the realm where they were created
- no wealth transfer between realms
- no item transfer between realms
- no character transfer between realms

This lets a free player sample each realm while preserving separate economies and identities.

## Free And Paid Entitlements

The entitlement model should have two layers:

### Free Realm Starters

Each realm grants one free character slot.

With five live realms, a free player can have one starter character in each:

- Medieval
- Sci-Fi
- The Veil
- The Wild March
- The Drowned Reach

This is not a shared free pool. It is one starter life per realm.

### Paid Slot Pool

Paid tiers unlock extra character slots that can be used in any realm.

Those paid slots are shared across the whole roster.

Example:

- if a player has three paid slots, they can place all three in medieval, all three in sci-fi, or split them across realms however they want

The only rule is that the first free character in each realm uses that realm's free starter entitlement before paid slots are consumed.

## Slot Tiers

The first tier model should be:

- Free: 1 character per realm
- Tier 1: 3 character slots
- Tier 2: 6 character slots
- Tier 3: 9 character slots
- Tier 4: 12 character slots
- Tier 5: 15 character slots

The value proposition is additional playable lives.

Later tiers may add convenience or prestige features, but the first implementation should treat slot count as the primary benefit.

## Extra Single-Slot Add-On

In addition to normal tiers, the system should support a paid extra-slot add-on.

The first commercial model should assume:

- Patreon add-on: one extra character slot for `$5/month`

This add-on should stack on top of the paid slot pool rather than replacing tier entitlements.

That means a player can gain more space by:

- upgrading account tier
- keeping their current tier and buying one or more extra slot add-ons

## Character Independence

Each character should own its own:

- inventory
- equipped items
- currency balances
- recipes learned if the game uses recipe knowledge
- rank or title
- faction or reputation standing
- current room and realm presence
- action history relevant to moderation and auditing

This keeps each character meaningful.

## Roleplay Stats

Characters support light roleplay-facing stats:

- presence
- wit
- resolve
- lore
- craft
- guile

**Resolved:** stats are point-assigned at creation, not grown by play (see Character Creation and Archetypes below). All six stats currently function as flavor and future hooks — none of them are wired into a mechanical outcome yet. When that changes, this section should document exactly which check reads which stat.

## Character Archetypes and Point-Buy Creation

Every character in a realm used to be mechanically identical (every stat hardcoded to 1). Character creation now works in two layers:

### Archetypes (background choice)

Each realm offers a short list of thematic backgrounds. Choosing one:

- applies a fixed stat bonus to two specific stats (not player-chosen — the archetype defines which two)
- grants a themed starter item in place of a generic one

Archetypes exist so that "a Medieval character" and "a Sci-Fi character" aren't the whole story — a Squire and a Hedge Witch should feel different from turn one, before either has played a single turn.

### Dice-rolled base stats and bonus pool

**Revised:** the original design fixed a 6-point pool to spend across the six stats — but 6 points across 6 stats meant "1 in everything" was the effortless, obvious allocation, which quietly reproduced the exact "every stat is 1" flatness this whole system was built to get away from. Replaced with dice rolls, matching classic tabletop practice (3d6):

- Each of the six base stats is rolled independently: sum of three dice, 1-6 each (3d6, range 3-18).
- A separate roll, using the same 3d6 method, determines the size of a **bonus point pool** (also range 3-18).
- The player then distributes that bonus pool across the six stats however they like — no per-stat cap, no cap on the final value. A player can dump the whole pool into one stat if they want to build a specialist.
- Rolling is one-shot: once a character is created the roll locks in. No reroll after creation (players can reroll before creating, since the roll and the character-create call are separate steps).

Final stat value = rolled base (3-18) + archetype bonus (0, 1, or 2) + player-allocated bonus points (0 to the full pool size, no per-stat ceiling).

Implementation: `POST /api/mud/characters/roll` rolls and holds the result server-side (in-memory, keyed by user id — not persisted, since losing an unfinished roll to a deploy just means rolling again) until the player calls `POST /api/mud/characters`, which validates the submitted allocation sums to exactly the held roll's bonus pool.

## Skills

Skills belong to the character, not the account:

- searching
- crafting
- navigation
- lorekeeping
- negotiation
- devices
- survival

**Resolved (for this pass):** skills stay decorative. Wiring skills into real outcomes (does Negotiation affect vendor prices, does Crafting affect craft success or quality, does Searching affect search results) is a distinct, larger mechanical project and was deliberately deferred rather than bolted on alongside character creation, currency, and portraits. This is the next open question once skills matter is picked back up: growth by use, discovery, training, rank, or a hybrid.

## Character Appearance and Identity

Beyond name and display name, characters support:

- **Bio / description text** — a short free-text field the player sets, shown to other players via `examine <character>`. Separate from the portrait; either can exist without the other.
- **Portrait image** — an optional uploaded image, shown on the character sheet and roster. Uploads go through the existing generic media system (`/api/media/upload-url` + `/api/media/confirm`, module `mud-character-portrait`, contextId = character id) rather than a bespoke upload path — the character record just stores the resulting URL.
- **Earned title** — achievements already exist (mud-crafter, mud-realmwalker, mud-torchbearer, and others). The character sheet surfaces the highest-tier or most recent achievement as a displayed title next to the character's name. This is a display feature only; it does not change the underlying achievement system.

## Account Layer vs Character Layer

The system should separate account identity from character identity.

### Account Layer

The existing Djehuti user account remains the real owner for:

- authentication
- billing and tier entitlement
- admin role checks
- audit ownership
- roster management

### Character Layer

Each character should carry the game-facing state for:

- location
- progression
- inventory
- currencies
- social presence in the world
- world actions and logs

The player signs into an account, then selects which character enters the world.

## Character Selection Flow

The first intended flow is:

1. user opens the MUD app
2. system verifies the user is allowed into the current MUD surface
3. system shows the player's available character roster
4. user selects an existing character or creates one if a slot is open
5. selected character enters the world at its saved location or a defined starting point

This should support future expansion to wider registered-user access without changing the core model.

## Character Creation Rules

Character creation should enforce realm and slot entitlement rules automatically.

Rules:

- if the player has no character yet in a realm, they may create one there using the free realm starter
- if they already used the free starter for that realm, creating another character in that realm consumes a paid slot
- paid slots can be used in any realm
- character realm is permanent unless a future migration system is intentionally designed

## Character Deletion

Players should be able to delete characters, but it should be handled carefully.

When a roster is full and a player wants another character, the supported options should be:

- delete an existing character
- upgrade tier
- buy an extra slot add-on through Patreon

Deletion behavior should include:

- strong warning before delete
- recommendation to move or spend same-realm wealth first if desired
- clear notice that realm-locked wealth and items do not move elsewhere
- explicit confirmation flow

The first implementation should preferably support soft-delete or a recovery window if that can be done cheaply and safely.

Slot recovery rules:

- deleting a free realm starter character frees that realm's free starter slot
- deleting a paid-slot character returns one paid slot to the account pool

## Realm Boundary Rules

Realms are meant to stay distinct.

The first implementation should assume:

- no wealth transfer between realms
- no item transfer between realms
- no character transfer between realms
- no hidden universal account inventory
- no shared cross-realm wallet

This keeps realm identity and economy clean.

## Realm Economies

Each realm has its own currency, scoped per (character, realm) rather than per account. A character's home-realm currency has no meaning in a different realm reached through a Threshold portal — currency does not follow a character across realm boundaries.

**Resolved:** the original plan called for a tiered medieval currency (copper/silver/gold/gems as a harder premium layer). What actually shipped is simpler: one flat currency per realm, a single integer balance, no denominations. The names are flavor only — the underlying math is identical everywhere.

- Medieval — **crowns**
- Sci-Fi — **credits**
- The Veil — **shards**
- The Wild March — **resin marks**
- The Drowned Reach — **pressure chits**

There is no automatic or player-driven cross-realm conversion, and no tie-in to the real-money Patreon tier system — currency is earned entirely through play (selling to vendors, trading with other players).

### Vendors

Each realm's start room has an NPC vendor selling basic supplies and buying back crafted goods at a markup, so a brand-new character has an immediate, understandable reason to use currency without needing a quest system. Vendor catalogs are fully admin-editable (name, greeting, room, and per-item buy/sell prices) rather than hardcoded.

### Starter Kit

New characters are granted a modest amount of their realm's currency plus their archetype's themed starter item at creation, so play begins with something to do (buy, sell, or hold) rather than an empty inventory and an empty wallet.

## Display Identity

Each character should support its own display identity.

At minimum that means:

- character name
- display name if we want a more presentational label
- realm
- rank or earned achievement title
- roleplay stats
- skills
- bio / description text
- portrait image

This allows a player like Bill Westlake to log into the site, choose a specific character, and then fully inhabit that character in play.

## Data Model Direction

The multi-character system should introduce or support records for:

- account-owned character slots
- per-realm free starter eligibility
- paid extra slot entitlements
- optional Patreon-provided extra slot entitlements
- character profiles (including bio text and portrait URL)
- character stats
- character skills
- character archetype/background selection
- character inventory
- character currency balances (per realm, not a single account wallet)
- character realm association
- vendors and their buy/sell catalogs

This should be built so existing auth stays account-based while game persistence stays character-based and realm-aware.

## Admin Requirements

Admins should be able to:

- inspect a user's roster
- inspect each character's room, rank, and realm
- inspect inventory and balances
- grant, revoke, or repair slot access when needed

## First Implementation Slice

The first implementation slice should add:

- roster model bound to the existing user account
- one free starter character per realm
- paid slot entitlement model
- optional extra single-slot entitlement support
- character selection before entering the world
- character create and delete flows
- per-character inventory separation
- per-character currency tracking
- per-character display identity
- per-character roleplay stats
- per-character skill state

This gives the game a durable foundation without introducing cross-realm leakage.

## Open Design Decisions

Resolved:

- stats are set at creation via a 3d6 base roll per stat + archetype bonus + a 3d6-rolled bonus pool the player allocates, not grown by play
- skills stay decorative for this pass; wiring them into real outcomes is deferred, not abandoned
- currency is a single flat balance per (character, realm) — no tiered denominations

Still open:

- whether display name is editable independently from the character's canonical name
- whether character deletion uses soft-delete and recovery or hard-delete only
- whether extra Patreon slots can stack without limit or should cap at a defined maximum
- whether skills improve by use, authored unlocks, training systems, or a hybrid, once skill-driven outcomes are picked up
- whether vendor prices should ever vary by reputation or repeat-customer standing (raised in passing, not committed to)

## Related Pages

- [[MUD Server|MUD-Server]]
- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[Authentication and Identity|Authentication-and-Identity]]
- [[Project Plan|Project-Plan]]
