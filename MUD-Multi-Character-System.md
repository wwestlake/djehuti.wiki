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

With two launch realms, a free player can have:

- one medieval character
- one sci-fi character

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

Characters should support light roleplay-facing stats.

The first stat model should stay readable and flexible rather than overly crunchy.

Recommended starting stats:

- presence
- wit
- resolve
- lore
- craft
- guile

These can influence:

- dialogue and social checks
- access to lore and knowledge options
- crafting and repair choices
- deception or subtlety options
- faction and roleplay texture

## Skills

Skills should belong to the character, not the account.

Recommended first skill groups:

- searching
- crafting
- navigation
- lorekeeping
- negotiation
- devices
- survival

Skills should support growth by use, discovery, training, rank, or authored progression events.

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

Each realm should support its own economy style.

### Medieval / Fantasy

The medieval side should support:

- copper
- silver
- gold
- gems as higher-value or rarer exchange

This supports everyday trade plus a harder premium-style currency layer inside the fiction.

### Sci-Fi

The sci-fi side should support:

- credits

Credits should feel digital, ledger-based, and native to terminals, implants, ship systems, or institutional control.

There should be no automatic or player-driven cross-realm conversion at launch.

## Display Identity

Each character should support its own display identity.

At minimum that means:

- character name
- display name if we want a more presentational label
- realm
- rank or title
- roleplay stats
- skills

This allows a player like Bill Westlake to log into the site, choose a specific character, and then fully inhabit that character in play.

## Data Model Direction

The multi-character system should introduce or support records for:

- account-owned character slots
- per-realm free starter eligibility
- paid extra slot entitlements
- optional Patreon-provided extra slot entitlements
- character profiles
- character stats
- character skills
- character inventory
- character currency balances
- character realm association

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

The following decisions still need explicit resolution during implementation:

- whether display name is editable independently from the character's canonical name
- whether character deletion uses soft-delete and recovery or hard-delete only
- whether extra Patreon slots can stack without limit or should cap at a defined maximum
- whether stats are point-assigned at creation or grown by play
- whether skills improve by use, authored unlocks, training systems, or a hybrid

## Related Pages

- [[MUD Server|MUD-Server]]
- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[Authentication and Identity|Authentication-and-Identity]]
- [[Project Plan|Project-Plan]]
