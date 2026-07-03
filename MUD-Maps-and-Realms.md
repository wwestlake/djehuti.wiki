# MUD Maps and Realms

This page defines the map system, exit types, and starting realm choice for the LagDaemon MUD.

The goal is not to replace the text MUD. The goal is to give the MUD a stronger navigation model and a cleaner way to organize very different world styles.

## Purpose

The MUD needs:

- a map players can understand quickly
- richer movement than simple compass walking
- a clean way to split the world into distinct realm styles

This system should support:

- node maps
- unusual travel links
- a shared starting hub
- multiple world themes under one account and one character

## Map Model

The first map should be a **node map**.

Each room is a node.

Each exit is a connection between nodes.

The map does not need to be a painted overworld or a full tactical layout.

The first map should show:

- current room
- connected rooms
- discovered rooms
- room names
- special connection types where relevant

## Screen Behavior

### Desktop

On larger screens, the map should be visible beside the gameplay surface.

Expected behavior:

- text/game log remains primary
- map stays visible as a companion panel
- player can orient without leaving the room view

### Phone

On phones, the map should open on demand.

Expected behavior:

- map hidden by default
- player opens it with a `Map` control
- map appears as drawer, sheet, or overlay
- map closes cleanly and returns player to the main game surface

The phone experience must stay text-first and thumb-friendly.

## Discovery Rules

The map should support room discovery states.

Minimum states:

- current room
- discovered room
- undiscovered room

The first slice may choose not to render undiscovered rooms at all.

Later slices can support:

- locked rooms
- restricted rooms
- hidden rooms
- realm transition rooms

## Exit Types

Exits should support more than cardinal directions.

Each exit should have:

- direction
- label
- target room
- exit type
- optional state such as locked, hidden, or restricted

## Starter Exit Types

The first exit-type model should support:

- passage
- stairs-up
- stairs-down
- ladder
- elevator
- portal
- gate
- door

This gives the MUD enough flexibility for medieval, industrial, arcane, and science-fiction spaces without redesigning the model later.

## Behavior Of Exit Types

Exit type does not replace the existing movement command model. It adds meaning and rendering hints.

Examples:

- `north` through a normal corridor can still be a `passage`
- `up` to a tower level can be `stairs-up`
- `down` to a vault can be `stairs-down`
- `enter portal` can move through an exit of type `portal`
- an elevator can be shown differently on the map and in the UI

The command surface should still feel like a MUD, but the world model should be richer.

## Realm Model

The game should begin at a shared entrance hub.

That hub exists to let the player choose which broad world style to enter.

The player should not need a different account, character, or app for each realm.

## Starting Hub

The first starting hub should function as a threshold room or nexus.

Its job is to:

- receive the player on entry
- present major realm choices
- provide stable re-entry point
- connect separate world themes under one game structure

## First Realm Choices

The first realm split should be:

- medieval
- sci-fi

These are world-style choices, not separate products.

They should coexist in one MUD framework.

## Future Realm Creation

The system should support adding new realms later without redesigning the MUD.

That means realm creation should eventually support:

- a new realm identifier
- a new entry portal from the shared hub
- its own zones and rooms
- its own map graph
- its own items, devices, and progression loops
- optional realm-specific movement types or rules

New realms should be treated as content expansion on top of the same shared account, character, inventory, permissions, and event systems.

The long-term goal is that adding a realm becomes a world-building task, not an engine rewrite.

The current planned realm roadmap is:

- Medieval
- Sci-Fi
- The Veil
- The Wild March
- The Drowned Reach

See [[MUD Realm Roadmap|MUD-Realm-Roadmap]] for the full expansion plan.

Realm expansion should also leave room for:

- realm-specific currencies
- realm-specific item rules
- realm-bound transfer restrictions
- separate progression and roster distribution across realms

## Why Realms Matter

Realms let the MUD support very different content without becoming incoherent.

This approach allows:

- a keep-and-dungeon world
- a science-fiction station or ship world
- later expansion into stranger hybrids

The hub-and-realm structure also helps maps stay understandable.

## Portal-Based Entry

The first realm choice should be presented through explicit portal exits.

That gives players a clear fiction:

- choose your realm
- step through the portal
- enter that world's map and room network

The first implementation may treat these as exits of type `portal`.

## Realm Boundary Rules

Realm design should assume that not every item or currency can move freely everywhere.

The map and realm model should leave room for:

- same-realm movement of characters and goods
- controlled cross-realm travel through hubs and portals
- no cross-realm wealth, item, or character transfer
- future realm-specific restrictions on trade, crafting, and storage

## First Implementation Target

The next implementation slice should add:

- exit type on MUD exits
- a simple room-node map data model
- desktop map panel
- phone map overlay
- a starting hub room
- one portal to medieval content
- one portal to sci-fi content

## Out Of Scope For This Slice

Do not require:

- full art direction
- painted world maps
- tactical combat maps
- free-roaming 3D scenes
- complex minimap fog systems

The first job is structure, not spectacle.

## Related Pages

- [[MUD Realm Roadmap|MUD-Realm-Roadmap]]
- [[MUD Resources and Crafting|MUD-Resources-and-Crafting]]
- [[MUD Multi-Character System|MUD-Multi-Character-System]]
