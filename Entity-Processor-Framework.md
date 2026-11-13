# Entity processor framework

Most structure processors work on blocks. An entity processor works on entities, letting it change, move or remove the mobs, armor stands, item frames and minecarts saved into a piece as it is placed.

MSL ships four processors built on it:

- [`equip_armor_stand_processor`](equip_armor_stand_processor) equips armor stands from a weighted list of armor sets.
- `hanging_entity_anchor_processor` sets the block an item frame, painting or leash knot hangs on to where it was actually placed. MSL's own pool elements add it automatically.
- `vanilla_loot_swap_processor` points chests, and chest and hopper minecarts, at the vanilla loot table while a structure stands in for a vanilla one.
- [`follow_floor_processor`](follow_floor_processor) moves each entity with the column it stands in (MSL 3.5.0).

This page is for mod developers writing their own entity processor in Java. If you only write datapacks, you want the processor pages instead.

Ported and adapted from [YUNG's API](https://github.com/YUNG-GANG/YUNGs-API).

## Writing one

Extend `StructureEntityProcessor` and implement `processEntity`, plus `codec()` as with any other processor:

```java
public class MyProcessor extends StructureEntityProcessor {
    public static final MapCodec<MyProcessor> MAP_CODEC = /* ... */;

    @Override
    public StructureTemplate.StructureEntityInfo processEntity(
            ServerLevelAccessor level,
            BlockPos piecePos,
            BlockPos pieceBottomCenterPos,
            StructureTemplate.StructureEntityInfo localInfo,
            StructureTemplate.StructureEntityInfo globalInfo,
            StructurePlaceSettings settings) {
        // return globalInfo unchanged to leave the entity alone
    }

    @Override
    public MapCodec<MyProcessor> codec() {
        return MAP_CODEC;
    }
}
```

Register the codec in the structure processor registry, the same way as a block processor.

## The contract

- `localInfo` carries piece-local coordinates. Do not modify its `pos` or `blockPos`.
- `globalInfo` carries real world coordinates and already reflects any processor that ran before yours. Do not modify its `pos` or `blockPos` either.
- Return a new `StructureEntityInfo` to change the entity, `globalInfo` to leave it alone, or `null` to delete it entirely.
- Whatever you return becomes the `globalInfo` seen by the next processor in the list, so order in the processor list matters.
- Entities are processed after the piece's blocks have been placed in that chunk, so the world you read already contains the piece.

Identify the entity by reading the `id` string from its NBT. Use `globalInfo.blockPos` as a per-entity random seed if you need one to be stable.

You can also override `processBlock` on the same class if a processor needs to touch both.

## Loader support

Entity processors run on Fabric, Forge and NeoForge, on every Minecraft version MSL supports.

- **Fabric:** vanilla has no entity hook, so a mixin runs the entity processors while the structure places its entities and spawns the results itself. It only steps in for pieces whose processor list contains an entity processor, so other structures are untouched.
- **Forge and NeoForge:** the loader calls its own entity hook on every processor. MSL adds that hook to `StructureEntityProcessor` and forwards it to your `processEntity`. The loader gives no pivot, so `pieceBottomCenterPos` is the same as `piecePos` there.

Before MSL 3.4.3, Fabric on Minecraft 1.21.6 to 1.21.8 used the 1.21.5 jar, whose hook doesn't match 1.21.6's entity placement, so entity processors silently did nothing there. Fabric 1.21.6 to 1.21.8 now has its own jar.

## Gotchas

- **Failures while creating an entity are swallowed on Fabric.** A malformed entity produces no log line, just a missing entity. Check results in game rather than trusting a clean log.
- **A gametest that calls your processor directly will pass even if the framework never invokes it.** Testing the method body proves the logic, not the wiring. Verify by generating a real structure, on each loader.

## See also

- [`equip_armor_stand_processor`](equip_armor_stand_processor), the reference implementation.
- [Structure Processors](Structure-Processors) for the block-based processors.
