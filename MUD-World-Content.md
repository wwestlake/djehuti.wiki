# MUD World Content

This page is the current content inventory of the LagDaemon MUD world: zones, rooms, lore figures, crafting resources, and recipes. It reflects the production database after the three 2026-07-02 world expansions (`migrations/20260702_mud_world_expansion.sql`, `migrations/20260702_mud_greenwood_vagrant_star.sql`, and `migrations/20260702_mud_double_expansion.sql`).

For the design specs behind this content, see [[MUD Maps and Realms|MUD-Maps-and-Realms]] and [[MUD Resources and Crafting|MUD-Resources-and-Crafting]].

## World Structure

The world has 2 realms joined by a shared portal hub, containing 13 zones and 75 rooms.

| Zone | Realm | Rooms |
|---|---|---|
| Realm Threshold | shared hub | 1 |
| Outer Keep (`central-hub`) | Medieval | 7 |
| Inner Keep (`research-wing`) | Medieval | 3 |
| Lower Vaults | Medieval | 5 |
| Outer Ward | Medieval | 6 |
| Greenwood | Medieval | 6 |
| Hollow Hills | Medieval | 6 |
| Beacon Crag | Medieval | 6 |
| Star Reach | Sci-Fi | 11 |
| Drift Ring | Sci-Fi | 6 |
| Vagrant Star | Sci-Fi | 6 |
| Signal Sea | Sci-Fi | 6 |
| Outer Hull | Sci-Fi | 6 |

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

### Greenwood (added 2026-07-02, second pass)

Entered through the postern gate west of Tannery Lane.

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Greenwood Edge | `greenwood-edge` | Verge Warden | Willow Bark |
| Hunter's Trail | `hunters-trail` | Silent Hunter | Sinew Cord |
| Charcoal Camp | `charcoal-camp` | Charcoal Burner | Pitch Knot |
| Shrine Clearing | `shrine-clearing` | Moss Idol | Moon Moss |
| River Ford | `river-ford` | Ferry Post | River Clay |
| Watch Oak | `watch-oak` | Oak Sentinel | Oak Gall |

