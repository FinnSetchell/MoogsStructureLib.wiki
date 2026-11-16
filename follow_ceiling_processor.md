# follow_ceiling_processor

[`follow_floor_processor`](follow_floor_processor) upside down. Moves each column of a hanging piece up or down so its top row sits just under the rock above it, so a stalactite field, hanging roots or a row of chains hugs a bumpy cave ceiling instead of hanging level beneath it.

Use it with [`"land_search_direction": "CEILING"`](Nether-Jigsaw-Structure#hanging-from-ceilings), which hangs the start piece from the ceiling first; this processor then fits each column to the rock right above it. It also works on pieces placed any other way, as long as the rock is within reach.

Added in MSL 4.1.0.

## Minimal example

The processor list, `data/<namespace>/worldgen/processor_list/follow_ceiling.json`:

```json
{
  "processors": [
    { "processor_type": "moogs_structures:follow_ceiling_processor" }
  ]
}
```

The pool element keeps `"projection": "rigid"` and points at the list:

```json
{
  "weight": 1,
  "element": {
    "element_type": "minecraft:single_pool_element",
    "location": "mns:hanging/stalactites",
    "processors": "mns:follow_ceiling",
    "projection": "rigid"
  }
}
```

The structure hangs from a ceiling and turns vanilla's terrain adaptation off:

```json
"land_search_direction": "CEILING",
"terrain_adaptation": "none"
```

## Fields

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `search_range` | int, 1 to 64 | no | `16` | How far up or down from the piece's top row a column looks for the rock above it. |
| `offset` | int | no | `0` | Added to the final height. `0` puts the piece's top row just under the rock. `1` sets it one block up into the rock. |

## How a column finds its ceiling

The search starts at the piece's top row (the top of its bounding box), the same for every column of the piece, so a column never splits.

- **Inside the rock** at that height: it drops to the first open block under the rock. The top row goes there.
- **In open air** at that height: it climbs to the first rock above. The top row goes just under it.

Every block of the column then moves by the same amount, so the top row touches the rock and everything below keeps its distance from it. Block entities keep their contents, and entities (armor stands, item frames) move with the column they are in.

**It reads the terrain, not the blocks.** The rock it looks for is the terrain as generated, with caves already cut, before any features. Glowstone, basalt columns or lava springs that a neighbouring chunk happens to have placed first can't change where a column ends up, so the piece comes out the same whatever order the chunks generate in. (Placed with `/place` into chunks that already exist, it reads the blocks there instead.)

## When a column is left out

A column places nothing (blocks and entities) when:

- no rock is found within `search_range`, for example under a high dome or open sky,
- lava or water lies between the column and the rock above, or right under the rock (it never hangs in liquid),
- its top would reach into the top six layers of the terrain. In the Nether that keeps it out of the bedrock roof.

The column's air blocks never carve holes in lava or water: where one would land in liquid, nothing is placed. Caves cut into the bottom of the Nether hold lava, and count as lava. A column whose top starts in or above the top six layers places nothing at all, so a piece can never open the bedrock roof.

## When the whole piece is left out

As with `follow_floor_processor`, a piece is left out completely when more than half of its visible columns would have no ceiling within `search_range`. The decision is made from the terrain before carving with the caves' own record of what they cut taken out, so every chunk the piece covers gives the same answer in any order. It is only made for pieces no more than two chunks across in each direction. As with `follow_floor_processor`, `/locate` still finds a structure whose piece was left out this way.

## Setting up a structure

- **Set `terrain_adaptation` to `none`**, and don't give these pieces an `enhanced_terrain_adaptation`.
- **Keep the projection `rigid`** and **list it first** in the processor list, so later processors see the blocks where they end up.
- **The top row is the anchor.** Build the piece with the row that should touch the rock at the top of its bounding box. A top row of structure voids means the piece starts one row lower than you might expect.
- **The `no_basalt` and `no_delta` structure tags still work**, covering everywhere the columns can move to.

## Gotchas

- **It drapes, it does not translate.** Each column moves on its own, so a wide flat slab becomes stepped under a bumpy ceiling. Anything spanning two columns (doors, beds, chains between two blocks) can break. Keep pieces loose: drips, roots, single chains, lanterns.
- **Air blocks in the template move too** and carve whatever is under the rock in their column. Save loose pieces with structure voids around them.
- **Use it on pieces that touch the rock.** It only sees the terrain, not other pieces, so a child hanging below another piece climbs straight through that piece to the rock above it.
- **Other structures' terrain shaping isn't seen.** Where a nearby structure with terrain adaptation (a nether fossil, for example) shaves the ceiling, the columns under that spot hang a block or so short of the rock.

## See also

- [Hanging from ceilings](Nether-Jigsaw-Structure#hanging-from-ceilings) on the Nether jigsaw structure.
- [`follow_floor_processor`](follow_floor_processor), the same for floors.
- [Structure Processors](Structure-Processors) overview.
