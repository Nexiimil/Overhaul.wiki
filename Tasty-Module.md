# 🍅 Tasty Module

`config/overhaul/tasty.json` · module id `tasty`

Four crops, eighteen items, and six meals built on a rule you can learn in one sitting.

The idea is that **eating plain food just feeds you**. Effects only ever come from meals, which is
what makes cooking worth the trouble rather than an optional flourish — and what a meal does to you
is predictable before you make it, because every ingredient belongs to a family and every family has
exactly one effect.

- **[Meals and Flavours](Meals-and-Flavours)** — the six meals, the eleven families, and the maths
- **[Items and Recipes](Items-and-Recipes)** — every item, with nutrition and recipe

---

## Crops

Seeds drop from **short grass, tall grass and ferns** at a 6% chance each, added as an extra loot
pool the same way vanilla drops wheat seeds. The rate is deliberately low per crop: with all four
installed the combined rate stays close to vanilla's single seed drop.

A crop below full growth drops only its seed. A **fully grown** crop drops its produce, a seed, and
`0`–`bonusDropsMax` extra produce on top.

| Crop | Seed | Produce | Nutrition | Bonus drops | Family |
| --- | --- | --- | --- | --- | --- |
| Tomato | Tomato Seeds | Tomato | 2 | 0–3 | Fruit |
| Lettuce | Lettuce Seeds | Lettuce | 1 | 0–2 | Leaf |
| Corn | Corn Seeds | Corn | 2 | 0–2 | Grain |
| Chili Pepper | Chili Pepper Seeds | Chili Pepper | 1 | 0–2 | Spice |

Crops are ordinary `CropBlock`s with vanilla's eight growth stages (rendered with four textures), so bone meal, farmland, hydration and
trampling all behave exactly as they do for wheat. Each also has a **produce → seed** crafting
recipe, so a single tomato can always be turned back into a tomato seed.

Drops are produced directly rather than through a loot table, which is what keeps `bonusDropsMax` a
config option — a loot table would have to be regenerated and reloaded to change it. A pack that
wants full control over drops can still override the block the usual way.

## Foods

Eighteen items, from raw produce through to a Golden Baked Potato. Full table with recipes on
**[Items and Recipes](Items-and-Recipes)**.

Two of them — **Flour** and **Dough** — are not edible. They are crafting ingredients that still
carry a flavour, so they still count in a meal.

## Retuning food that already exists

`vanillaFoods` applies the **same food entry** to items that are already in the game, keyed by item
id. It is how this module makes something edible that was not, retunes something that was, or takes
food away from an item entirely by setting `edible` to `false`.

It works on **any registered item**, so a pack can point it at a modded one.

Shipped with one entry:

| Item | Nutrition | Saturation | Why |
| --- | --- | --- | --- |
| **Glistering Melon Slice** | 4 | 9.6 | It is a melon slice and eight gold nuggets and has never been edible |

Gold makes a food *rich* rather than filling, the same way it does for a golden carrot: four hunger,
but a lot of saturation behind it. It remains a brewing ingredient — this only means the leftovers
are worth something.

Default components are rewritten at registry load rather than patched onto individual stacks, so
every glistering melon slice in the world is edible, including ones that have been sitting in a
chest since before the module was installed.

## Meals

Put a base plus ingredients anywhere in a crafting grid. There is no fixed shape; the recipe reads
what you gave it and builds the result from it.

| Meal | Base | Ingredients | Effect duration |
| --- | --- | --- | --- |
| Salad | Bowl | 2–4, any | ×1.0 |
| Stew | Bowl | 2–5, **cooked only** | ×1.5 |
| Sandwich | Bread | 1–3, any | ×1.0 |
| Skewer | Stick | 2–4, **cooked only** | ×0.75 |
| Pie | Dough | 2–3, any | ×2.0 |
| Elote | Cooked Corn | 1 chili pepper, fixed | ×1.5 |

Full rules, the flavour table and the effect maths are on
**[Meals and Flavours](Meals-and-Flavours)**.

## Where it shows up

Everything the module registers is added to the **Food and Drinks** creative tab.

## Config

See **[Config Reference § tasty.json](Config-Reference#tastyjson)** for every key. The short version
of what the file contains:

| Section | What it holds |
| --- | --- |
| `foods` | Every edible or ingredient item, keyed by item path |
| `vanillaFoods` | Food data applied to items that already exist, keyed by item id |
| `crops` | Every crop block and its seed |
| `meals` | Every composite dish and its rules |
| `flavours` | The eleven families and their signature effect |
| `ingredients` | Item id → family and quality |
| `flavourTags` | Item tag → family and quality, for anything not named above |
| `quality` | What raw / cooked / golden are worth |
| `ingredientEffects` | Per-item overrides that bypass the family rules |
| `mealTuning` | Caps and rules shared by every meal |
