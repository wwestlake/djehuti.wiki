# MUD Realm: The Veil

This page defines the full starter design spec for The Veil, the planned third major realm of the LagDaemon MUD.

The Veil is the realm of mirrors, ash, names, thresholds, and ritual logic. It should feel eerie and dreamlike, but never random.

## Purpose

The Veil exists to add a realm that is neither old-world keep exploration nor science-fiction salvage.

It should create a different kind of play:

- slower observation
- symbolic crafting
- hidden-path discovery
- lore reconstruction
- state-sensitive movement

## Core Identity

- realm name: The Veil
- slug: `veil`
- core verb: reveal
- player fantasy: seeker, ritual explorer, trespasser, witness
- tone: eerie, elegant, dreamlike

The player should feel that the realm has rules, but those rules are not fully obvious at first.

## Realm Fantasy

The Veil is a place where memory leaves residue.

Mirrors hold echoes. Names matter. Doors respond to marked objects. Light is more than illumination. Some rooms only become legible after the player learns how to read them.

The realm should not feel like chaos. It should feel like hidden order.

## Design Pillars

### Mystery with rules

The realm should feel strange without becoming arbitrary.

If a path changes, the player should be able to learn why.

### Exploration over combat

The main reward is access, understanding, and recovery of meaning.

### Symbolic objects matter

Crafted items should unlock routes, texts, or state changes.

### Memory is progression

Fragments, inscriptions, and names should function as part of advancement.

### Atmosphere first

Every room should feel authored and memorable.

## Entry Model

The Veil should be entered through a third portal from the existing Threshold of Realms.

Expected portal fiction:

- silver-black shimmer
- dim lantern reflection
- slightly delayed sound

Start room:

- `veil-gate`

The return portal should remain visible in the first room.

## Starter Zones

The first Veil build should use 5 zones.

### Mirror Court

The arrival and orientation space.

Functions:

- first-contact zone
- teaches reflection and hidden-route logic
- gives the player a safe first search loop

### Ash Garden

A quiet gathering zone of pale trees, ash paths, and candle shrines.

Functions:

- early resource collection
- slower exploration
- readable ritual clues

### House of Masks

A social-symbolic zone of halls, dressing rooms, and audience spaces.

Functions:

- identity and role logic
- sealed doors
- item-reactive interactions

### Hushed Catacombs

A deeper, riskier zone of tomb passages and name chambers.

Functions:

- advanced resources
- lore fragments
- stronger gate mechanics

### Lantern Causeway

A suspended route space of bridges, lights, and abyss edges.

Functions:

- navigation challenge
- unstable paths
- late-zone traversal and return logic

## Starter Room Scope

The first implementation should target about 20 rooms:

- 4 in Mirror Court
- 4 in Ash Garden
- 4 in House of Masks
- 4 in Hushed Catacombs
- 4 in Lantern Causeway

This is enough to establish full realm identity without overbuilding.

## Resource Model

### Basic resources

- `mirror-shard`
- `black-wax`
- `whisper-reed`

### Mid-tier resources

- `moon-salt`
- `pale-resin`
- `grave-thread`

### Rare resources

- `true-ember`
- `saint-glass`
- `name-ash`

## Resource Meaning

- mirror shard: reflection, unlocking, seeing
- black wax: sealing, marking, preserving
- whisper reed: sound, hush, message
- moon-salt: warding and threshold work
- pale resin: binding and holding form
- grave thread: memory, continuity, lineage
- true ember: enduring guided light
- saint glass: sacred or dangerous clarity
- name ash: identity-bound ritual substance

## Crafting Model

The Veil should use symbolic crafting rather than industrial crafting.

Crafted objects should feel ceremonial, useful, and strange.

### Ward Candle

- ingredients: black wax, whisper reed
- purpose: reveals safe routes, marks a place, or exposes hidden text

### Mirror Key

- ingredients: mirror shard, moon-salt
- purpose: opens reflected doors and mirror-bound passages

### Hush Veil

- ingredients: grave thread, black wax
- purpose: enables silent passage or special low-profile interaction

### Echo Charm

- ingredients: whisper reed, pale resin
- purpose: reveals traces, voices, or hidden memory residue

### Revenant Ink

- ingredients: name ash, moon-salt
- purpose: reads or activates inscriptions tied to names

### Lantern of Return

- ingredients: ward candle, true ember, grave thread
- purpose: supports late-zone navigation and safer return routes

## Command and Interaction Style

The Veil should reward:

- `look`
- `search`
- `read`
- `examine`
- `use`
- `craft`

It should also leave room for:

- carrying a specific object to a specific place
- revisiting a room after a ritual craft
- using the same room differently after learning a clue

## Navigation Rules

The Veil should have the most unusual navigation of any early realm, but it still needs to stay fair.

### Signature navigation behaviors

- hidden exits
- reflected exits
- item-reactive doors
- altered descriptions after certain actions

### Important constraint

No arbitrary random shuffling.

If a room changes or a path appears, the player should be able to understand the cause through observation.

## Lore Delivery

Lore should come through:

- plaques
- mirrors
- ash-script
- name tablets
- whispered fragments
- ritual markings

The player should gradually learn:

- what The Veil is
- who tends it
- who failed within it
- why names and thresholds matter

## NPC and Lore Presence

The Veil should use quiet, symbolic figures rather than loud quest-givers.

Good figure types:

- Lantern Widow
- Masked Porter
- Ash Gardener
- Keeper of Names
- Mirror Child

These figures should:

- hint at rules without over-explaining
- deepen the realm's emotional tone
- connect rooms to memory and ritual

## Starter Progression

### Phase 1

- Veil Gate
- Mirror Court
- Ash Garden
- basic resources
- first 2 recipes

### Phase 2

- House of Masks
- Hushed Catacombs
- stronger lore fragments
- mid-tier crafting

### Phase 3

- Lantern Causeway
- rare resources
- conditional exits
- late-tier navigation item

## Graphics Readiness

The Veil should support future visuals without locking the art direction too early.

The system should be ready for:

- reflective surfaces
- lantern glow
- drifting ash or dust
- masks and sigils
- layered bridges and chambers

This lets the realm remain text-first now while staying friendly to later map, card, or scene generation work.

## Success Criteria

The Veil succeeds when:

- it is instantly different from Medieval and Sci-Fi
- players learn at least 1 hidden-path rule and 1 item-reactive rule
- crafted ritual items matter to progression
- the realm feels mysterious but understandable

## Related Pages

- [[MUD Realm Roadmap|MUD-Realm-Roadmap]]
- [[MUD Maps and Realms|MUD-Maps-and-Realms]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[MUD World Content|MUD-World-Content]]
