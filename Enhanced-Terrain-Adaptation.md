# Enhanced terrain adaptation

Reshapes the terrain around each structure piece by adding or removing land with a smooth falloff, instead of vanilla's blocky beard. Use it when a structure needs to sit in the landscape convincingly and vanilla's `terrain_adaptation` is too crude.

A reduced port of the equivalent feature in [YUNG's API](https://github.com/YUNG-GANG/YUNGs-API) (YungNickYoung).

It works on both of MSL's jigsaw structure types, `moogs_structures:moogs_structures_generic_jigsaw_structure` and `moogs_structures:moogs_structures_generic_nether_jigsaw_structure` (the regular type gained it in MSL 3.4.0). It only ever touches structures of those two types: vanilla structures and other mods' structures keep their own terrain adaptation, untouched.

## Minimal example

From MMR's nether mineshaft, on the structure JSON:

```json
{
  "type": "moogs_structures:moogs_structures_generic_nether_jigsaw_structure",
  "terrain_adaptation": "none",
  "enhanced_terrain_adaptation": {
    "kernel_size": 5,
    "kernel_distance": 5,
    "top": "bury",
    "bottom": "bury",
    "bottom_offset": 1.0,
    "padding": { "x": 1, "top": 1, "bottom": 0, "z": 1 }
  }
}
```

Set `terrain_adaptation` to `none` alongside it. The two systems stack rather than replace, so leaving vanilla's on doubles up the effect.

A gentle setting that looks like vanilla's `beard_thin`, but only shapes the ground around the piece floor:

```json
"enhanced_terrain_adaptation": {
  "kernel_size": 24,
  "kernel_distance": 16,
  "top": "carve",
  "bottom": "bury",
  "band": { "bottom": 1, "top": 1 }
}
```

## Fields

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `kernel_size` | int | yes | | How far the effect reaches. Reach in blocks is half this, rounded down. |
| `kernel_distance` | int | yes | | Falloff width. Higher keeps the effect strong further out. |
| `top` | string | yes | | `carve`, `bury` or `none`, applied above the piece floor. |
| `bottom` | string | yes | | Same, applied below it. |
| `bottom_offset` | number | no | `0` | Shifts the affected region up or down. Whole numbers only in practice. |
| `padding` | object | no | all zero | Grows or shrinks the piece box before adapting. `x`, `top`, `bottom`, `z`, all int, negatives allowed. |
| `band` | object | no | | Restricts the effect to a horizontal slab. See below. |

`carve` removes terrain, `bury` adds it, `none` leaves it alone.

Instead of the object you can write the string `"none"`, which means no enhanced adaptation (MSL 3.6.0 and newer). That is mostly useful on a single piece, see [Per-piece overrides](#per-piece-overrides).

`kernel_size` is a hard cutoff and `kernel_distance` shapes the falloff inside it, so tune them together. Roughly, set `kernel_distance` near the square of the reach. Prefer odd `kernel_size` values, since even ones make the kernel lopsided. `kernel_size: 1` and `kernel_distance: 0` both silently disable the effect, and so do `top` and `bottom` both set to `none`.

Note `padding.x` and `padding.z` follow the piece's rotation, so on a piece rotated a quarter turn `x` padding lands on the world Z axis.

## Per-piece overrides

The same object can go on an individual pool element, on `versioned_single_pool_element`, `mirroring_single_pool_element` or `legacy_ocean_bottom_single_pool_element`. Vanilla's `minecraft:single_pool_element` does not accept it.

```json
{
  "weight": 30,
  "element": {
    "element_type": "moogs_structures:versioned_single_pool_element",
    "projection": "rigid",
    "location": "mmr:nether_mineshaft/crossing_1",
    "processors": "mmr:nether_mineshaft_no_basalt",
    "enhanced_terrain_adaptation": {
      "kernel_size": 5,
      "kernel_distance": 4,
      "top": "bury",
      "bottom": "bury"
    }
  }
}
```

An override **replaces** the structure's settings for that piece rather than merging, so anything you leave out reverts to its default rather than inheriting. Note this example omits `bottom_offset` and `padding`, so that piece gets neither, even though the structure sets both.

`"enhanced_terrain_adaptation": "none"` on a piece turns the structure's adaptation off for that piece only, for example for a tree's canopy that sits on a trunk piece (MSL 3.6.0 and newer).

Only `rigid` elements get piece adaptation. A `terrain_matching` element only affects terrain through its jigsaw junctions.

A rigid piece's adaptation starts at that piece's own floor. A rigid child placed high up on its parent (a canopy, a tower top) would get ground raised under it, so give such pieces `"none"`. Vanilla's `beard_thin` works differently: it beards every rigid piece at the ground level of the start piece.

## Adaptation areas

By default the adaptation shapes the ground around a rigid piece's whole bounding box, so a house with a flower bed around it gets a flat pad as wide as the flower bed, and a big tree gets ground raised under its whole canopy. An adaptation area limits it to the columns that need it. Put it on a `versioned_single_pool_element` (MSL 3.6.0 and newer):

```json
{
  "weight": 1,
  "element": {
    "element_type": "moogs_structures:versioned_single_pool_element",
    "location": "mvs:houses/flower_hole",
    "processors": "minecraft:empty",
    "projection": "rigid",
    "adaptation_area": {
      "columns": [ { "x": [6, 23], "z": [3, 20] } ],
      "outside_follows_ground": true
    }
  }
}
```

This house keeps its walls and mound level and gets the structure's enhanced adaptation around those columns only. Every column outside them (the flower ring) follows the slope instead.

For a tree, let MSL find the trunk from the piece's own blocks:

```json
"adaptation_area": {
  "footprint": { "layers": 3, "blocks": "#minecraft:logs", "margin": 1 }
}
```

The trunk base is set into the ground and the canopy stays exactly as built, with nothing raised under its branches.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `columns` | array | one of | | Rectangles of columns, each `{ "x": [min, max], "z": [min, max] }`, both ends included. Template coordinates: counted from the corner the structure block saved, before rotation. |
| `footprint` | object | one of | | Finds one rectangle from the template's blocks, see below. |
| `outside_follows_ground` | boolean | no | `false` | Every column outside the area follows the ground, the way [`follow_floor_processor`](follow_floor_processor) does. |

Give exactly one of `columns` and `footprint`.

`footprint` fields:

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `layers` | int, 1 to 64 | no | `1` | How many layers, from the template's lowest block up, to look at. |
| `blocks` | block tag | no | any block | Only these blocks count, written `"#namespace:tag"`. Air, structure voids, jigsaws and structure blocks never count. |
| `margin` | int, 0 to 16 | no | `0` | Grows the rectangle on every side. |

How it behaves:

- **The shape still comes from `enhanced_terrain_adaptation`,** on the structure or on the piece. The area only says where. Without any enhanced adaptation, only `outside_follows_ground` does anything.
- **The piece has to be `rigid`.** An area on a `terrain_matching` element is an error when the pack loads.
- **The area is cut to the piece's box.** Columns listed outside the template are ignored.
- **The columns outside the area** follow the floor near the piece's placement height with `follow_floor_processor`'s rules: 16 blocks up or down at most, lava and water count as open space (on a shore those columns settle on the bottom under the water), entities move with their column, and a column with no floor in reach is left out with its entities. When most of them would have no floor, all of them are left out. The follower runs before the element's own processors, so those see each block where it ends up. The area's own columns always stay exactly where the piece put them.
- **A footprint that finds no blocks** shapes no ground at all, and logs a warning.
- **Only MSL's jigsaw types get the shaping.** `outside_follows_ground` works in any structure, as it belongs to the pool element.

## Split pieces

The other way to adapt only part of a structure is to build it as more than one piece, joined by jigsaws, and give each piece its own setting. It needs no new fields and works on every MSL version that has per-piece overrides, but it means re-saving the structure as several pieces.

- **A house with a flower bed:** the house is the rigid start piece and gets the structure's enhanced adaptation. The flower bed is four pieces around it with `"projection": "terrain_matching"`, which follow the slope and get no box adaptation.
- **A tree:** the trunk base is a rigid piece with adaptation, and the canopy is a rigid piece joined to it with `"enhanced_terrain_adaptation": "none"`.
- **In the Nether** `terrain_matching` puts pieces on the bedrock roof. Make the loose pieces `rigid`, give them [`follow_floor_processor`](follow_floor_processor) and `"enhanced_terrain_adaptation": "none"`.

Things to know:

- **`terrain_matching` pieces don't move their entities.** Armor stands, item frames and mobs stay at the height the piece was placed at while the blocks under them move. `outside_follows_ground` and `follow_floor_processor` move them.
- **Each split piece is its own box,** so nothing overlaps: a jigsaw child has to fit next to its parent.
- **Vanilla `beard_thin` beards every rigid piece,** canopy included. Use enhanced adaptation for split pieces, not vanilla's.

## Which one to use

| You have | Use |
|---|---|
| A building whose loose ground decoration (flower beds, paths, rubble) should follow the slope | `adaptation_area` with `columns` and `outside_follows_ground` |
| A big tree or anything with a narrow base and a wide top | `adaptation_area` with `footprint` |
| A structure that is already several pieces, or one you are re-saving anyway | Split pieces |
| Tall ruins in the Nether whose parts must not break apart | `adaptation_area` with the tall parts as `columns` and `outside_follows_ground`, or the whole piece rigid with a banded adaptation |

## band

Confines the effect to a slab of the piece instead of its whole height, so a tall corridor can be carved around its floor without disturbing rock far above it.

| Field | Type | Required | Notes |
|---|---|---|---|
| `bottom` | int | yes | Rows above the piece floor where the slab starts. `0` is the floor. |
| `top` | int | yes | Where it ends. |
| `piece_heights` | int array | no | Only adapt pieces whose height in blocks is exactly one of these. |

`piece_heights` is an exact match on the piece's block height, not a range. Pieces that do not match are skipped entirely, not merely unbanded. That is how you apply a band to corridors of a few known heights while leaving crossings and end caps alone.

Two things to know about `band`: it disables `padding.top` and `padding.bottom` (though `x` and `z` still apply), and it turns off smoothing at jigsaw connections for that piece.

## Gotchas

- **MSL structure types only.** On any other structure type the field doesn't exist, and pool element overrides inside one do nothing.
- **It stacks with vanilla `terrain_adaptation`.** Set that to `none` unless you specifically want both. With vanilla's beard still on, an adaptation area can't keep the ground outside it as it was.
- **Overrides replace, they do not merge.** A per-element override that omits `padding` gets zero padding, not the structure's.
- **`bottom_offset` truncates toward zero.** `1.9` acts as `1`, and `-1.9` acts as `-1`.
- Bigger `kernel_size` costs memory cubically, since the kernel is a cube of that edge length.

## See also

- [versioned_single_pool_element](versioned_single_pool_element), which accepts a per-piece override and an adaptation area.
- [`follow_floor_processor`](follow_floor_processor), which `outside_follows_ground` uses.
- [Structure Files](Structure-Files) for the rest of the structure JSON.
