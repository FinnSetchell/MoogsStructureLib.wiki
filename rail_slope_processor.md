# rail_slope_processor

Turns straight rails into slopes where the ground rises by one block, so a track built from `terrain_matching` pieces follows the land instead of running into every bank. Use it on track pieces that run out across open ground.

## Why you need it

Rails keep exactly the shape saved in your NBT, turned with the piece. World generation never runs a rail's own shaping, so nothing turns a flat rail into a slope for you. `terrain_matching` drops every column to the ground on its own, so wherever the ground rises one block, the lower rail stays flat and runs into the side of the next block.

## Minimal example

A processor list for the track pieces:

```json
{
  "processors": [
    {
      "processor_type": "moogs_structures:rail_slope_processor"
    }
  ]
}
```

Use it on `terrain_matching` pool elements:

```json
{
  "weight": 1,
  "element": {
    "element_type": "minecraft:single_pool_element",
    "location": "mymod:track/straight",
    "processors": "mymod:track",
    "projection": "terrain_matching"
  }
}
```

## Fields

None.

## What it does

For every straight rail (rail, powered rail, detector rail, activator rail), it reads the ground height of the rail's column and of the column at each end, using the same heightmap that `terrain_matching` places blocks with.

- One end exactly one block higher: the rail becomes a slope up towards that end.
- Both ends one block higher (a one-block dip): it slopes towards the north end, or the east end for an east-west rail, as the rail sits in your NBT.
- Anything else: the rail stays flat. A step of two or more blocks leaves a break in the track, because rails can't climb it.

Curved rails are left alone, since they can't slope.

It also makes sure the rails it handles point the right way after the piece is turned. On some versions the game turns a flat straight rail sideways when its piece is rotated 180 degrees (regular rails up to 1.20.1; powered, activator and detector rails up to 1.21.5). This processor works out each rail's final shape itself, so its rails come out right on every version. Rails in pieces without it still get the game's behaviour.

## Gotchas

- **Only for `terrain_matching` pieces.** It works out where the next rail will be from the ground height, which only holds when that rail is also terrain-matched. On a `rigid` piece it would slope rails that are actually level.
- **Keep every track piece's rails at the same height in the NBT, with a solid block under each one.** That is how a rail knows where the rail in the next piece will be, so the track joins up across pieces and chunk borders. The block under the higher rail is also what holds a slope rail up. Without it the slope drops off as an item the first time a block next to it changes.
- **Make corners `rigid`, or accept breaks next to them.** Curves can't slope, so a curve on sloping ground leaves a step on one side.
- **Don't judge it with `/place`.** In a loaded world, every rail placed by a command shapes itself from the rails already around it, like a rail a player places. That happens with or without this processor, so the result differs from real world generation. To see what players get, look at the track in newly generated chunks.

## See also

- [Structure Processors](Structure-Processors) overview.
- [`super_gravity_processor`](super_gravity_processor) for other pieces that should follow the ground.
