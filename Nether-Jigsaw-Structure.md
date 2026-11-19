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
| `land_search_direction` | string | **yes** | | `HIGHEST_LAND`, `LOWEST_LAND` or `FIXED_HEIGHT`. Uppercase. |
| `ledge_offset_y` | int | no | `0` | 0 to 100. Lifts the structure off the ledge it landed on. Cannot be negative. |
| `burying_type` | string | no | | Only `LOWEST_CORNER`, and only with `HIGHEST_LAND` or `LOWEST_LAND`. See below. |
| `enhanced_terrain_adaptation` | object | no | | See [Enhanced terrain adaptation](Enhanced-Terrain-Adaptation). |

## land_search_direction

Required, and the values are uppercase. Lowercase is rejected at load.

| Value | Behaviour | What `start_height` means |
|---|---|---|
| `HIGHEST_LAND` | Scans down from well below the nether roof for the first solid block with air above it. | An offset added to the block it found. |
| `LOWEST_LAND` | Scans up from just above sea level for the first solid block with clear space above. | An offset added to the block it found. |
| `FIXED_HEIGHT` | No scan. Places the structure at the height you give. | The absolute world Y of the start piece's lowest layer. |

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
- **`y_allowance` clamps rather than rejects.** On the nether type it slides the structure to fit the range instead of cancelling it. If the range is shorter than the structure is tall, it ends up above `max_y_allowed`, though never into the roof.
- **`pools_that_ignore_boundaries` matches the pool's `fallback` id.** Listing the pool a jigsaw block points at does nothing. List the id in that pool's `fallback` field instead.
- **`max_distance_from_center` is horizontal only.** Vertical sprawl is fixed at 120 below and 180 above the start piece and cannot be configured.
- `ledge_offset_y` only goes up. There is no way to sink a structure with it.

## See also

- [Nether Structure](Nether-Structure) for a worked example.
- [Enhanced terrain adaptation](Enhanced-Terrain-Adaptation), which only works on this structure type.
- [Structure Files](Structure-Files) for the shared structure fields.
