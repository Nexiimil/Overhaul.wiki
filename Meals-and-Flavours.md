# Meals and Flavours

Eating plain food just feeds you. **Effects only ever come from meals**, and what a meal does to you
is predictable before you make it — because every ingredient belongs to a family, and every family
has exactly one effect.

---

## Making a meal

Put a **base** plus **ingredients** anywhere in a crafting grid. There is no fixed shape; the recipe
reads what you gave it and computes the result.

| Meal | Base | Ingredients | Effect × | Nutrition per ing. | Ing. nutrition scale | Sat. bonus | Stack | Returns |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Salad** | Bowl | 2–4, any | ×1.0 | +1 | 0.5 | +1.0 | 16 | Bowl |
| **Stew** | Bowl | 2–5, **cooked only** | ×1.5 | +2 | 0.6 | +2.0 | 16 | Bowl |
| **Sandwich** | Bread | 1–3, any | ×1.0 | +2 | 0.7 | +1.5 | 16 | — |
| **Skewer** | Stick | 2–4, **cooked only** | ×0.75 | +2 | 0.8 | +1.0 | 16 | — |
| **Pie** | Dough | 2–3, any | ×2.0 | +3 | 0.6 | +2.5 | 8 | — |
| **Elote** | Cooked Corn | 1 Chili Pepper, fixed | ×1.5 | +2 | 0.7 | +1.5 | 16 | — |

The ingredient limits count **what you added**, not the container — "2 to 4 ingredients" means the
same thing whether or not the base happens to be edible.

The base is always consumed. `convertsTo` decides what comes back **after eating**, which is why a
salad hands you the bowl back but a sandwich does not.

### What counts as an ingredient

Anything edible, plus anything the config gives a flavour to. That second clause is what lets Flour
and Dough — which are not edible — still count towards a meal.

### Cooked-only meals

A stew or a skewer wants prepared food, and "prepared" is exactly what the quality ladder below
already describes. So the same rule that decides how strong an ingredient is also decides whether it
is allowed in: an ingredient qualifies if its quality is **cooked** or **golden**.

---

## Flavour families — the pattern

**Every ingredient belongs to a family, and every family has exactly one effect.** That is the whole
rule. Meat means Strength whether it is beef, mutton or a modded steak; Grain means Speed whether it
is corn, bread or pasta.

| Family | Effect | Base duration | What is in it |
| --- | --- | --- | --- |
| 🥩 **Meat** | Strength | 15s (300t) | All meat and eggs |
| 🐟 **Fish** | Water Breathing | 20s (400t) | Cod, salmon, tropical fish |
| 🌾 **Grain** | Speed | 15s (300t) | Corn, wheat, bread, pasta, popcorn, toast, flour, dough |
| 🥕 **Root** | Night Vision | 15s (300t) | Carrot, potato, beetroot |
| 🥬 **Leaf** | Jump Boost | 15s (300t) | Lettuce, kelp |
| 🍎 **Fruit** | Regeneration | 6s (120t) | Tomato, apple, melon, berries, jam, trail mix |
| 🍬 **Sweet** | Absorption | 20s (400t) | Sugar, cocoa, honey, chocolate, cookies, pumpkin pie |
| 🥛 **Dairy** | Haste | 20s (400t) | Milk, cheese |
| 🌶️ **Spice** | Fire Resistance | 15s (300t) | Chili pepper |
| 🍄 **Fungus** | Resistance | 15s (300t) | Brown and red mushrooms |
| 🤢 **Foul** | Hunger | 15s (300t) | Rotten flesh, poisonous potato |

## Quality — preparation makes an ingredient stronger, never different

| Quality | Duration | Amplifier | Example |
| --- | --- | --- | --- |
| **Raw** | ×1 | — | Beef → 15s Strength |
| **Cooked** | ×2 | — | Cooked Beef → 30s Strength |
| **Golden** | ×3 | **+1** | Golden Carrot → 45s Night Vision II |

---

## The maths

For one ingredient contributing one effect:

```
duration = family base duration
         × quality multiplier      (raw 1.0 / cooked 2.0 / golden 3.0)
         × meal effectDurationScale
         × repeat weight           (0.5 ^ times already seen)

amplifier = family amplifier + (golden ? 1 : 0)
```

Then across the whole meal:

- **Effects of the same id merge.** Durations **add up**; the amplifier is the **highest** of them,
  and so is the chance.
- **A variety bonus adds one amplifier level to every effect** when the meal has at least
  `varietyBonusThreshold` (4) **distinct** ingredients.
- **Every effect is capped** at `maxEffectDuration` (6000 ticks = 5 minutes).

Nutrition and saturation:

```
nutrition  = Σ (ingredient nutrition × ingredientNutritionScale + nutritionPerIngredient) × weight
saturation = Σ (ingredient saturation × ingredientNutritionScale) × weight + saturationBonus
```

capped at `maxNutrition` (20) and `maxSaturation` (20).

### Two rules stop meals becoming a stat dump

**Diminishing repeats.** Each repeat of the same ingredient contributes `diminishingRepeats` (0.5) of
the one before it — full, then half, then a quarter. Five different things beat five steaks, for both
nutrition and effect duration.

**Variety bonus.** A meal of four or more distinct ingredients gets one extra amplifier level on
everything it grants. Together these push you towards cooking with what you have rather than farming
one perfect ingredient.

