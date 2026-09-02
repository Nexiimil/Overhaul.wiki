# Overhaul

A modular Fabric mod for Minecraft **26.2**. Independent modules — **Tasty**, **Backpack**,
**Magical**, **Mob**, **Inventory** and **Multiplayer** — each of which can be switched off, and every item, recipe
and number in them can be retuned from JSON without touching code.

This wiki is the full reference. The [README](https://github.com/Nexiimil/Overhaul) is the short
version.

---

## Start here

| Page | What's on it |
| --- | --- |
| **[Getting Started](Getting-Started)** | Requirements, installing, what happens on first launch |
| **[Configuration](Configuration)** | How the config system works, and the recipe format |
| **[Config Reference](Config-Reference)** | Every option in every file, with its default |
| **[Commands and Game Rules](Commands)** | `/overhaul claim`, `/overhaul difficulty`, `/overhaul moon`, and the two moon game rules |

## The modules

| Module | Page | In one line |
| --- | --- | --- |
| 🍅 Tasty | **[Tasty Module](Tasty-Module)** | Four crops, eighteen items, and cooking that means something |
| 🎒 Backpack | **[Backpack Module](Backpack-Module)** | Six tiers of storage, with a reason not to carry six of them |
| 📖 Magical | **[Magical Module](Magical-Module)** | Anvils without a wall, two enchantments, bookshelves you stock |
| 💀 Mob | **[Mob Module](Mob-Module)** | Factions that don't defuse themselves, and mobs with a shape |
| 🧰 Inventory | **[Inventory Module](Inventory-Module)** | Quick-stacking, sorting, locked slots and a bin |
| 🚩 Multiplayer | **[Multiplayer Module](Multiplayer-Module)** | Chunk claims on vanilla teams, and chunk loaders |

Tasty is large enough to have its own sub-pages:

- **[Meals and Flavours](Meals-and-Flavours)** — the six meals, the eleven flavour families and the
  maths that turns ingredients into effects
- **[Items and Recipes](Items-and-Recipes)** — every item Overhaul adds, with nutrition and recipe

## For pack and mod authors

- **[Compatibility](Compatibility)** — modded food, accessory mods, resource packs, data packs
- **[Building and Testing](Building-and-Testing)** — Gradle tasks, gametests, IDE setup
- **[Architecture](Architecture)** — how the mod is put together, and why
- **[FAQ](FAQ)**

---

## The short version

Overhaul is a set of unrelated changes that share one idea: **the rules should be learnable, and
the numbers should be yours.**

- **Nothing is hardcoded.** Foods, crops, meals, backpack tiers, mob factions and every recipe live
  in `config/overhaul/`. Adding an entry works as well as editing one.
- **Recipes are real recipes.** The config mirrors vanilla recipe JSON and Overhaul builds a data
  pack from it at startup. Change a `type` from `crafting_shaped` to `smelting` and you get a real
  smelting recipe.
- **Modules are independent.** Turn any of them off and the rest carry on. A disabled module
  registers nothing and its mixin hooks return early.
- **Modded content works without configuration.** Foods fall back to the conventional `c:foods/*`
  tags, so a modded steak lands in the Meat family on its own.