Layout: Greenwood Edge is the hub (east to Tannery Lane, west along the Hunter's Trail, south to the River Ford, north to the Watch Oak). The Charcoal Camp is south of the trail; the Shrine Clearing is at the trail's western end.

### Hollow Hills (added 2026-07-02, third pass)

Faerie under-hill country, entered through a turf door west of the Shrine Clearing.

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Barrow Gate | `barrow-gate` | Door Knocker | Grave Iron |
| Hollow Court | `hollow-court` | Hollow Herald | Root Amber |
| Twilight Market | `twilight-market` | Bargain Crow | Thistle Silk |
| Sleepers' Barrow | `sleepers-barrow` | Eldest Sleeper | Dream Wax |
| Echo Pool | `echo-pool` | Borrowed Voice | Echo Water |
| Candle Warren | `candle-warren` | Candle Keeper | Ever-Tallow |

Layout: the Barrow Gate is the hub (east out to the shrine, west down to the Hollow Court, north into the Candle Warren, south among the Sleepers). The Twilight Market is above the court; the Echo Pool is the deepest chamber, west of the court.

### Beacon Crag (added 2026-07-02, third pass)

The mountain heights, climbed north from the Watch Oak.

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Scree Path | `scree-path` | Cairn Marker | Sky Slate |
| Hermit Cell | `hermit-cell` | Crag Hermit | Beeswax Block |
| Beacon Platform | `beacon-platform` | Cold Beacon | Beacon Coal |
| Eyrie Ledge | `eyrie-ledge` | Pale Falcon | Falcon Feather |
| Cloud Shelf | `cloud-shelf` | Weather Stone | Mist Crystal |
| Star Ring | `star-ring` | Ring Watcher | Star Iron |

Layout: the ascent runs Watch Oak → Scree Path → Beacon Platform → Cloud Shelf → Star Ring. The Hermit Cell is west off the path; the Eyrie Ledge is east off the platform.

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

### Vagrant Star (added 2026-07-02, second pass)

A derelict freighter docked east of the Cargo Spine. Its crew is unresolved, its captain's log still loops on the bridge, and the ship's cat, Bosun, holds the cargo hollow.

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Umbilical Gantry | `umbilical-gantry` | Clamp Warden | Tether Line |
| Wreck Airlock | `wreck-airlock` | Pressure Ghost | Seal Ring |
| Shattered Bridge | `shattered-bridge` | Captain's Log | Nav Crystal |
| Crew Berths | `crew-berths` | Bunk Shrine | Thermal Blanket |
| Engine Crypt | `engine-crypt` | Drive Echo | Plasma Cell |
| Cargo Hollow | `cargo-hollow` | Ship's Cat | Ration Tin |

Layout: the Wreck Airlock is the hub (west back through the Umbilical Gantry to the Cargo Spine, north through a sealed door to the Shattered Bridge, east to the Crew Berths, south to the Cargo Hollow). The Engine Crypt is below the Crew Berths.

### Signal Sea (added 2026-07-02, third pass)

A data realm inside the station's archived broadcasts, entered with `dive` from the Broadcast Vault (return with `surface`).

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Static Shore | `static-shore` | Lighthouse Daemon | Static Pearl |
| Packet Reef | `packet-reef` | Reef Shepherd | Packet Shell |
| Archive Atoll | `archive-atoll` | Index Siren | Index Coral |
| Carrier Wave | `carrier-wave` | Wave Rider | Carrier Thread |
| Ghost Frequency | `ghost-frequency` | Lost Broadcast | Phantom Code |
| Dead Channel | `dead-channel` | Silence Warden | Silence Glass |

Layout: the Static Shore is the hub (`surface` back to the vault, east across the Packet Reef to the Archive Atoll, north onto the Carrier Wave toward the Ghost Frequency, west onto the Dead Channel).

### Outer Hull (added 2026-07-02, third pass)

The EVA surface of the Vagrant Star, entered with `eva` from the Wreck Airlock (return with `airlock`).

| Room | Slug | Lore figure | Resource |
|---|---|---|---|
| Hull Gangway | `hull-gangway` | Hull Writing | Void Barnacle |
| Dorsal Spine | `dorsal-spine` | Spine Runner | Mag Bearing |
| The Scar | `the-scar` | Impact Witness | Scar Glass |
| Antenna Forest | `antenna-forest` | Whisper Antenna | Aerial Wire |
| Solar Vane | `solar-vane` | Vane Tender | Vane Foil |
| Stargazer Blister | `stargazer-blister` | Stargazer Couch | Lens Shard |

Layout: the Hull Gangway is the hub (`airlock` back inside, north up the Dorsal Spine to The Scar, east through the Antenna Forest to the Solar Vane and up to the Stargazer Blister). The Scar is the impact site from the captain's log.

## Crafting Recipes

Recipes are hand-authored in code (`src/Djehuti.Api/MudRepository.fs`, `craftRecipes`). Crafting consumes the ingredients and adds the output to inventory. 38 recipes as of 2026-07-02.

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

### Second expansion recipes (added 2026-07-02, second pass)

Each of the 12 second-pass resources is used by exactly one recipe.

| Recipe | Ingredients | Realm theme |
|---|---|---|
| Forest Salve | willow-bark + moon-moss | Medieval |
| Trail Kit | sinew-cord + pitch-knot | Medieval |
| Ink Vessel | oak-gall + river-clay | Medieval |
| Void Tether | tether-line + seal-ring | Sci-Fi |
| Nav Core | nav-crystal + plasma-cell | Sci-Fi |
| Survival Pack | thermal-blanket + ration-tin | Sci-Fi |

### Third expansion recipes (added 2026-07-02, third pass)

Each of the 24 third-pass resources is used by exactly one recipe.

| Recipe | Ingredients | Theme |
|---|---|---|
| Dream Candle | dream-wax + ever-tallow | Hollow Hills |
| Amber Ward | grave-iron + root-amber | Hollow Hills |
| Bottled Echo | echo-water + thistle-silk | Hollow Hills |
| Star Ingot | star-iron + beacon-coal | Beacon Crag |
| Message Quill | falcon-feather + beeswax-block | Beacon Crag |
| Weather Glass | mist-crystal + sky-slate | Beacon Crag |
| Signal Locket | static-pearl + packet-shell | Signal Sea |
| Living Index | index-coral + carrier-thread | Signal Sea |
| Silent Key | phantom-code + silence-glass | Signal Sea |
| Witness Lens | scar-glass + lens-shard | Outer Hull |
| Barnacle Anchor | void-barnacle + mag-bearing | Outer Hull |
| Solar Kite | vane-foil + aerial-wire | Outer Hull |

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
