# MUD Realm: The Drowned Reach

This page defines the full starter design spec for The Drowned Reach, the planned fifth major realm of the LagDaemon MUD.

The Drowned Reach is the submerged and pressure-haunted realm: flooded ruins, glass tunnels, coral vaults, drowned archives, and tide-shaped passages.

## Purpose

The Drowned Reach exists to add the most visually and environmentally distinct realm in the first expansion set.

It should support:

- salvage-driven exploration
- environmental route gating
- submerged archive recovery
- seal and pressure logic
- strange beauty mixed with danger

## Core Identity

- realm name: The Drowned Reach
- slug: `drowned-reach`
- core verb: salvage
- player fantasy: diver, wreck runner, tide scholar, recovered-world explorer
- tone: haunting, alien, beautiful

The Drowned Reach should feel ancient, flooded, and still partly functional.

## Realm Fantasy

The player moves through a realm where architecture and water have been negotiating for a very long time.

Some places are preserved behind seals. Others are open to the tide. Knowledge survives in fragments. Passage depends on understanding safe pockets, route timing, and what still holds.

## Design Pillars

### Environment is the challenge

The realm should not rely on combat pressure. The space itself should be the main challenge.

### Salvage is progression

Recovered materials should feel like remnants from a once-coherent world.

### Safe routes matter

The player should learn to identify which spaces are stable, which are open, and which require preparation.

### Beauty and danger coexist

The realm should feel alluring as well as hazardous.

### Ruin with logic

Water, glass, coral growth, and seal systems should shape the realm's identity consistently.

## Entry Model

The Drowned Reach should eventually be entered through its own portal from the Threshold of Realms.

Start room:

- `tide-gate`

The first room should establish:

- filtered light
- sealed architecture
- a visible return route
- immediate awareness that this realm obeys different environmental rules

## Starter Zones

The first Drowned Reach build should use 5 zones.

### Glass Causeway

A relatively stable access corridor of clear tubes and old stone.

Functions:

- safe orientation zone
- first salvage loop
- teaches sealed-route logic

### Coral Vault

An archive chamber overgrown with living reef structures.

Functions:

- resource gathering
- visual identity
- controlled risk

### Pressure Gate

A zone of locks, valves, gates, and transitional chambers.

Functions:

- environmental gating
- route control
- seal-based interaction

### Silt Archive

A drowned knowledge space where recovery is difficult but valuable.

Functions:

- lore-heavy exploration
- advanced finds
- stronger search reward

### Tide Engine

A deeper mechanical zone shaped by failing infrastructure and pulse-like water behavior.

Functions:

- capstone traversal space
- higher-tier salvage
- strong atmosphere and payoff

## Starter Room Scope

The first implementation should target about 20 rooms:

- 4 in Glass Causeway
- 4 in Coral Vault
- 4 in Pressure Gate
- 4 in Silt Archive
- 4 in Tide Engine

## Resource Model

### Basic resources

- `coral-fiber`
- `brine-crystal`
- `kelp-cord`

### Mid-tier resources

- `pressure-seal`
- `pearl-dust`
- `tide-ink`

### Rare resources

- `abyss-glass`
- `engine-nacre`
- `vault-salt`

## Resource Meaning

- coral fiber: binding and woven marine material
- brine crystal: residue, clarity, seal or lens use
- kelp cord: flexible lashing material
- pressure seal: environmental repair and route access
- pearl dust: fine reagent or optical material
- tide ink: recovered record medium
- abyss glass: rare deepwater clarity material
- engine nacre: machine-organic shell remnant
- vault salt: preserved archival residue

## Crafting Model

Crafting in The Drowned Reach should feel like making survival and salvage tools from recovered materials.

### Pressure Wrap

- ingredients: kelp cord, pressure seal
- purpose: supports environmental access or safe handling

### Glow Lure

- ingredients: brine crystal, coral fiber
- purpose: light, signaling, or attraction mechanic

### Salt Lens

- ingredients: pearl dust, brine crystal
- purpose: reading, scanning, or revealing detail

### Tide Key

- ingredients: pressure seal, tide ink
- purpose: opens restricted aquatic or archival mechanisms

### Reef Lantern

- ingredients: glow lure, coral fiber
- purpose: stronger guidance tool for darker passages

### Archive Capsule

- ingredients: vault salt, kelp cord, pressure seal
- purpose: protects or carries sensitive recovered lore

## Navigation Rules

The Drowned Reach should make traversal feel conditional and learned.

### Signature navigation behaviors

- sealed passages
- safe-pocket routes
- pressure-aware zone transitions
- environmental access controlled by crafted tools

### Important constraint

The realm should not become annoying or confusing.

The player should be able to read the environment and predict which spaces are stable, flooded, sealed, or risky.

## Search and Salvage

This realm should make recovery feel deliberate.

Expected behaviors:

- search to notice overlooked salvage
- read the environment for safe routes
- recover old materials from preserved spaces
- use crafted tools to access richer finds

## Lore Delivery

Lore should come through:

- preserved tablets
- flooded records
- tide-marked inscriptions
- broken glass terminals
- sealed reliquaries

The player should gradually learn:

- what this realm once was
- what drowned it
- what still functions within it
- why some knowledge was sealed instead of destroyed

## NPC and Lore Presence

The Drowned Reach should use sparse but memorable figures.

Good figure types:

- Tide Archivist
- Coral Keeper
- Gate Diver
- Pressure Warden
- Silt Choir

These should feel ancient, altered, or half-preserved rather than ordinary.

## Starter Progression

### Phase 1

- Tide Gate
- Glass Causeway
- Coral Vault
- first salvage loop
- first 2 recipes

### Phase 2

- Pressure Gate
- Silt Archive
- stronger environmental rules
- mid-tier crafting

### Phase 3

- Tide Engine
- rare resources
- advanced route unlocking
- late-tier salvage tools

## Graphics Readiness

The Drowned Reach should support future visuals such as:

- filtered underwater light
- coral growth over architecture
- glass tunnels
- silt clouds
- mechanical pressure gates

This makes it one of the strongest candidates for later visual scene work.

## Success Criteria

The Drowned Reach succeeds when:

- it feels visually and mechanically unlike every other realm
- the environment itself drives player behavior
- salvage and route access feel tightly connected
- recovered lore feels precious and difficult to obtain

## Related Pages

- [[MUD Realm Roadmap|MUD-Realm-Roadmap]]
- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[MUD World Content|MUD-World-Content]]
