# MUD World Content

This page is the current content inventory of the LagDaemon MUD world: zones, rooms, lore figures, crafting resources, and recipes. It reflects the production database after the 2026-07-02 world expansion (`migrations/20260702_mud_world_expansion.sql`).

For the design specs behind this content, see [[MUD Maps and Realms|MUD-Maps-and-Realms]] and [[MUD Resources and Crafting|MUD-Resources-and-Crafting]].

## World Structure

The world has 2 realms joined by a shared portal hub, containing 7 zones and 39 rooms.

| Zone | Realm | Rooms |
|---|---|---|
| Realm Threshold | shared hub | 1 |
| Outer Keep (`central-hub`) | Medieval | 7 |
| Inner Keep (`research-wing`) | Medieval | 3 |
| Lower Vaults | Medieval | 5 |
| Outer Ward | Medieval | 6 |
| Star Reach | Sci-Fi | 11 |
| Drift Ring | Sci-Fi | 6 |

Realm entry points: Medieval characters start at `keep-gate`; Sci-Fi characters start at `transit-dock`. Both rooms hold a portal back to the Threshold of Realms.

## Medieval Realm

### Outer Keep (central-hub)

Keep Gate, Atrium, Observatory, Chapel Landing, Scriptorium, Market Crossing, Pilgrims Yard.

### Inner Keep (research-wing)

Archive Hall, Heartbeat Room, Council Chamber. The Council Chamber stair leads down to the Lower Vaults.

### Lower Vaults

Old Stair, Reliquary, Flooded Archive, Forge Cellar, Warden Vault.

### Outer Ward (added 2026-07-02)

Entered west from the Keep Gate.

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Bailey Yard | `bailey-yard` | Drill Master | Hemp Twine |
| Gate Tower | `gate-tower` | Watch Horn | Flint Shard |
| Kennel Row | `kennel-row` | Kennel Master | Tallow Cake |
| Herb Garden | `herb-garden` | Hedge Witch | Dried Herbs |
| Old Well | `old-well` | Well Windlass | Spring Water |
| Tannery Lane | `tannery-lane` | Old Tanner | Leather Strap |

Layout: the Bailey Yard is the hub (east to Keep Gate, north up the Gate Tower, west along Kennel Row, south to the Old Well). The Herb Garden sits between the Kennel Row gate and the Gate Tower walk. Tannery Lane is west of the Old Well.

## Sci-Fi Realm

### Star Reach

Transit Dock, Service Concourse, Sensor Loft, Cryo Gallery, Hydro Bay, Reactor Causeway, Signal Apex, Mess Deck, Salvage Bay, Relay Works, Observation Rim.

### Drift Ring (added 2026-07-02)

Entered by freight lift down from the Salvage Bay.

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Ring Junction | `ring-junction` | Traffic Oracle | Beacon Shell |
| Cargo Spine | `cargo-spine` | Cargo Tally | Mag Clamp |
| Drone Foundry | `drone-foundry` | Foundry Mind | Servo Core |
| Botany Loop | `botany-loop` | Garden Automaton | Nutrient Gel |
| Medbay Annex | `medbay-annex` | Triage Specter | Sterile Gauze |
| Broadcast Vault | `broadcast-vault` | Vault Chorus | Cipher Tape |

Layout: the Ring Junction is the hub (up to Salvage Bay, east into the Cargo Spine, west around the Botany Loop, south through a sealed door to the Broadcast Vault). The Drone Foundry is south of the Cargo Spine; the Medbay Annex is south of the Botany Loop.

## Crafting Recipes

Recipes are hand-authored in code (`src/Djehuti.Api/MudRepository.fs`, `craftRecipes`). Crafting consumes the ingredients and adds the output to inventory. 20 recipes as of 2026-07-02.

### Base recipes

| Recipe | Ingredients |
|---|---|
| Torch | rag-strip + lamp-oil |
| Signal Key | brass-shard + wire-spool |
| Chalk Charm | rune-chalk + wax-seal |
| Forge Wrap | rag-strip + resin-pitch |
| Patch Cable | wire-spool + capacitor-cell |
| Coolant Beacon | crystal-vial + coolant-canister |
| Field Satchel | fiber-bundle + iron-nails |
| Scribe Kit | charcoal-stick + linen-cord |
| Lock Bundle | copper-clasp + iron-nails |
| Hull Patch | alloy-plate + sealant-foam |
| Star Chart | data-shard + dock-manifest |
| Pilgrim Badge | pilgrim-token + copper-clasp |

### Second-tier recipes (crafted items as ingredients)

| Recipe | Ingredients |
|---|---|
| Ward Lantern | torch + chalk-charm |
| Relay Lantern | patch-cable + glow-filament |

### Expansion recipes (added 2026-07-02)

| Recipe | Ingredients | Realm theme |
|---|---|---|
| Fire Kit | flint-shard + tallow-cake | Medieval |
| Healer's Poultice | dried-herbs + spring-water | Medieval |
| Travel Sling | leather-strap + hemp-twine | Medieval |
| Field Medkit | sterile-gauze + nutrient-gel | Sci-Fi |
| Courier Drone | servo-core + beacon-shell | Sci-Fi |
| Cipher Spike | cipher-tape + mag-clamp | Sci-Fi |

## Resource Notes

- Resources are single-instance items: once a player takes one, it is gone from the world. Content migrations use idempotent `NOT EXISTS` inserts, so re-running a migration restores any resource that is missing from its home room without duplicating ones still in place.
- The 2026-07-02 expansion re-seeded `rag-strip` (Archive Hall), `lamp-oil` (Heartbeat Room), and `wire-spool` (Observatory), which players had already taken — without them, the Torch, Signal Key, Forge Wrap, and Patch Cable recipes were uncraftable for everyone else.
- All resource slugs are registered in `isResourceSlug` (MudRepository.fs), which drives the scrounger and quartermaster achievements.

## Content Authoring Pattern

New world content follows the pattern in `migrations/20260702_mud_content_pass.sql` and `migrations/20260702_mud_world_expansion.sql`:

1. Zones: `INSERT ... ON CONFLICT (slug) DO NOTHING`.
2. Rooms: insert by zone slug lookup with `ON CONFLICT (zone_id, slug) DO NOTHING`; give each room `map_x`/`map_y` on the zone's own grid (2 units between adjacent rooms).
3. Exits: one insert per direction, always in bidirectional pairs, with an `exit_type` from the starter set (passage, door, gate, stairs-up, stairs-down, elevator, bulkhead, sealed-door, catwalk, portal).
4. Items: fixed lore figures carry `readable_text` dialogue; portable resources carry `NULL` readable text. Guard every item insert with the `NOT EXISTS` room-scoped check.
5. Recipes: add to `craftRecipes` in MudRepository.fs and register new resource slugs in `isResourceSlug`.
6. Per AGENTS.md, Claude runs the migration against the production database and verifies row counts before opening the PR.
