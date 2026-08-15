# trial_spawner_randomizing_processor

Points a placed trial spawner at a trial spawner config, and clears the runtime state left over from the build world so every placement starts fresh. Use it when you want trial spawners in your own structures without hand-editing block entity NBT, or when several structures should share one mob and loot setup.

## Minimal example

```json
{
  "processor_type": "moogs_structures:trial_spawner_randomizing_processor",
  "normal_config": "mmr:desert_mineshaft/normal",
  "ominous_config": "mmr:desert_mineshaft/ominous"
}
```

## Fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `normal_config` | resource location | yes | Points at `data/<namespace>/trial_spawner/<path>.json`. |
| `ominous_config` | resource location | no | Used when the spawner's `ominous` blockstate is set. Omit if the structure has no ominous spawners. |

## The config files

The configs are vanilla trial spawner configs, not an MSL format. They live at `data/<namespace>/trial_spawner/<path>.json`, so `mmr:desert_mineshaft/normal` resolves to `data/mmr/trial_spawner/desert_mineshaft/normal.json`:

```json
{
  "simultaneous_mobs": 2.0,
  "simultaneous_mobs_added_per_player": 0.5,
  "total_mobs": 6.0,
  "total_mobs_added_per_player": 2.0,
  "ticks_between_spawn": 40,
  "spawn_potentials": [
    { "weight": 3, "data": { "entity": { "id": "minecraft:husk" } } },
    { "weight": 1, "data": { "entity": { "id": "minecraft:zombie" } } }
  ],
  "loot_tables_to_eject": [
    { "data": "mmr:desert_mineshaft/trial_spawner", "weight": 1 }
  ]
}
```

## Version handling

The processor JSON and the config file paths are the same on every MC version MSL supports. How the config reaches the block entity differs, and MSL handles that for you:

- **1.21 to 1.21.4** the block entity wants the config inline, so MSL loads your JSON itself and writes it into the NBT.
- **1.21.5 and later** vanilla has its own `minecraft:trial_spawner` registry, so MSL writes the id and lets vanilla resolve it.

One set of files works across the whole range.

## Gotchas

- **Write decimals with a decimal point.** On 1.21 to 1.21.4 the config JSON is converted to NBT structurally, so `2` and `2.0` produce different tag types. Fields like `simultaneous_mobs` and `total_mobs` want floats, so write `2.0`, not `2`.
- **The ominous blockstate comes from the build world.** Set `ominous` on the trial spawner when you save the NBT. The processor preserves it and vanilla picks `ominous_config` from there. Supplying `ominous_config` does not by itself make a spawner ominous.
- **Runtime state is stripped.** Any cooldown or spawn progress baked into the saved NBT is cleared, so a spawner you already triggered in the build world still generates unused.
- On 1.21 to 1.21.4, a config id that does not resolve logs a warning and leaves that key unwritten rather than failing placement, so a typo shows up as a default-behaving spawner in game rather than an error at load.

## See also

- [Structure Processors](Structure-Processors) overview.
- [`spawner_randomizing_processor`](spawner_randomizing_processor) for ordinary mob spawners.
- [`vault_randomizing_processor`](vault_randomizing_processor) for vaults in the same rooms.
