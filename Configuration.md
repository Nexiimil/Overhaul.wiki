# Configuration

Everything lives in `config/overhaul/`, written on first launch.

| File | What it controls |
| --- | --- |
| `overhaul.json` | Which modules are enabled |
| `tasty.json` | Foods, crops, meals and the flavour family table |
| `backpack.json` | Backpack tiers, sizes and the upgrade ladder |
| `magical.json` | Anvil rules, the two enchantments, bookshelf behaviour |
| `mob.json` | Mob teams, per-mob tuning, dispensers and villager trades |
| `inventory.json` | Quick-stacking, sorting, locked slots, the bin and shulker boxes |
| `inventory-client.json` | Client-side only: which way the sort buttons are set |
| `multiplayer.json` | What a new team allows, and the limits over all of them |

For the full list of keys and defaults, see **[Config Reference](Config-Reference)**.

**Claims are the exception.** Who owns a chunk, who leads a team and what that team allows live in
the world rather than in a file, and are set in game with `/overhaul claim`. `multiplayer.json` only
holds what a team starts out with and the limits an operator sets over all of them.

---

## Three things worth knowing

### 1. Recipes are real recipes

Every recipe in the config is a thin, flat mirror of the vanilla recipe JSON, and Overhaul generates
a **data pack** from it at startup rather than parsing it itself. That has one consequence worth
saying out loud: changing a recipe's `type` from `crafting_shaped` to `smelting` produces a genuine
smelting recipe. Anything vanilla can express, the config can express — including recipe types added
by other mods, which are passed through with whatever fields you filled in and handed to the game's
own serialiser.

### 2. Adding entries works, not just editing them

The `foods`, `crops`, `meals`, `tiers` and `teams.members` maps register whatever is in them. A pack
can add its own food, with its own recipe, nutrition and flavour family, and the only thing it needs
to supply from outside the config is a texture. Same for backpack tiers and mob factions.

All of these are server-owned except `inventory-client.json`, which is a single client preference
written by clicking the sort buttons in game — see
**[Inventory Module § Sorting](Inventory-Module#sorting)**.

### 3. The files are rewritten on load

`rewriteConfigsOnLoad` is `true` by default: Overhaul loads each file, fills in any option added by a
mod update, and writes it back. That keeps a config from silently missing new options, at the cost of
your formatting and any comments you added.

Set it to `false` if you want to hand-edit and keep your own layout. The trade is that options added
by a future update will not appear on disk until you delete the file and let it regenerate.

---

## The recipe format

A recipe object accepts these fields. Only the ones relevant to its `type` are used.

| Field | Type | Meaning |
| --- | --- | --- |
| `enabled` | boolean | Turn one recipe off without disabling the item it produces |
| `type` | string | Vanilla recipe type, with or without the `minecraft:` prefix |
| `pattern` | list of strings | Crafting grid rows; a space means empty. Shaped only |
| `key` | map | Pattern symbol → ingredient. Shaped only |
| `ingredients` | list | Shapeless ingredients, or the single input for cooking and stonecutting |
| `template`, `base`, `addition` | string | Smithing table slots |
| `result` | string | Item id produced |
| `count` | int | How many |
| `resultComponents` | map | Data components applied to the result, in vanilla component JSON form |
| `group` | string | Recipe book grouping |
| `category` | string | Recipe book tab |
| `experience` | float | Cooking recipes |
| `cookingTime` | int | Cooking recipes, in ticks |

### Ingredient fields

An ingredient is a string, and it takes three forms:

| Written as | Means |
| --- | --- |
| `"minecraft:leather"` | That exact item |
| `"#c:strings"` | Anything in that item tag |
| `"minecraft:oak_log,minecraft:birch_log"` | Any **one** of these |

### Recipe types

`crafting_shaped`, `crafting_shapeless`, `smelting`, `smoking`, `blasting`, `campfire_cooking`,
`stonecutting` and `smithing_transform` are all understood directly. Anything else is emitted with
whichever fields were filled in and left to the game to validate — which is how a recipe type from a
third-party mod can be used here without Overhaul knowing about it.

### Examples

Shaped:

```json
"crafting": {
  "type": "crafting_shaped",
  "pattern": ["LSL", "LCL", "LLL"],
  "key": { "L": "minecraft:leather", "S": "#c:strings", "C": "minecraft:chest" },
  "result": "overhaul:backpack",
  "count": 1,
  "category": "equipment"
}
```

Shapeless:

```json
"from_milk": {
  "type": "crafting_shapeless",
  "ingredients": ["minecraft:milk_bucket", "overhaul:flour"],
  "result": "overhaul:cheese",
  "count": 2
}
```

Cooking:

```json
"smoking": {
  "type": "smoking",
  "ingredients": ["overhaul:corn"],
  "result": "overhaul:cooked_corn",
  "experience": 0.35,
  "cookingTime": 100,
  "category": "food"
}
```

Smithing:

```json
"upgrade": {
  "type": "smithing_transform",
  "template": "overhaul:backpack_upgrade_smithing_template",
  "base": "overhaul:copper_backpack",
  "addition": "minecraft:iron_ingot",
  "result": "overhaul:iron_backpack"
}
```

---

## The generated data pack

At startup each enabled module hands its recipes to a pack builder, and the result is mounted as a
runtime data pack, served straight out of memory. It is marked **required** and fixed at the **top**
of the pack stack, so it always applies and you can never end up in a world where the items exist but
their recipes do not. Two things follow from that:

- **A generated recipe with a vanilla id replaces the vanilla one.** This is how the bookshelf is
  re-crafted without books rather than having a second recipe added alongside the old one.
- **The pack can carry more than recipes.** Item tags and the empty bookshelf texture are emitted
  through the same mechanism, so a feature that is switched off in the config simply does not emit
  its files, instead of shipping in the jar and applying unconditionally.

Recipe ids are derived from the map key, so the `"from_milk"` in the example above becomes
`overhaul:cheese_from_milk`. Renaming a key renames the recipe.

A world data pack can still override any individual recipe by declaring the same id — normal pack
precedence, unchanged.

---

## Reloading

Config changes are read at startup only. Editing a file and running `/reload` will not pick it up —
restart the game or the server.
