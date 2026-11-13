# rail_rotation_processor

Makes rails come out of a rotated or mirrored piece pointing the way they were built.

On Minecraft up to 1.21.5, the game turns a flat straight rail sideways when its piece is rotated 180 degrees. A north-south track comes out east-west, lying across itself.

- **Regular rails:** affected on 1.20 and 1.20.1.
- **Powered, activator and detector rails:** affected on 1.20 to 1.21.5.
- **Forge and NeoForge:** they fix this for regular and powered rails, but not for detector rails.

## You usually don't need to add it

MSL adds this processor automatically, as the last one, to every piece of its own structure types (`moogs_structures:moogs_structures_generic_jigsaw_structure` and `moogs_structures:moogs_structures_generic_nether_jigsaw_structure`), on the versions above. Vanilla structures and other mods' structures are left as the game makes them.

Add it yourself only if you want the same fix in a structure that doesn't use an MSL structure type:

```json
{
  "processors": [
    {
      "processor_type": "moogs_structures:rail_rotation_processor"
    }
  ]
}
```

Put it last in the list.

## Fields

None.

## What it does

For every rail, it works out which way the rail should point once the piece is placed. It then sets whichever shape the game's own rotation turns into that. Where the game already gets a rail right, which is every curve, every slope, every mirror and every version from 1.21.6, nothing changes.

## See also

- [`rail_slope_processor`](rail_slope_processor) for track that follows the ground.
- [Structure Processors](Structure-Processors) overview.
