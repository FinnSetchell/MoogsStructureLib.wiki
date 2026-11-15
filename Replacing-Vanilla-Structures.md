# Replacing Vanilla Structures

A mod can offer to stand in for a vanilla structure: turn the preset on and the vanilla structure stops generating, with the mod's own structure taking its place. The point is that the player loses nothing by doing it. Chests still roll the vanilla loot table, so loot other mods inject into it still turns up. `/locate`, explorer maps, dolphins and eyes of ender still lead there. Vanilla advancements that ask "are you inside this structure?" still fire. Mobs that other mods add to the vanilla structure's spawn list still spawn. Structure tags that list the vanilla structure also match the replacement. And the replacement generates at a density chosen for a world that no longer has the vanilla structure in it, rather than at the rarer spacing it uses when the two coexist. Presets ship off by default; the player decides.

## The manifest

Each consumer mod declares its presets in one file:

```
data/<modid>/moogs_structures/replace_vanilla.json
```

MSL reads this file from every loaded mod and datapack at startup, so adding a new replacement needs no library update.

```json
{
  "structures": {
    "mod_name": "Moog's Nether Structures",
    "mod_slug": "nether-structures"
  },
  "presets": [
    {
      "id": "replace_nether_fortress",
      "name": "Replace Nether Fortress",
      "description": "Replace the vanilla nether fortress with Moog's mega fortress.",
      "default_enabled": false,
      "replacements": [
        {
          "vanilla_key": "fortress",
          "vanilla_structure": "minecraft:fortress",
          "replacement_structure": "mns:mega_fortress",
          "options": {
            "alias_lookups": true,
            "inherit_spawn_overrides": true,
            "redirect_locate": true,
            "mirror_tags": true
          }
        }
      ]
    }
  ]
}
```

### structures

Optional block describing the mod itself, shared with the config screen's Structures tab. `mod_name` overrides the header shown above the mod's rows, and `mod_slug` turns on the per-structure Preview link. Neither affects replacement behaviour.

### presets

