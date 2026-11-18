# trial_spawner_randomizing_processor

Points a placed trial spawner at a trial spawner config, and clears the runtime state left over from the build world so every placement starts fresh.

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
| `nbt_version` | string | no | The Minecraft version the mobs in the configs are written for, such as `"1.21"`. MSL upgrades them to the running version. See [Mobs with gear](#mobs-with-gear). |

## The config files

The configs are vanilla trial spawner configs, not an MSL format. See the [minecraft wiki](https://minecraft.wiki/w/Trial_spawner_configuration). They live at `data/<namespace>/trial_spawner/<path>.json`, so `mmr:desert_mineshaft/normal` resolves to `data/mmr/trial_spawner/desert_mineshaft/normal.json`:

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

## Mobs with gear

A config's `spawn_potentials` can give each mob NBT, such as armour, a weapon or drop chances, and that NBT changed format in 1.21.5 (`ArmorItems` / `HandItems` became `equipment` and `drop_chances`). The game uses a config's mobs exactly as the JSON writes them, so mobs written the 1.21 way spawn bare on 1.21.5 and later.

Add `nbt_version` with the version your configs are written for, and MSL upgrades every mob in both configs to the running version with the game's own upgrade:

```json
{
  "processor_type": "moogs_structures:trial_spawner_randomizing_processor",
  "nbt_version": "1.21",
  "normal_config": "mns:large_arena/normal",
  "ominous_config": "mns:large_arena/ominous"
}
```

with the mobs in the configs written once, the 1.21 way:

```json
{ "weight": 3, "data": { "entity": {
  "id": "minecraft:wither_skeleton",
  "ArmorItems": [{ "id": "minecraft:iron_boots", "count": 1 }, {}, {}, { "id": "minecraft:iron_helmet", "count": 1 }],
  "HandItems": [{ "id": "minecraft:iron_sword", "count": 1 }, {}],
  "ArmorDropChances": [0.02, 0.085, 0.085, 0.02],
  "HandDropChances": [0.05, 0.0]
} } }
```

- With `nbt_version`, on 1.21.5 and later MSL writes the upgraded config into the block itself instead of its id, since the game would use the config's mobs as written.
- Any release from `"1.20"` to `"26.3"` works, plus the version that is running. Without `nbt_version` nothing changes, which is fine for configs whose mobs are plain ids.
- Write only the old format. Keys from a newer format mixed into the same mob can be overwritten by the upgrade.
- Needs MSL 4.0.0 or newer.

## Gotchas

- **The ominous blockstate comes from the build world.** Set `ominous` on the trial spawner when you save the NBT. The processor preserves it and vanilla picks `ominous_config` from there. Supplying `ominous_config` does not by itself make a spawner ominous.
- **Runtime state is stripped.** Any cooldown or spawn progress baked into the saved NBT is cleared, so a spawner you already triggered in the build world still generates unused.
- On 1.21 to 1.21.4, a config id that does not resolve logs a warning and leaves that key unwritten rather than failing placement, so a typo shows up as a default-behaving spawner in game rather than an error at load.

## See also

- [Structure Processors](Structure-Processors) overview.
- [`spawner_randomizing_processor`](spawner_randomizing_processor) for ordinary mob spawners.
- [`vault_randomizing_processor`](vault_randomizing_processor) for vaults in the same rooms.