### Worked example

A **Stew** of Cooked Beef, Cooked Cod and Baked Potato:

| Ingredient | Family | Quality | Base | × quality | × meal (1.5) | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Cooked Beef | Meat | cooked | 300t | 600t | 900t | Strength **45s** |
| Cooked Cod | Fish | cooked | 400t | 800t | 1200t | Water Breathing **60s** |
| Baked Potato | Root | cooked | 300t | 600t | 900t | Night Vision **45s** |

Three distinct ingredients, so no variety bonus. Add a fourth — say Cheese — and every one of those
goes up a level, and you gain Haste on top.

Now the same stew with **three Cooked Beef instead**:

| Copy | Weight | Duration |
| --- | --- | --- |
| 1st | 1.0 | 900t |
| 2nd | 0.5 | 450t |
| 3rd | 0.25 | 225t |

They merge into a single **Strength for 1575 ticks (~79s)** — longer than one beef, but nowhere near
three times as long, and with none of the other effects.

---

## Named dishes

A meal's `allowedIngredients` list restricts what may go into it. Leave it empty for an open-ended
meal like a salad; fill it in for a named dish that is meant to be one specific thing. The list takes
item ids and, with a leading `#`, tags.

**Elote** is the shipped example. Its `allowedIngredients` names a chili pepper and nothing else, so
the recipe is exactly cooked corn plus a chili. It also sets `baseCountsAsIngredient`: a bowl or a
stick is only a container, but the cob is the larger half of an elote, so it contributes its own
Speed alongside the chili's Fire Resistance.

Nothing about that is elote-specific in code — both effects still come out of the flavour families.
Either option is available to any meal, including one you add yourself.

---

## The exceptions

Three ingredients ignore the families entirely, because what they do to you *is* the point. These are
`ingredientEffects` entries, and anything listed there wins over its family:

| Ingredient | Effect |
| --- | --- |
| Spider Eye | Poison, 10s |
| Pufferfish | Nausea 10s **and** Poison 10s |
| Suspicious Stew | Blindness 10s, **50% chance** |

---

## Modded food works without configuration

Anything not named in `ingredients` falls back to the conventional food tags, so a modded steak lands
in Meat and a modded berry in Fruit on its own:

| Tag | Family | Quality |
| --- | --- | --- |
| `c:foods/cooked_meat` | Meat | cooked |
| `c:foods/raw_meat` | Meat | raw |
| `c:foods/cooked_fish` | Fish | cooked |
| `c:foods/raw_fish` | Fish | raw |
| `c:foods/bread` | Grain | cooked |
| `c:foods/dough` | Grain | raw |
| `c:foods/cookie` | Sweet | cooked |
| `c:foods/candy` | Sweet | cooked |
| `c:foods/pie` | Sweet | cooked |
| `c:foods/berry` | Fruit | raw |
| `c:foods/fruit` | Fruit | raw |
| `c:foods/vegetable` | Root | raw |
| `c:foods/golden` | Fruit | golden |
| `c:foods/food_poisoning` | Foul | raw |

Lookup order is **explicit per-item effect → named family → tag family**, so naming an item in
`ingredients` always overrides whatever its tags would have implied.

---

## Every named ingredient

<details>
<summary>The full shipped <code>ingredients</code> table</summary>

| Family | Raw | Cooked | Golden |
| --- | --- | --- | --- |
| **Meat** | Beef, Porkchop, Chicken, Mutton, Rabbit, Egg | Cooked Beef, Cooked Porkchop, Cooked Chicken, Cooked Mutton, Cooked Rabbit, Fried Egg | Honey Glazed Ham |
| **Fish** | Cod, Salmon, Tropical Fish | Cooked Cod, Cooked Salmon | — |
| **Grain** | Wheat, Corn, Flour, Dough | Bread, Cooked Corn, Popcorn, Toast, Pasta | — |
| **Root** | Carrot, Potato, Beetroot | Baked Potato | Golden Carrot |
| **Leaf** | Lettuce, Kelp | Dried Kelp | — |
| **Fruit** | Tomato, Apple, Melon Slice, Sweet Berries, Glow Berries, Chorus Fruit | Jam, Tomato Sauce, Trail Mix | Golden Apple, Enchanted Golden Apple |
| **Sweet** | Sugar, Cocoa Beans, Honey Bottle | Cookie, Pumpkin Pie, Chocolate | — |
| **Dairy** | Milk Bucket | Cheese | — |
| **Spice** | Chili Pepper | — | — |
| **Fungus** | Brown Mushroom, Red Mushroom | — | — |
| **Foul** | Rotten Flesh, Poisonous Potato | — | — |

Anything in the **Cooked** or **Golden** columns is eligible for a Stew or a Skewer.

</details>

---

## Under the hood

A finished meal is an **ordinary vanilla food**. Nutrition, saturation and status effects are baked
into the stack as the vanilla `FOOD` and `CONSUMABLE` components, so eating one runs entirely through
vanilla code and behaves correctly with anything else that reads those components. The only Overhaul
component on it is the ingredient list, and that is purely for the tooltip.

The recipe itself is a `CustomRecipe` because the output depends on the inputs in a way no fixed
recipe can describe. The recipe JSON only names the container item, the meal's config key and the
resulting item; every number that decides how good the meal is lives in `tasty.json`. Retuning meals
therefore never means regenerating recipes by hand.
