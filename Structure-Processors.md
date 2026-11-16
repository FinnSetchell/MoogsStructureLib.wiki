# Structure Processors

MSL ships thirteen structure processors that plug into a template pool's `processors` list. They cover the jobs vanilla processors don't: setting up spawners and vaults, equipping armor stands, cleaning up floating blocks left by loose builds, filling with water, and so on.

They register under the vanilla `worldgen/processor_list` system, so you attach them like any other processor list.

## Attaching a processor list

Reference the list from a pool element:

```json
{
  "weight": 1,
  "element": {
    "location": "mvs:barns/barn",
    "processors": "mvs:barns/barn_processors",
    "projection": "rigid",
    "element_type": "minecraft:single_pool_element"
  }
}
```

And define the list at `data/<namespace>/worldgen/processor_list/barns/barn_processors.json`:

```json
{
  "processors": [
    { "processor_type": "moogs_structures:remove_floating_blocks_processor" },
    { "processor_type": "moogs_structures:spawner_randomizing_processor", "... ": "..." }
  ]
}
```

## The thirteen processors

| Processor | What it does |
|---|---|
| [`pillar_processor`](pillar_processor) | Extends a pillar up or down from a trigger block until it hits solid ground. Optional altitude-aware block randomizer. |
| [`spawner_randomizing_processor`](spawner_randomizing_processor) | Fills a mob spawner from a weighted entity list, with optional per-entry NBT. |
| [`trial_spawner_randomizing_processor`](trial_spawner_randomizing_processor) | Writes a chosen trial-spawner config into placed trial spawners, with ominous variant support. |
| [`vault_randomizing_processor`](vault_randomizing_processor) | Assigns a loot table and key item to a vault, auto-picking the ominous loot table on ominous vaults. |
| [`equip_armor_stand_processor`](equip_armor_stand_processor) | Equips armor stands from a weighted list of armor sets, with per-item enchantments and trims. |
| [`close_off_fluid_sources_processor`](close_off_fluid_sources_processor) | Turns fluid source blocks next to the structure into solid blocks, so lava or water cannot leak in. |
| [`flood_with_water_processor`](flood_with_water_processor) | Fills the inside of the piece with water up to a fixed height. |
| [`remove_floating_blocks_processor`](remove_floating_blocks_processor) | Clears blocks left unsupported after placement. |
| [`random_replace_with_properties_processor`](random_replace_with_properties_processor) | Randomly swaps one block for another, keeping its blockstate properties. |
| [`super_gravity_processor`](super_gravity_processor) | Re-seats blocks onto the terrain height in their own column. |
| [`follow_floor_processor`](follow_floor_processor) | Moves each column onto the floor near the piece. Like `terrain_matching`, but works in the Nether, in caves and under overhangs. |
| [`follow_ceiling_processor`](follow_ceiling_processor) | Moves each column of a hanging piece up to the rock above it, so it hugs a bumpy cave ceiling. |
| [`rail_slope_processor`](rail_slope_processor) | Turns straight rails on terrain-matched pieces into slopes where the ground rises one block. |
| [`rail_rotation_processor`](rail_rotation_processor) | Stops flat rails in pieces turned 180 degrees lying across the track (up to 1.21.5). MSL adds it to its own structures automatically. |

## Ordering

Processors run in list order, so put terrain-shaping ones (`follow_floor`, `follow_ceiling`, `super_gravity`, `pillar`) before ones that fill or clean up (`flood_with_water`, `remove_floating_blocks`), and put randomizers (`spawner_randomizing`, `equip_armor_stand`) anywhere before they matter.

## See also

- [Template Pools](Template-Pools) for how pool elements reference processor lists.
- [`versioned_single_pool_element`](versioned_single_pool_element) if you need different NBT per MC version but the same processor list.
