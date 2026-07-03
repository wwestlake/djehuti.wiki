# MUD Realm Roadmap

This page defines the planned realm expansion roadmap for the LagDaemon MUD.

The goal is to expand from the current 2 active realms to 5 total realms, with each realm offering a distinct identity, resource economy, crafting style, and exploration model.

## Purpose

Realm expansion should make the MUD feel like a real multiverse rather than one map with different decoration.

Each realm should:

- have a clear thematic identity
- support its own resources and recipes
- encourage a different play mood or player behavior
- remain compatible with the same shared account, roster, admin, and event systems
- support future graphical interpretation without requiring a redesign

## Current Realms

### Medieval

- core verb: recover
- content style: keeps, halls, vaults, shrines, buried ruins
- gameplay tone: old authority, relics, hidden chambers, practical crafting

### Sci-Fi

- core verb: repair
- content style: docks, stations, wrecks, conduits, signal systems
- gameplay tone: salvage, systems, technical survival, machine spaces

## Planned Expansion Realms

### Realm 3: The Veil

- slug: `veil`
- core verb: reveal
- theme: mirrors, ash, memory, names, thresholds, lantern light
- player fantasy: seeker, ritual explorer, trespasser
- tone: eerie, elegant, dreamlike

The Veil is the strongest next addition because it creates the largest tonal and mechanical separation from the existing 2 realms.

Expected gameplay focus:

- hidden paths
- symbolic crafting
- lore fragments
- item-reactive doors
- state-sensitive rooms

Starter zones:

- Mirror Court
- Ash Garden
- House of Masks
- Hushed Catacombs
- Lantern Causeway

Starter resources:

- mirror shard
- black wax
- whisper reed
- moon-salt
- pale resin
- grave thread

Starter craftables:

- ward candle
- mirror key
- hush veil
- echo charm
- revenant ink

### Realm 4: The Wild March

- slug: `wild-march`
- core verb: forage
- theme: forests, marshes, cliffs, camps, shrines, trails
- player fantasy: ranger, tracker, forager, scout
- tone: adventurous, earthy, dangerous

The Wild March is the most practical large-scale expansion realm. It can support a broad amount of content quickly while giving the game a more classic exploration-and-survival space.

Expected gameplay focus:

- searching
- harvesting
- route finding
- survival loops
- terrain-aware navigation

Starter zones:

- Pineward
- Mire Fen
- Red Cliff
- Hunter's Camp
- Broken Shrine

Starter resources:

- pine resin
- flint shard
- marsh herb
- hide strip
- river reed
- antler tine

Starter craftables:

- field torch
- snare line
- herbal poultice
- trail marker
- bone whistle

### Realm 5: The Drowned Reach

- slug: `drowned-reach`
- core verb: salvage
- theme: flooded ruins, pressure halls, glass tunnels, coral vaults, submerged archives
- player fantasy: diver, wreck runner, tide scholar, salvager
- tone: haunting, alien, beautiful

The Drowned Reach is the most visually distinctive late expansion realm. It adds pressure-space logic, submerged routes, and salvage-focused discovery.

Expected gameplay focus:

- salvage
- environmental route gating
- safe-pocket navigation
- submerged archive discovery
- pressure and seal logic

Starter zones:

- Glass Causeway
- Coral Vault
- Pressure Gate
- Silt Archive
- Tide Engine

Starter resources:

- coral fiber
- brine crystal
- kelp cord
- pressure seal
- pearl dust
- tide ink

Starter craftables:

- pressure wrap
- glow lure
- salt lens
- tide key
- reef lantern

## Target Realm Count

The long-term first-wave target is 5 total realms:

- Medieval
- Sci-Fi
- The Veil
- The Wild March
- The Drowned Reach

## Recommended Release Order

1. The Veil
2. The Wild March
3. The Drowned Reach

## Why This Order

### The Veil first

- strongest increase in identity
- strongest lore and mystery payoff
- gives the game a third mood immediately

### The Wild March second

- easiest to scale quickly
- supports lots of search, harvest, and resource content
- broadens player appeal

### The Drowned Reach third

- most specialized environmental identity
- benefits from lessons learned during the first 2 expansion realm builds

## Realm Design Rule

Each realm should own a distinct primary gameplay verb:

- Medieval: recover
- Sci-Fi: repair
- The Veil: reveal
- The Wild March: forage
- The Drowned Reach: salvage

This helps keep realm identity clear even as the world grows.

## Shared Realm Structure

Every realm should continue to use the same world model:

- portal access from the threshold hub
- realm-tagged zones
- rooms inside zones
- exits between rooms
- items and readable objects
- resources and recipes
- lore figures and NPC presence

Adding a new realm should remain a world-building task, not an engine rewrite.

## Starter Scope Per New Realm

Each new realm should launch with at least:

- 1 start room
- 5 zones
- about 20 starter rooms
- at least 6 resources
- at least 5 important recipes
- at least 5 memorable lore figures or NPC presences

## Navigation Expectations

Each realm should have at least 1 signature navigation behavior.

Examples:

- The Veil: hidden exits and item-reactive doors
- The Wild March: trail logic and terrain routes
- The Drowned Reach: sealed passages and safe-zone traversal

The game should keep supporting stairs, elevators, portals, gates, doors, and other exit types as needed by realm fiction.

## Content Standards

Every room should include:

- a clear identity
- a lore hook
- a gameplay purpose

Every zone should include:

- at least 1 readable object
- at least 2 resource sources
- at least 1 strong NPC or lore presence

## Graphics Readiness

The realm roadmap is content-first, not art-first.

The system should remain ready for:

- maps
- illustrated room cards
- resource and crafting icons
- later generated scene assets
- eventual richer environmental interpretation

The MUD design defines the logic. Future graphics systems should render from that logic.

## Phase Plan

### Phase 1

- stabilize the current Medieval and Sci-Fi content loops
- finalize The Veil specification
- build The Veil starter content

### Phase 2

- finalize The Wild March specification
- build The Wild March starter content

### Phase 3

- finalize The Drowned Reach specification
- build The Drowned Reach starter content

### Phase 4

- deepen all 5 realms with more rooms, more resources, more recipes, stronger maps, and richer lore

## Success Criteria

The roadmap succeeds when:

- the MUD supports 5 clearly distinct realms
- each realm has its own recognizable gameplay identity
- players can choose different play moods and progression loops by realm
- realm resources and recipes feel native to that realm
- the world is ready for continued AI-assisted expansion and future graphical layers

## Related Pages

- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[MUD Multi-Character System|MUD-Multi-Character-System]]
- [[MUD World Content|MUD-World-Content]]
- [[MUD Realm: The Veil|MUD-Realm-The-Veil]]
- [[MUD Realm: The Wild March|MUD-Realm-The-Wild-March]]
- [[MUD Realm: The Drowned Reach|MUD-Realm-The-Drowned-Reach]]
