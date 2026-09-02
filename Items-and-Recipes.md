# Items and Recipes

Every item Overhaul adds, with what it is worth and how to make it. Saturation is the vanilla
*saturation modifier*; absolute saturation works out to `nutrition × modifier × 2`.

---

## Crops and produce

| Item | Nutrition | Sat. | Recipe |
| --- | --- | --- | --- |
| **Tomato** | 2 | 0.3 | Harvest a fully grown Tomato crop |
| **Lettuce** | 1 | 0.3 | Harvest a fully grown Lettuce crop |
| **Corn** | 2 | 0.3 | Harvest a fully grown Corn crop |
| **Chili Pepper** | 1 | 0.1 | Harvest a fully grown Chili Pepper crop |

## Seeds

| Item | Recipe |
| --- | --- |
| **Tomato Seeds** | 1 Tomato → 1 seed (shapeless), or 6% from grass / tall grass / fern |
| **Lettuce Seeds** | 1 Lettuce → 1 seed (shapeless), or 6% from grass |
| **Corn Seeds** | 1 Corn → 1 seed (shapeless), or 6% from grass |
| **Chili Pepper Seeds** | 1 Chili Pepper → 1 seed (shapeless), or 6% from grass |

## Cooked and processed goods

| Item | Nutrition | Sat. | Stack | Recipe |
| --- | --- | --- | --- | --- |
| **Cooked Corn** | 5 | 0.6 | 64 | Corn — smelted (200t), smoked (100t) or campfire (600t), 0.35 xp |
| **Popcorn** | 3 | 0.2 | 64 | Corn — **blasted** (100t), 0.35 xp |
| **Toast** | 6 | 0.7 | 64 | Bread — smoked (100t) or campfire (400t), 0.1 xp |
| **Fried Egg** | 3 | 0.4 | 64 | Egg — smelted (200t) or campfire (400t), 0.2 xp |
| **Flour** | — | — | 64 | 2 Wheat → 1 (shapeless). **Not edible** |
| **Dough** | — | — | 64 | Flour + Water Bucket → 1 (shapeless). **Not edible** |
| **Pasta** | 5 | 0.6 | 64 | Dough + Flour → **2** (shapeless) |
| **Cheese** | 4 | 0.6 | 64 | Milk Bucket + Flour → **2** (shapeless) |
| **Chocolate** | 3 | 0.4 | 64 | Cocoa Beans + Sugar + Milk Bucket → **2** (shapeless) |
| **Trail Mix** | 6 | 0.8 | 64 | Glow Berries + Sweet Berries + Cocoa Beans + Wheat Seeds → **3** |
| **Tomato Sauce** | 4 | 0.5 | 16 | 2 Tomato + Chili Pepper + Bowl → 1. Returns the **bowl** |
| **Jam** | 4 | 0.4 | 16 | 2 Sweet Berries + Sugar + Glass Bottle → 1. Returns the **bottle** |
| **Honey Glazed Ham** | 10 | 1.0 | 16 | Cooked Porkchop + Honey Bottle + Sugar → 1 |
| **Golden Baked Potato** | 7 | 1.0 | 16 | Baked Potato ringed with **8 Gold Nuggets** → 1 |

Note that corn takes a different path depending on the heat: a furnace, smoker or campfire gives you
**Cooked Corn**, but a blast furnace gives you **Popcorn**.

**Flour and Dough are not edible.** They are crafting ingredients that still carry a flavour (both
Grain, raw), so they still count as an ingredient in a meal.

## Food given to items that already exist

| Item | Nutrition | Sat. | What changed |
| --- | --- | --- | --- |
| **Glistering Melon Slice** | 4 | 9.6 | Edible at last. Still a brewing ingredient |

Configured through `vanillaFoods` in `tasty.json`, which takes the same entry shape as any other
food and works on any registered item.

## Blocks

| Block | Recipe | What it does |
| --- | --- | --- |
| **Chunk Loader** | An enchanting table's shape: eye of ender on top, **2 nether stars** either side of an obsidian centre, obsidian along the bottom | Keeps its own chunk loaded. From the [Multiplayer module](Multiplayer-Module) |

## Meals

Meals are assembled, not fixed — their nutrition, saturation and effects are computed from what went
into them. See **[Meals and Flavours](Meals-and-Flavours)**.

| Meal | Base | Ingredients | Stack | Returns |
| --- | --- | --- | --- | --- |
| **Salad** | Bowl | 2–4, any | 16 | Bowl |
| **Stew** | Bowl | 2–5, cooked only | 16 | Bowl |
| **Sandwich** | Bread | 1–3, any | 16 | — |
| **Skewer** | Stick | 2–4, cooked only | 16 | — |
| **Pie** | Dough | 2–3, any | 8 | — |
| **Elote** | Cooked Corn | 1 Chili Pepper | 16 | — |

## Backpacks

| Item | Rows | Slots | Rarity | Recipe |
| --- | --- | --- | --- | --- |
| **Backpack** | 1 | 9 | Common | Shaped: 7 Leather + 1 String + 1 Chest |
| **Copper Backpack** | 2 | 18 | Common | Smithing: Backpack + template + Copper Ingot |
| **Iron Backpack** | 3 | 27 | Common | Smithing: Copper Backpack + template + Iron Ingot |
| **Gold Backpack** | 4 | 36 | Rare | Smithing: Iron Backpack + template + Gold Ingot |
| **Diamond Backpack** | 5 | 45 | Rare | Smithing: Gold Backpack + template + Diamond |
| **Netherite Backpack** | 6 | 54 | Epic | Smithing: Diamond Backpack + template + Netherite Ingot. **Fire resistant** |

The leather backpack's shape:

```
L S L      L = Leather
L C L      S = #c:strings
L L L      C = Chest
```

Backpacks stack to 1 and, by default, cannot be put inside one another.

| Item | Recipe |
| --- | --- |
| **Backpack Upgrade Smithing Template** | Found in loot chests (20% in 13 tables). Duplicate with template + 4 Leather + 2 String → 2. Reverse: 1 template alone → 4 Leather |

Full details on **[Backpack Module](Backpack-Module)**.

---

## Item ids

<details>
<summary>All registered ids</summary>

```
overhaul:tomato                  overhaul:tomato_seeds
overhaul:lettuce                 overhaul:lettuce_seeds
overhaul:corn                    overhaul:corn_seeds
overhaul:chili_pepper            overhaul:chili_pepper_seeds
overhaul:cooked_corn             overhaul:popcorn
overhaul:flour                   overhaul:dough
overhaul:cheese                  overhaul:pasta
overhaul:toast                   overhaul:tomato_sauce
overhaul:jam                     overhaul:chocolate
overhaul:fried_egg               overhaul:honey_glazed_ham
overhaul:trail_mix               overhaul:golden_baked_potato

overhaul:salad                   overhaul:stew
overhaul:sandwich                overhaul:skewer
overhaul:pie                     overhaul:elote

overhaul:backpack                overhaul:copper_backpack
overhaul:iron_backpack           overhaul:gold_backpack
overhaul:diamond_backpack        overhaul:netherite_backpack
overhaul:backpack_upgrade_smithing_template

overhaul:chunk_loader
```

Blocks: `overhaul:tomato`, `overhaul:lettuce`, `overhaul:corn`, `overhaul:chili_pepper` (crops).

Tags published: `overhaul:backpacks`, `curios:back`, `accessories:back`, `trinkets:back`.

</details>