A preset is one named bundle of replacements, shown to the player as a single toggle.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `id` | string | yes | | Stable id. This is the key written into the config file, so changing it resets the player's choice. A preset with no `id` is skipped with a warning. |
| `name` | string | no | the `id` | Label in the config screen. |
| `description` | string | no | empty | Shown under the toggle. Say what changes, in the player's terms. |
| `default_enabled` | boolean | no | `false` | Whether the preset starts on. |
| `replacements` | array | no | | The structures this preset swaps. Usually one; see [Several replacements for one structure](#several-replacements-for-one-structure). |

### replacements

| Field | Type | Required | Notes |
|---|---|---|---|
| `vanilla_key` | string | yes | Short key naming this replacement. Processors and placements refer to it as `modid` plus `vanilla_key`, never by structure id. |
| `vanilla_structure` | resource location | yes | The structure that stops generating while the preset is on. Any structure id works, another mod's included; one that isn't registered (its mod isn't installed) simply never matches. |
| `replacement_structure` | resource location | no | The structure standing in for it. Leave it out and the vanilla structure is still cancelled, but nothing is aliased, redirected or mirrored, because there is nothing to alias to. |
| `options` | object | no | Per-replacement fidelity switches. See below. |

A replacement missing `vanilla_key` or `vanilla_structure` is skipped with a warning, and the rest of the preset still loads.

### options

Every option defaults to `true`, and the whole block is optional, so a manifest that omits it gets the full treatment. Set one to `false` only when you want the replacement to deliberately not inherit that behaviour.

| Option | Default | What it restores |
|---|---|---|
| `alias_lookups` | `true` | A position inside the replacement answers yes to "is this inside the vanilla structure?". That is what makes vanilla advancements (such as A Terrible Fortress) fire, vanilla's nether-brick fortress spawn rule apply, and any mod asking the same question behave as it did. |
| `inherit_spawn_overrides` | `true` | Mobs on the vanilla structure's spawn list also spawn in the replacement. Where both structures define a list for the same mob category, the replacement's own entries win and vanilla's remaining entries are added to them; where only vanilla defines one, vanilla's list is used as is. |
| `redirect_locate` | `true` | `/locate`, explorer maps, dolphins, eyes of ender and anything else searching for the vanilla structure find the replacement. With this off, `/locate` instead prints a message naming the replacement and pointing at the config. |
| `mirror_tags` | `true` | Every structure tag listing the vanilla structure also lists the replacement, so tag-keyed mod code and biome modifiers still match. This one only updates on a reload; see below. |

An unrecognised key inside `options` logs one warning naming the mod, the preset and the key, and is ignored.

### Several replacements for one structure

A vanilla structure can have more than one replacement, in one preset or from several mods. None of this depends on the order the mods load in.

- **Several in one preset.** MFR replaces `minecraft:fortress` with its intact, damaged and ruined fortresses, as three replacements with their own `vanilla_key`s. `/locate` and explorer maps find the nearest of the three, and each one counts as the vanilla structure for advancements, spawns and tags.
- **Two mods on the same structure.** MNS and MFR both replace `minecraft:fortress`. The vanilla fortress stops while either preset is on, and every active replacement stands in for it.
- **A replacement that is itself replaced.** A structure that another active preset replaces never generates, so it is left out of the aliases: searches, spawns and tags never point at it. MFR's preset also lists `mns:mega_fortress` as a `vanilla_structure`, with `mfr:intact_fortress` as its replacement and every option off. With MFR's preset on, the mega fortress doesn't generate, `/locate minecraft:fortress` leads only to MFR's fortresses, and `/locate mns:mega_fortress` prints a message naming what replaced it. Turn MFR's preset off and the mega fortress is back.

## How the player turns it on

Presets are stored in `config/moogs_structures.json`, under `presets`, keyed by mod id and then preset id:

```json
{
  "presets": {
    "mns": {
      "replace_nether_fortress": false
    }
  }
}
```

MSL syncs this file against every manifest it found, so each preset appears here at its `default_enabled` value the first time the game runs with the mod installed. Editing a value by hand does the same thing as flipping the in-game toggle.

In game, the presets live in the **Replace Vanilla Structures** tab of the Moog's Structures config screen, reached from Mod Menu on Fabric and the mod-list config button on Forge. The screen needs Cloth Config API; without it, opening the config shows a short screen saying so, and the mod still runs.

Timing:

- The config is re-read on world load and on `/reload`, so a hand-edited file applies without restarting the game.
- Flipping a toggle in game takes effect immediately for new lookups and newly generated chunks. No restart.
- **Tags are the exception.** They are built during the reload itself, so a change to a `mirror_tags` replacement reaches the tags on the next `/reload` or world load, not the moment you flip the switch.
- Nothing rewrites existing chunks. Turning a preset off leaves replacements that already generated where they are, and does not retroactively place the vanilla structure in chunks that skipped it.

## Keeping vanilla loot injections

Plenty of mods add their loot by injecting into vanilla tables such as `minecraft:chests/nether_bridge`. If the replacement's chests use the mod's own tables, all of that quietly stops reaching the player. `vanilla_loot_swap_processor` fixes it from the other direction: while the preset is on, it rewrites a container's loot table to the vanilla one as the piece is placed. When the preset is off, the mod's own table stays.

Add it to the processor list of any piece that contains the relevant containers.

```json
{
  "processor_type": "moogs_structures:vanilla_loot_swap_processor",
  "modid": "mns",
  "vanilla_key": "fortress",
  "seed_strategy": "randomize",
  "loot_table_mapping": {
    "mns:chests/mega_fortress/intact": "minecraft:chests/nether_bridge"
  }
}
```

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `modid` | string | yes | | Mod owning the preset. |
| `vanilla_key` | string | yes | | The `vanilla_key` from the manifest. While that preset is off the processor does nothing at all. |
| `loot_table_mapping` | object | yes | | Your loot table to the vanilla table to use in its place. A container whose table is not a key here is left alone. |
| `seed_strategy` | string | no | `preserve` | `preserve` keeps the container's existing `LootTableSeed`, `randomize` rolls a new one from the placement random, `clear` removes it so the game rolls its own. Any other value behaves as `preserve`. |

The mapping is keyed by loot table id, not by chest, so one entry covers every container in the structure that uses that table.

**Map one common table, not all of them.** Both MNS and MTR point a single bulk table at the vanilla equivalent and leave the rest alone: MNS maps only `mns:chests/mega_fortress/intact` to `minecraft:chests/nether_bridge`, and MTR maps one table per temple (`mtr:jungle_temple_main_common` to `minecraft:chests/jungle_temple`, and so on). That way the ordinary chests carry whatever other mods have added to vanilla, while reward and set-piece chests keep the mod's own loot and the structure keeps its own character.

## Matching vanilla density

A mod structure's normal spacing is picked for a world that still has the vanilla structure in it, so it is usually much rarer. While it is replacing that structure, it should be about as easy to find as the thing it replaced. Both placement types below name the replacement the same way the loot processor does, with `modid` plus `vanilla_key`, and follow whichever preset owns that key.

### Ring-placed structures: conditional_concentric_rings

Strongholds and their kin are placed in rings around the world origin rather than on a grid. `moogs_structures:conditional_concentric_rings` is vanilla's concentric rings placement with a ring count that follows a preset.

```json
"placement": {
  "type": "moogs_structures:conditional_concentric_rings",
  "salt": 170159968,
  "distance": 42,
  "spread": 3,
  "preferred_biomes": "#minecraft:stronghold_biased_to",
  "modid": "mtr",
  "vanilla_key": "stronghold",
  "enabled_count": 128,
  "disabled_count": 26,
  "structure_id": "mtr:stronghold"
}
```

It takes all of vanilla's fields (`salt`, `distance`, `spread`, `preferred_biomes`, plus the optional `locate_offset`, `frequency`, `frequency_reduction_method` and `exclusion_zone`) except `count`, which is replaced by:

| Field | Type | Required | Notes |
|---|---|---|---|
| `modid` | string | yes | Mod owning the preset. |
| `vanilla_key` | string | yes | The `vanilla_key` from the manifest. |
| `enabled_count` | int, 1 to 4095 | yes | Structures per ring while the preset is on. Match the vanilla structure's count. |
| `disabled_count` | int, 0 to 4095 | yes | Count while the preset is off, for coexisting with the vanilla structure. |
| `structure_id` | string | no | Owning structure id, for the config screen's per-structure disable toggle. Stamped from the structure set automatically, so you rarely need it. |

The count is read when ring positions are generated at world load, so a change to this preset needs a world reload rather than taking effect mid-session. A structure disabled in the config screen reports zero rings, which keeps `/locate` and eye-of-ender searches safe instead of leaving them nothing to find.

### Everything else: when_replacing

Grid-placed structures keep their declared `spacing` and `separation` and add an optional `when_replacing` block to `moogs_structures:advanced_random_spread`. While the named preset is on, that pair is used instead.

```json
"placement": {
  "type": "moogs_structures:advanced_random_spread",
  "salt": 384729103,
  "spacing": 116,
  "separation": 76,
  "when_replacing": {
    "modid": "mns",
    "vanilla_key": "fortress",
    "spacing": 30,
    "separation": 12
  }
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `modid` | string | yes | Mod owning the preset. |
| `vanilla_key` | string | yes | The `vanilla_key` from the manifest. |
| `spacing` | int | yes | Spacing used while replacing. |
| `separation` | int | yes | Separation used while replacing. Must be less than `spacing`. |

Notes:

- The `when_replacing` pair goes through the same 1.65 multiplier as the declared pair, so write both in the same units. Above, 116 and 76 become 191 and 125 chunks, while the replacing pair becomes 50 and 20.
- `spacing` must be greater than `separation` here too. It throws at load otherwise, with its own message naming `when_replacing`, exactly as the declared pair does.
- Rarity multipliers still apply on top. The config screen's universal, per-mod and per-structure sliders scale whichever pair is currently in use.
- The switch happens as soon as the preset is toggled, and affects chunks generated from then on.

## What still cannot be replaced

- **Code that compares structure types.** Aliasing answers questions asked about a structure by id or by instance. Code that instead asks what kind of structure it is, by comparing a `StructureType` or casting a structure start to vanilla's own structure class, still sees a jigsaw structure, because that is what the replacement is. Nothing in a datapack can change that.
- **Fortress mob spawning on Minecraft 1.20.** Vanilla's spawning code carries its own hard-coded fortress mob list: at a monster-category position with nether bricks underfoot inside a fortress, it uses that list directly and never consults the structure's spawn overrides. `alias_lookups` makes that rule fire inside the replacement, which is what you want, but it also means mobs another mod injected into the vanilla fortress spawn list show up only where that rule does not reach: other blocks underfoot, or other mob categories.

## Worked example: the mega fortress

MNS replaces `minecraft:fortress` with `mns:mega_fortress`. Three files do it.

**`data/mns/moogs_structures/replace_vanilla.json`** declares the preset:

```json
{
    "structures": {
        "mod_name": "Moog's Nether Structures",
        "mod_slug": "nether-structures"
    },
    "presets": [
        {
            "id": "replace_nether_fortress",
            "name": "Replace Nether Fortress",
            "description": "Replace the vanilla nether fortress with Moog's mega fortress. The mega fortress's common chests use the vanilla nether fortress loot so mod loot injections still show up.",
            "default_enabled": false,
            "replacements": [
                {
                    "vanilla_key": "fortress",
                    "vanilla_structure": "minecraft:fortress",
                    "replacement_structure": "mns:mega_fortress",
                    "options": {
                        "alias_lookups": true,
                        "inherit_spawn_overrides": true,
                        "redirect_locate": true,
                        "mirror_tags": true
                    }
                }
            ]
        }
    ]
}
```

**`data/mns/worldgen/structure_set/mega_fortress.json`** gives it fortress-like density while the preset is on:

```json
{
  "structures": [
    {
      "structure": "mns:mega_fortress",
      "weight": 1
    }
  ],
  "placement": {
    "type": "moogs_structures:advanced_random_spread",
    "salt": 384729103,
    "spacing": 116,
    "separation": 76,
    "when_replacing": {
      "modid": "mns",
      "vanilla_key": "fortress",
      "spacing": 30,
      "separation": 12
    }
  }
}
```

**Every processor list used by pieces with chests** starts with the loot swap, so the common chests fill from the vanilla nether bridge table:

```json
{
  "processors": [
    {
      "processor_type": "moogs_structures:vanilla_loot_swap_processor",
      "modid": "mns",
      "vanilla_key": "fortress",
      "seed_strategy": "randomize",
      "loot_table_mapping": {
        "mns:chests/mega_fortress/intact": "minecraft:chests/nether_bridge"
      }
    }
  ]
}
```

With `replace_nether_fortress` on, a player gets a nether with no vanilla fortresses and mega fortresses at a far denser spacing than their standalone one. `/locate minecraft:fortress` points at the nearest mega fortress. Standing in one earns A Terrible Fortress. Wither skeletons, blazes and magma cubes spawn on its nether brick the way they do in a fortress, and mobs other mods add to the fortress spawn list appear elsewhere in it. Its common chests roll the vanilla nether bridge table, injections included. Tags that list `minecraft:fortress` also match `mns:mega_fortress`. Turn the preset off and the nether goes back to vanilla fortresses, with mega fortresses at their own much rarer spacing, in chunks generated from then on.

## See also

- [Structure Sets](Structure-Sets) and [Placement Systems](Placement-Systems) for the rest of `advanced_random_spread`.
- [Structure Processors](Structure-Processors) for where a processor list goes.
