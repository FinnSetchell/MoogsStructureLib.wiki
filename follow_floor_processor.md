# follow_floor_processor

Moves each column of a piece onto the floor near the piece, so a thin, natural piece (rubble, a patch of ground, a few pillars) follows uneven ground instead of flattening it. It does what vanilla's `terrain_matching` projection does, but it also works in the Nether, in caves and under overhangs.

Vanilla `terrain_matching` and [`super_gravity_processor`](super_gravity_processor) take their height from the world-surface heightmap. In the Nether that is the top of the bedrock roof, so a piece using them is built on the roof. This processor reads the blocks of each column instead, starting at the height the piece was placed at.

Added in MSL 3.5.0.

## Minimal example

The processor list, `data/<namespace>/worldgen/processor_list/follow_floor.json`:

```json
{
  "processors": [
    { "processor_type": "moogs_structures:follow_floor_processor" }
  ]
}
```

The pool element keeps `"projection": "rigid"` and points at the list:

```json
{
  "weight": 1,
  "element": {
    "element_type": "minecraft:single_pool_element",
    "location": "mns:ruins/leafy_rubble",
    "processors": "mns:follow_floor",
    "projection": "rigid"
  }
}
```

And the structure turns vanilla's terrain adaptation off:

```json
"terrain_adaptation": "none"
```

## Fields

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `search_range` | int, 1 to 64 | no | `16` | How far up or down from the piece's placement height a column looks for its floor. |
| `offset` | int | no | `0` | Added to the final height. `0` puts the piece's bottom layer in place of the floor's top block, as `terrain_matching` does. Use `1` to rest the bottom layer on top of the floor. |

## How a column finds its floor

The search starts at the piece's placement height (the bottom of its bounding box), the same for every column of the piece, so a column never splits.

- **Inside the ground** at that height: it climbs to the last solid block before open space. That block is the floor.
- **In open space** at that height: it drops to the first solid block below. That block is the floor.

Solid means the block has a collision box: netherrack, soul sand, nylium, basalt, stone, slabs, and waterlogged blocks. Air, lava, water, plants, fungi, roots, vines, fire and thin snow are open space, and the search passes through them. So a column over a lava lake or the sea settles on the floor under the liquid, and the liquid stays: wherever one of the piece's air blocks would land in lava or water, nothing is placed.

Every block of the column then moves by the same amount, so the piece's bottom layer lands on the floor and everything above it keeps its height above that layer. Block entities keep their contents, and entities (armor stands, item frames) move with the column they are in.

## When a column is left out

A column places nothing (blocks and entities) when:

- no floor is found within `search_range`, for example over a deep drop, over lava or water deeper than that, or inside a thick wall,
- the search would cross the dimension's logical height. In the Nether this keeps every search under the bedrock roof.

A piece placed above the logical height (on top of the Nether roof) is left exactly as placed.

## When the whole piece is left out

MSL's land searches and vanilla's heightmaps look at one column of the terrain, before caves are carved, so a structure can be given a lone ledge over open space, or a ledge that a cave later cuts away. Following the floor there would leave a few stray columns standing, so a piece is left out completely (blocks and entities) when more than half of its visible columns would have no floor within `search_range`.

- Only the columns where the piece has a block other than air count. Air in the template doesn't.
- A piece that is only partly over a hollow, a drop or a cave is placed as usual, leaving out just the columns with no floor.
- The decision is made from the terrain before carving with the caves' own record of what they cut taken out, never from the blocks in the world. So every chunk the piece covers gives the same answer whatever order the chunks generate in, and plants, ores or other structures already placed nearby don't change it.
- It is only made for pieces no more than two chunks across in each direction. Wider pieces keep the column-by-column behaviour.
- `/locate` still finds a structure that was left out this way, as structure spots are chosen before caves are carved.

## Setting up a structure

- **Set `terrain_adaptation` to `none`.** The beard settings flatten the ground around the piece before it is placed, which leaves nothing to follow. Don't give these pieces an `enhanced_terrain_adaptation` either. In a structure that mixes pieces, the other pieces can keep theirs through the per-piece override.
- **Keep it off the lava sea with `cannot_spawn_in_liquid: true`** on the Nether structure type. A spot with no land above the lava sea is then skipped instead of dropping the structure to Y 32 on the lava. See [Nether jigsaw structure](Nether-Jigsaw-Structure).
- **Keep the projection `rigid`.** With `terrain_matching`, vanilla runs its own heightmap gravity after this processor and puts the piece back on the Nether roof.
- **List it first** in the processor list, so later processors see the blocks where they end up.
- **Jigsaw children** are placed where their jigsaw connects, as for any rigid piece, and then each child follows the floor near its own placement height.
- Pieces placed earlier in the same chunk count as floor, so an overlapping later piece sits on top of them.
- **The `no_basalt` and `no_delta` structure tags still work.** MSL keeps basalt columns and basalt-delta lava pools out of a tagged structure's pieces, and for a piece using this processor that covers everywhere its columns can move to, `search_range` above and below its box.

## Gotchas

- **It drapes, it does not translate.** Like `super_gravity`, each column moves on its own, so a piece on a slope is sheared. Anything spanning two blocks (doors, beds, tall plants) can break. Keep pieces small and loose.
- **The piece's bottom layer is treated as ground level.** A piece built with a ground layer at y=0 replaces the floor's top block with it. A piece whose y=0 layer is all structure voids starts on top of the floor.
- **Air blocks in the template move too** and carve out whatever is above the floor in their column. Save loose pieces with structure voids around them.

## See also

- [Adaptation areas](Enhanced-Terrain-Adaptation#adaptation-areas): `outside_follows_ground` uses this processor for every column outside a rigid core, so you don't list it yourself.
- [Structure Processors](Structure-Processors) overview.
- [`super_gravity_processor`](super_gravity_processor) for settling onto a heightmap, such as the ocean floor.
