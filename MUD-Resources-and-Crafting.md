# MUD Resources and Crafting

This page defines the first resource and crafting system for the LagDaemon MUD.

The goal is to make actions in the world lead to useful outcomes:

- gather materials
- carry materials
- combine materials
- produce usable objects
- use crafted objects to open new routes and interactions

## Purpose

The MUD needs more than movement and reading. It needs a loop where players can:

1. find materials
2. recognize what matters
3. collect resources
4. craft a useful object
5. use that object to progress

This is the beginning of real gameplay.

## Design Principles

The first crafting system should be:

- simple
- readable
- room-based
- text-first
- expandable later

It should not begin with a giant survival game inventory model.

The first version should prove:

- resources can exist in the world
- resources can be collected
- recipes can consume ingredients
- crafting can create a new item
- crafted items can become progression hooks

## Resource Types

The first resource slice should use small, concrete materials that fit the keep:

- brass shard
- wire spool
- rag strip
- lamp oil
- wax seal

These are not treasure items. They are functional materials.

## Acquisition Model

Resources can enter the player's inventory in three ways over time:

1. found loose in rooms
2. harvested from world objects
3. taken from containers or caches

The first implementation slice only needs the first method:

- resources are visible in rooms
- players use `get <item>` to collect them

Later slices should add:

- `search`
- `harvest <thing>`
- `open <container>`
- `loot <container>`

## Command Surface

The resource and crafting system should introduce these commands:

- `get <item>`
- `drop <item>`
- `search`
- `recipes`
- `craft <recipe>`
- `use <item>`

The first implementation slice only needs:

- `search`
- `recipes`
- `craft <recipe>`

`get` and `drop` are already part of the active command surface.

## Recipe Model

Recipes should be simple named transformations:

- fixed recipe name
- fixed ingredient list
- fixed output item

No random quality system is needed in the first slice.

The first crafting slice should use hand-authored recipes in code or content data.

## First Recipes

The first recipe set should be:

### Torch

Ingredients:

- rag strip
- lamp oil

Output:

- torch

Purpose:

- establishes the combine-and-produce loop
- can later unlock dark rooms, signal devices, or hidden writing

### Signal Key

Ingredients:

- brass shard
- wire spool

Output:

- signal key

Purpose:

- first crafted utility object
- can later interact with machinery, terminals, bells, or sealed devices

## First Progression Loop

The first intended resource loop is:

1. enter the keep
2. explore rooms
3. find loose materials
4. collect two matching ingredients
5. check `recipes`
6. craft a useful item
7. carry that crafted item forward

This is enough to establish that the world contains materials, systems, and consequences.

## Inventory Rules

For the first slice:

- all starter resources are portable
- resources occupy normal inventory slots
- crafting consumes the input items
- crafting adds the output item directly to inventory

The first slice does not need:

- weight
- encumbrance
- stack counts
- durability
- tool quality

## Search

`search` should support discovery and clarity.

For the first slice, `search` can be lightweight:

- repeat visible room details
- emphasize visible resources
- point players toward what can be taken

Later, `search` can reveal hidden items, caches, traces, or clues.

## Usefulness

Crafting is not here for decoration. Crafted items should matter.

Follow-on slices should attach crafted items to:

- locked routes
- dormant machinery
- signal devices
- sealed archives
- ritual or record systems

Even before all of that is implemented, the system should produce real items that persist in inventory.

## What This Slice Does Not Need

Do not add these yet:

- giant recipe trees
- hundreds of materials
- tool stations
- crafting timers
- quality grades
- combat consumables
- economy balancing

The first job is proving the loop.

## Immediate Implementation Target

The first implementation slice should add:

- starter resource items to the keep
- `search`
- `recipes`
- `craft torch`
- `craft signal-key`

That is enough to move the MUD from exploratory shell toward gameplay system.
