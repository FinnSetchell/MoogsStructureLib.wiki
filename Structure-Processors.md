# Structure Processors

MSL ships ten structure processors that plug into a template pool's `processors` list. They cover the jobs vanilla processors don't: setting up spawners and vaults, equipping armor stands, cleaning up floating blocks left by loose builds, filling with water, and so on.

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

## The ten processors

| Processor | What it does |
|---|---|
| [`pillar_processor`](pillar_processor) | Extends a pillar up or down from a trigger block until it hits solid ground. Optional altitude-aware block randomizer. |
| [`spawner_randomizing_processor`](spawner_randomizing_processor) | Fills a mob spawner from a weighted entity list, with optional per-entry NBT. |
| [`trial_spawner_randomizing_processor`](trial_spawner_randomizing_processor) | Writes a chosen trial-spawner config into placed trial spawners, with ominous variant support. |
| [`vault_randomizing_processor`](vault_randomizing_processor) | Assigns a loot table and key item to a vault, auto-picking the ominous loot table on ominous vaults. |
| [`equip_armor_stand_processor`](equip_armor_stand_processor) | Equips armor stands from a weighted list of armor sets, with per-item enchantments and trims. |
| [`close_off_fluid_sources_processor`](close_off_fluid_sources_processor) | Replaces waterlogged/flowing edges on the structure boundary so nearby water can't leak in. |
| [`flood_with_water_processor`](flood_with_water_processor) | Fills matching air blocks inside the piece with water. |
| [`remove_floating_blocks_processor`](remove_floating_blocks_processor) | Deletes single blocks with no neighbours after placement. |
| [`random_replace_with_properties_processor`](random_replace_with_properties_processor) | Rolls a random replacement block from a weighted list, preserving matching blockstate properties. |
| [`super_gravity_processor`](super_gravity_processor) | Applies gravity to selected blocks so they fall onto whatever is below at placement time. |

## Ordering

Processors run in list order, so put terrain-shaping ones (`super_gravity`, `pillar`) before ones that fill or clean up (`flood_with_water`, `remove_floating_blocks`), and put randomizers (`spawner_randomizing`, `equip_armor_stand`) anywhere before they matter.

## See also

- [Template Pools](Template-Pools) for how pool elements reference processor lists.
- [`versioned_single_pool_element`](versioned_single_pool_element) if you need different NBT per MC version but the same processor list.
