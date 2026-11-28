# Nether jigsaw structures

`moogs_structures:moogs_structures_generic_nether_jigsaw_structure` is a second structure type for the nether. It finds a place to sit by scanning the terrain column rather than using a heightmap, which is what the nether needs given it has floor, ceiling and floating ledges rather than one surface.

For a worked example see [Nether Structure](Nether-Structure). This page is the field reference.

## Minimal example

From MNS2's mega fortress, pinned at a fixed height:

```json
{
  "type": "moogs_structures:moogs_structures_generic_nether_jigsaw_structure",
  "start_pool": "mns:mega_fortress/start/start_pool",
  "size": 128,
  "max_distance_from_center": 128,
  "biomes": "#mns:has_structure/nether_biomes",
  "land_search_direction": "FIXED_HEIGHT",
  "step": "surface_structures",
  "terrain_adaptation": "none",
  "start_height": { "absolute": 19 }
}
```

## Fields

Shared with the regular jigsaw structure:

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `start_pool` | pool | yes | | |
| `size` | int | yes | | 0 to 128. Branching depth, not a piece count. See below. |
| `start_height` | height provider | yes | | Meaning depends on `land_search_direction`. |
| `y_allowance` | object | no | | `min_y_allowed` and `max_y_allowed`, both optional ints. |
| `cannot_spawn_in_liquid` | bool | no | `false` | Skips spots where the structure would end up in lava or water. See below. |
| `valid_biome_radius_check` | int | no | | 1 to 100. |
| `max_distance_from_center` | int | no | `80` | 1 to 128. Horizontal half-width the structure may sprawl. |
| `pools_that_ignore_boundaries` | list | no | `[]` | See gotchas. |
| `use_bounding_box_hack` | bool | no | `false` | Reserves vertical room for tall follow-on pieces after short ones. |
| `liquid_settings` | string | no | vanilla default | |

