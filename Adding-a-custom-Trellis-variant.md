## Registration
Trellis variants can be created by creating a new instance of the TrellisVariant class. This is what an example registry of a new Trellis type would look like:

```java
public class ExampleModTrellises {
    public static final TrellisVariant REDWOOD = new TrellisVariant("examplemod", "redwood", ExampleModItems.REDWOOD_PLANKS);
}
```
The first parameter is your mod id and is used to specify what mod id it will register trellis blocks under.

The second parameter is the name/id of the trellis variant. (dont include "trellis" in the name, it is added automatically)

The final parameter is the planks item for the wood type of the trellis - this is used for generating the crafting recipe. You can ignore it if there is no corresponding planks item, or if you are going to use a custom recipe for it.

***

The following code can be copied into your data generation class(es) to generate the other files needed for the trellis, such as the model and loot table. Be sure to replace the MOD_ID string with the mod's mod id.

## Loot Table Generation
```java
       for (TrellisVariant trellis: TrellisVariants.TrellisVariants) {
            if (Objects.equals(trellis.getId(), "MOD_ID")) {
                addDrop(TrellisUtil.getTrellisFromVariant(trellis));
                for (VineCrop crop : TrellisVariants.VineCrops) {
                    addDrop(TrellisUtil.getCropTrellisFromVariant(trellis, crop),
                            plantedTrellisDrops(
                                    TrellisUtil.getCropTrellisFromVariant(trellis, crop),
                                    crop.getSeedsItem(),
                                    TrellisUtil.getTrellisFromVariant(trellis)));
                }
                for (DecorativeVine vine : TrellisVariants.DecorativeVines) {
                    addDrop(TrellisUtil.getDecorTrellisFromVariant(trellis, vine),
                            plantedTrellisDrops(
                                    TrellisUtil.getDecorTrellisFromVariant(trellis, vine),
                                    vine.getPlantItem(),
                                    TrellisUtil.getTrellisFromVariant(trellis)));
                }
            }
        }

public LootTable.Builder plantedTrellisDrops(Block block, Item plant, Block trellis) {
        return LootTable.builder()
                .pool(LootPool.builder().rolls(ConstantLootNumberProvider.create(1.0F))
                        .with(this.applyExplosionDecay(block, ItemEntry.builder(plant))))
                .pool(LootPool.builder().rolls(ConstantLootNumberProvider.create(1.0F))
                        .with(this.applyExplosionDecay(block, ItemEntry.builder(trellis))));
}
```

## Block Model Generation
```java
       for (TrellisVariant trellis : TrellisVariants.TrellisVariants) {
            if (Objects.equals(trellis.getId(), "MOD_ID")) {
                ModTemplateModels.registerTrellis(blockStateModelGenerator, TrellisUtil.getTrellisFromVariant(trellis));
                for (VineCrop crop : TrellisVariants.VineCrops) {
                    ModTemplateModels.registerCropTrellis(blockStateModelGenerator,
                            TrellisUtil.getCropTrellisFromVariant(trellis, crop),
                            trellis.getTrellisName(),
                            crop.getName() + "_trellis_vines",
                            crop.getName() + "_trellis_foliage",
                            trellis.getId());
                }
                for (DecorativeVine vine : TrellisVariants.DecorativeVines) {
                    ModTemplateModels.registerUpsideDownDecorTrellis(blockStateModelGenerator,
                            TrellisUtil.getDecorTrellisFromVariant(trellis, vine),
                            trellis.getTrellisName(),
                            vine.getName() + "_trellis_vines",
                            vine.getName() + "_trellis_foliage",
                            trellis.getId());
                }
            }
        }
```

## Recipe Generation
```java
        for (TrellisVariant trellis : TrellisVariants.TrellisVariants) {
            if (Objects.equals(trellis.getId(), "MOD_ID")) {
                if (trellis.getPlanks() != Items.STICK) {
                    ShapedRecipeJsonBuilder.create(RecipeCategory.DECORATIONS, TrellisUtil.getTrellisFromVariant(trellis))
                            .pattern("# #")
                            .pattern(" P ")
                            .pattern("# #")
                            .input('#', Items.STICK)
                            .input('P', trellis.getPlanks())
                            .criterion(hasItem(Items.STICK), conditionsFromItem(Items.STICK))
                            .criterion(hasItem(trellis.getPlanks()), conditionsFromItem(trellis.getPlanks()))
                            .group("trellis")
                            .offerTo(exporter);
                } else {
                    ShapedRecipeJsonBuilder.create(RecipeCategory.DECORATIONS, TrellisUtil.getTrellisFromVariant(trellis))
                            .pattern("# #")
                            .pattern(" # ")
                            .pattern("# #")
                            .input('#', Items.STICK)
                            .criterion(hasItem(Items.STICK), conditionsFromItem(Items.STICK))
                            .group("trellis")
                            .offerTo(exporter);
                }
            }
        }
```

## Methods
There are a few methods you can use to get certain values of a Trellis variant:

`.getName()` - gets the name/id of the Trellis variant (for example, "redwood")

`.getTrellisName()` - gets the name/id of the Trellis that would be used for the block id (for example, "redwood_trellis")

`.getId()` - gets the mod id that the Trellis variant is registered in (for example, "examplemod")

`.getPlanks()` - gets the planks item related to the Trellis variant (for example, REDWOOD_PLANKS)

***

To refer to a specific Trellis, you can use the `.getTrellisFromVariant()`, `.getCropTrellisFromVariant()`, and `.getDecorTrellisFromVariant()` methods in the `TrellisUtil` class. As an example, you could use this code to add a Redwood Trellis to an item group:
```java
entries.add(TrellisUtil.getTrellisFromVariant(ExampleModTrellises.REDWOOD))
```
***

The `TrellisVariants`, `VineCrops`, and `DecorativeVines` lists in the `TrellisVariants` class can be used to get every variant of each trellis part and use it in a loop. if you have multiple custom Trellis variants and you want to add them to an item group iteratively, you could do something like this:
```java
for (TrellisVariant trellis : TrellisVariants.TrellisVariants) {
    if (Objects.equals(trellis.getId(), "MOD_ID")) {
        entries.add(TrellisUtil.getTrellisFromVariant(trellis));
    }
}
```
***

**NOTE:** Custom vine crops and decorative vines aren't possible right now due to technical limitations.