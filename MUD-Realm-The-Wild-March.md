# MUD Realm: The Wild March

This page defines the full starter design spec for The Wild March, the planned fourth major realm of the LagDaemon MUD.

The Wild March is the frontier wilderness realm: forests, marshes, cliffs, camps, shrines, trails, and dangerous open country.

## Purpose

The Wild March exists to give the MUD a classic exploration-and-survival realm with strong resource density and broad expansion potential.

It should support:

- foraging
- searching
- tracking
- route discovery
- practical field crafting

## Core Identity

- realm name: The Wild March
- slug: `wild-march`
- core verb: forage
- player fantasy: ranger, tracker, scout, camp survivor
- tone: adventurous, earthy, dangerous

The Wild March should feel alive, exposed, and practical.

## Realm Fantasy

The Wild March is not a civilized realm. It is a borderland of old trails, weathered shrines, animal paths, ruined camps, and landscape memory.

The player should feel that survival and awareness matter more than ceremony or machinery.

## Design Pillars

### The land is the system

Terrain should matter. Trails, cliffs, marsh ground, and ridgelines should shape movement.

### Searching should pay off

This realm should have the strongest search-and-harvest loop of the early realm set.

### Practical crafting

Crafting should feel improvised, useful, and field-ready.

### Direction through landmarks

The realm should use strong environmental landmarks to aid orientation.

### Frontier mood

The player should feel a mixture of opportunity and exposure.

## Entry Model

The Wild March should eventually be entered through its own portal from the Threshold of Realms.

Start room:

- `march-gate`

The entry fiction should suggest leaving protected space behind and stepping into open country.

## Starter Zones

The first Wild March build should use 5 zones.

### Pineward

Tall forest, resin scent, logging traces, and old marker trees.

Functions:

- early gathering
- basic trail logic
- orientation through landmarks

### Mire Fen

Wet ground, reeds, insects, dark water, and hidden footpaths.

Functions:

- marsh resources
- route caution
- survival atmosphere

### Red Cliff

Wind, loose stone, high ledges, and watch points.

Functions:

- elevation-based movement
- lookout routes
- stronger traversal identity

### Hunter's Camp

Fires, drying racks, gear caches, old tents, and trap lines.

Functions:

- practical lore
- field-crafting identity
- a hub of useful objects

### Broken Shrine

A sacred ruin half claimed by wilderness.

Functions:

- deeper lore
- unusual finds
- stronger zone capstone feel

## Starter Room Scope

The first implementation should target about 20 rooms:

- 4 in Pineward
- 4 in Mire Fen
- 4 in Red Cliff
- 4 in Hunter's Camp
- 4 in Broken Shrine

## Resource Model

### Basic resources

- `pine-resin`
- `flint-shard`
- `river-reed`

### Mid-tier resources

- `marsh-herb`
- `hide-strip`
- `antler-tine`

### Rare resources

- `storm-feather`
- `amber-heartwood`
- `shrine-ash`

## Resource Meaning

- pine resin: binding, sealing, torch-making
- flint shard: spark, edge, field utility
- river reed: weaving, marking, signal use
- marsh herb: healing and poultice use
- hide strip: straps, lashings, field repairs
- antler tine: hooks, pins, whistles, small tools
- storm feather: signaling or rare traversal craft
- amber heartwood: durable core material
- shrine ash: sacred residue with special use

## Crafting Model

Crafting in The Wild March should feel practical and survival-oriented.

### Field Torch

- ingredients: pine resin, river reed
- purpose: light and route utility

### Snare Line

- ingredients: hide strip, river reed
- purpose: trap or field interaction support

### Herbal Poultice

- ingredients: marsh herb, pine resin
- purpose: recovery or special use gating

### Trail Marker

- ingredients: flint shard, amber heartwood
- purpose: route marking and orientation

### Bone Whistle

- ingredients: antler tine, river reed
- purpose: signal use, special interactions, or beast-response logic

### Shrine Bundle

- ingredients: shrine ash, marsh herb, hide strip
- purpose: deeper-zone offering or shrine interaction

## Navigation Rules

The Wild March should feel more open than the other realms, but not shapeless.

### Signature navigation behaviors

- trail logic
- landmark-based orientation
- terrain-sensitive routes
- optional high-risk shortcuts

### Environmental route types

- animal paths
- marsh crossings
- ridge trails
- cliff scrambles
- fallen-log bridges

## Search and Harvest

This realm should make `search` especially valuable.

Expected behaviors:

- find obvious loose resources
- reveal hidden gathers
- identify useful landmarks
- discover safer or faster routes

The Wild March is the best early realm for teaching the player that careful searching changes outcomes.

## Lore Delivery

Lore should come through:

- trail markers
- hunting notes
- camp journals
- shrine carvings
- weathered warning posts

The player should gradually learn:

- who lived off this land
- what still hunts here
- which routes are respected and which are feared
- what happened at the Broken Shrine

## NPC and Lore Presence

This realm should use practical figures rooted in place.

Good figure types:

- Trail Warden
- Fen Gatherer
- Cliff Watcher
- Camp Keeper
- Shrine Hermit

These figures should feel lived-in rather than theatrical.

## Starter Progression

### Phase 1

- March Gate
- Pineward
- Hunter's Camp
- basic resources
- first 2 recipes

### Phase 2

- Mire Fen
- Red Cliff
- route and landmark mastery
- mid-tier crafting

### Phase 3

- Broken Shrine
- rare materials
- deeper lore
- late-tier traversal tools

## Graphics Readiness

The Wild March should support future visuals such as:

- tree lines
- wetlands
- cliff paths
- camp silhouettes
- shrine ruins

It should remain readable both as text and as later map or scene interpretation.

## Success Criteria

The Wild March succeeds when:

- it feels materially different from every other realm
- searching and harvesting become central to play
- the player learns to navigate by terrain and landmark
- practical crafted tools matter to progress

## Related Pages

- [[MUD Realm Roadmap|MUD-Realm-Roadmap]]
- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[MUD World Content|MUD-World-Content]]