Nether only:

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `land_search_direction` | string | **yes** | | `HIGHEST_LAND`, `LOWEST_LAND`, `FIXED_HEIGHT` or `CEILING`. Uppercase. |
| `ledge_offset_y` | int | no | `0` | 0 to 100. Lifts the structure off the ledge it landed on. With `CEILING` it sets the top that many blocks up into the rock. Cannot be negative. |
| `burying_type` | string | no | | Only `LOWEST_CORNER`, and only with `HIGHEST_LAND` or `LOWEST_LAND`. See below. |
| `min_footprint_in_liquid` | number | no | | 0 to 1. Only spawns where at least this share of the start piece sits in or on lava or water. See [Liquid under the start piece](#liquid-under-the-start-piece). |
| `max_footprint_in_liquid` | number | no | | 0 to 1. Only spawns where no more than this share does. No less than `min_footprint_in_liquid`. |
| `enhanced_terrain_adaptation` | object | no | | See [Enhanced terrain adaptation](Enhanced-Terrain-Adaptation). |

## land_search_direction

Required, and the values are uppercase. Lowercase is rejected at load.

| Value | Behaviour | What `start_height` means |
|---|---|---|
| `HIGHEST_LAND` | Scans down from well below the nether roof for the first solid block with air above it. | An offset added to the block it found. |
| `LOWEST_LAND` | Scans up from just above sea level for the first solid block with clear space above. | An offset added to the block it found. |
| `FIXED_HEIGHT` | No scan. Places the structure at the height you give. | The absolute world Y of the start piece's lowest layer. |
| `CEILING` | Hangs the structure from the highest ceiling it fits under. See [Hanging from ceilings](#hanging-from-ceilings). | An offset added after the search, like the land searches. Leave it at 0. |

`FIXED_HEIGHT` is for structures that must sit at a known Y regardless of terrain, like the mega fortress above at Y 19.

When a land search finds no land above the lava sea, the structure drops to sea level (Y 32), on the lava. With
`cannot_spawn_in_liquid: true` such a spot is skipped instead, and `/locate` moves on to one it can use: the check
looks for land at the start piece's column, the same search placement makes. With `FIXED_HEIGHT` it skips spots where
the given height is in lava or water. (MSL 3.5.0. Before, the check read the top of the column, which in the Nether is
the roof, so it never stopped anything.)

## Staying under the roof

The Nether's bedrock roof fills Y 123 to 127. No part of a nether structure goes above Y 122, every jigsaw piece
included, so nothing breaks through the roof or shows above it. (MSL 4.0.0.)

- A structure that fits where the search puts it stays exactly there.
- One that would reach above Y 122 goes on land in its column low enough for all of it to fit. If there is none, it is
  lowered into its land until it fits. `FIXED_HEIGHT` structures are lowered the same way.
- The roof wins over `min_y_allowed`.
- A `FIXED_HEIGHT` structure whose `start_height` puts its start piece above Y 122 is taken to be built in or on the
  roof on purpose, and is left where it is.
- This only happens where the terrain has a roof. In the End and the Overworld nothing changes.

The height that counts is the whole structure's, from the bottom of the start piece to the top of the highest piece, so
a tall stack of jigsaw pieces on a short start piece is caught too.

## burying_type

`"burying_type": "LOWEST_CORNER"` runs the land search under each corner of the start piece instead of under its
middle, and the structure goes on the lowest of the four, so no corner hangs over a drop. The higher corners end up
buried in the ground. A corner with no land under it is left out, and with none at any corner the middle is used as
usual. (MSL 4.0.0. Before that the field was ignored on this type.)

```json
"land_search_direction": "HIGHEST_LAND",
"burying_type": "LOWEST_CORNER",
"start_height": { "absolute": 0 }
```

It works with `HIGHEST_LAND` and `LOWEST_LAND`, which it searches with at each corner. The regular jigsaw structure's
other burying types, and `LOWEST_CORNER` with `FIXED_HEIGHT`, are refused at load with a message saying why.

## Liquid under the start piece

`min_footprint_in_liquid` and `max_footprint_in_liquid` judge how much of the start piece sits in or on liquid
where it ends up: a bridge that should only stand in lava lakes, or a hut that should keep off them. (MSL 4.1.0.)

```json
{
  "type": "moogs_structures:moogs_structures_generic_nether_jigsaw_structure",
  "start_pool": "mns:bridge_1_start_pool",
  "size": 1,
  "biomes": "#minecraft:is_nether",
  "land_search_direction": "LOWEST_LAND",
  "min_footprint_in_liquid": 0.75,
  "y_allowance": { "min_y_allowed": 30, "max_y_allowed": 32 },
  "step": "surface_structures",
  "terrain_adaptation": "none",
  "start_height": { "absolute": 0 }
}
```

- MSL reads an even grid of columns over the start piece, edges and corners included, at most 5 a side. A column
  counts as liquid when the start piece's bottom row there, or the row under it, is lava or water. So a piece set
  down in a lava lake counts, one floating on the lake counts, and one in the rock beside the lake doesn't.
- It is judged where placement puts the piece, after the land search and `y_allowance`.
- It reads the terrain before caves are carved, so the answer only depends on the seed.
- A spot that fails is skipped, and `/locate` and maps move on to one that passes.
- Only the start piece is judged, not its jigsaw children.
- Fewer spots pass, so a structure with `min_footprint_in_liquid` turns up less often. Lower its structure set's
  spacing to make up for it.
- On the regular jigsaw structure, `max_footprint_in_liquid` reads the top of each column instead, which in the
  Nether is the bedrock roof. That's why the Nether type reads it at the piece's bottom row.

## Hanging from ceilings

`"land_search_direction": "CEILING"` hangs a structure from the roof of a cave: cages on chains, lanterns,
stalactites, hanging ruins. The start piece is placed top first, its top row right under the rock. (MSL 4.1.0.)

```json
{
  "type": "moogs_structures:moogs_structures_generic_nether_jigsaw_structure",
  "start_pool": "mns:hanging_cage/start_pool",
  "size": 0,
  "biomes": "#minecraft:is_nether",
  "land_search_direction": "CEILING",
  "step": "surface_structures",
  "terrain_adaptation": "none",
  "start_height": { "absolute": 0 }
}
```

How it picks the spot:

- It reads the terrain before caves are carved, like the land searches, so the spot only depends on the seed and is
  the same whatever order chunks generate in.
- It scans down the start piece's middle column from just under the bedrock roof for rock with air under it, and
  looks at the start piece's four top corners too. The structure hangs from the **highest** of those five ceilings,
  so no corner of its top hangs in the air. Where the ceiling is lower, the top is set into the rock.
- That ceiling only counts if, in all five columns, every row of the start piece under the rock is air (never lava,
  water or the floor) and every row set into the rock is rock, not a thin shelf with a cave above it. If not, the
  scan carries on down to the next ceiling, for example under a floating island.
- No ceiling fits: the structure doesn't spawn there, and `/locate` moves on. There is no fallback height.
- Its top never goes above the dimension's top minus 6 (Y 122 in the Nether), so it stays out of the bedrock roof
  whatever `ledge_offset_y` says.

The other fields with `CEILING`:

| Field | With `CEILING` |
|---|---|
| `ledge_offset_y` | Sets the top that many blocks up into the rock. 0 = the top row sits just under the ceiling. |
| `cannot_spawn_in_liquid` | `false`: it may hang over the lava sea or a lava lake. `true`: only where the air under it ends on solid ground (judged from the terrain, so a lava pool a basalt delta adds later can still end up under it). It never hangs *in* liquid either way. |
| `y_allowance` | Skips spots where the start piece would leave the range, instead of sliding it (that would pull it off the ceiling). |

Jigsaw children stay where they connect, and each one is checked too once the structure is hung: at its middle and
four corners, the rows under any rock it is set into must be air (never lava, water or the floor), and with
`cannot_spawn_in_liquid: true` the air under it must end on solid ground. Only the ceiling can hold a child: any part
of it lower than the start piece's bottom row has to be in open air, and a child buried in rock all the way down
doesn't count as hanging. If any piece fails, reaches into the bedrock
roof or leaves `y_allowance`, the structure isn't placed at that spot. A hanging structure is laid out as soon as its
spot is picked, so `/locate` never offers such a spot. `y_allowance` is applied to the whole structure after it is hung,
never to pieces while they are laid out. Pieces are placed rigidly: give them `"projection": "rigid"`.

**Caves leave the rock above.** The spot is chosen from the terrain before the cave carvers run, so MSL keeps the
carvers out of the 3 rows right above each piece of a hanging structure, inside that piece's footprint. A cave tunnel
can still pass close by, but never cuts away the rock a piece hangs from. Nothing else about the caves changes, and
chunks without a hanging structure carve exactly as before.

### Filling the gap to an uneven ceiling

The corners keep the top's edges touching rock, but a ceiling can still dip and rise between them. To fill rock
between the top and the ceiling across the whole piece, and clear rock around its upper part, use
[Enhanced terrain adaptation](Enhanced-Terrain-Adaptation) upside down: set `bottom_offset` to the piece's height,
which moves the split to the top of the piece, then bury above it and carve below it. For a piece 4 blocks tall:

```json
"enhanced_terrain_adaptation": {
  "kernel_size": 7,
  "kernel_distance": 6,
  "top": "bury",
  "bottom": "carve",
  "bottom_offset": 4.0
}
```

### Hugging a bumpy ceiling

For loose pieces (stalactite fields, hanging roots, rows of chains), give the pool element a
[`follow_ceiling_processor`](follow_ceiling_processor): each column then moves up or down so its top row sits just
under the rock right above it, instead of the whole piece hanging level.

### Chains up to the ceiling

A [pillar processor](pillar_processor) with `"direction": "up"` grows chains (or anything else) from a marker block
up to the rock above, for pieces that hang lower than their top.

## Basalt and delta suppression

Nether basalt columns and basalt delta blobs will happily generate inside your structure. Two structure tags stop that:

```
data/moogs_structures/tags/worldgen/structure/no_basalt.json
data/moogs_structures/tags/worldgen/structure/no_delta.json
```

Written into MSL's namespace, listing your own structure ids:

```json
{ "values": ["mns:mega_fortress", "mns:nether_tower"] }
```

Suppression applies within 4 blocks of each individual piece, not the whole structure bounding box, so the empty space between distant pieces still gets normal nether features.

The two behave slightly differently. `no_basalt` blocks each column individually. `no_delta` cancels a whole delta if its origin lands near a piece, so a delta starting just outside can still spill in.

These work on any structure, not only MSL's types.

## Gotchas

- **Three fields from the regular jigsaw structure do nothing here.** `project_start_to_heightmap`, `terrain_height_radius_check` and `allowed_terrain_height_range` are not read by the nether type, and writing them produces no error. Terrain flatness gating in particular is not available, so do not try to gate a nether structure that way. `burying_type` is read, but only as `LOWEST_CORNER` (see above).
- **`size` is branching depth, not a piece count.** A `size` of 128 permits a chain 128 pieces deep from the start, and the finished structure can hold far more pieces than that. `size: 0` places the start piece alone.
- **`y_allowance` clamps rather than rejects.** On the nether type it slides the structure to fit the range instead of cancelling it. If the range is shorter than the structure is tall, it ends up above `max_y_allowed`, though never into the roof. `CEILING` is the exception: it skips the spot instead.
- **`pools_that_ignore_boundaries` matches the pool's `fallback` id.** Listing the pool a jigsaw block points at does nothing. List the id in that pool's `fallback` field instead.
- **`max_distance_from_center` is horizontal only.** Vertical sprawl is fixed at 120 below and 180 above the start piece and cannot be configured.
- `ledge_offset_y` only goes up. There is no way to sink a structure with it. (With `CEILING`, up is into the rock.)

## See also

- [Nether Structure](Nether-Structure) for a worked example.
- [Enhanced terrain adaptation](Enhanced-Terrain-Adaptation), which only works on this structure type.
- [Structure Files](Structure-Files) for the shared structure fields.
