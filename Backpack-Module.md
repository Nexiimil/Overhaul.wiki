# 🎒 Backpack Module

`config/overhaul/backpack.json` · module id `backpack`

Six tiers of portable storage, from a nine-slot leather bag to a fifty-four-slot netherite one — and
a reason not to simply carry six leather bags instead.

---

## The tiers

| Tier | Rows | Slots | Rarity | How you get it |
| --- | --- | --- | --- | --- |
| **Backpack** | 1 | 9 | Common | Crafted: 7 Leather + 1 String + 1 Chest |
| **Copper Backpack** | 2 | 18 | Common | Smithing: Backpack + template + **Copper Ingot** |
| **Iron Backpack** | 3 | 27 | Common | Smithing: Copper Backpack + template + **Iron Ingot** |
| **Gold Backpack** | 4 | 36 | Rare | Smithing: Iron Backpack + template + **Gold Ingot** |
| **Diamond Backpack** | 5 | 45 | Rare | Smithing: Gold Backpack + template + **Diamond** |
| **Netherite Backpack** | 6 | 54 | Epic | Smithing: Diamond Backpack + template + **Netherite Ingot** |

The netherite tier is **fire resistant**. Rarity is derived from row count — six rows reads as Epic,
four or five as Rare, anything below as Common — which also colours the item's name in the tooltip.

The base recipe's shape:

```
L S L      L = Leather
L C L      S = #c:strings
L L L      C = Chest
```

### Why smithing

Each tier above the first is a **smithing table transform**. That is not decoration: a smithing
transform makes the result inherit the original's data components, **including its contents**, so
upgrading a full backpack keeps everything in it for free. It also puts the progression on the same
footing as netherite gear rather than inventing a new station for it.

Row counts are capped at **1–6** because backpacks reuse the vanilla chest screens: one to six rows
map exactly onto the vanilla `generic_9x1` through `generic_9x6` menus. There is no custom GUI to
break when a resource pack changes.

---

## The upgrade template

**Backpack Upgrade Smithing Template** is the gate on the whole ladder, and it is **found, not
crafted**. It appears with a 20% chance in each of these loot tables:

<details>
<summary>The 13 shipped loot tables</summary>

```
minecraft:chests/simple_dungeon
minecraft:chests/abandoned_mineshaft
minecraft:chests/stronghold_corridor
minecraft:chests/stronghold_crossing
minecraft:chests/desert_pyramid
minecraft:chests/jungle_temple
minecraft:chests/pillager_outpost
minecraft:chests/shipwreck_supply
minecraft:chests/woodland_mansion
minecraft:chests/bastion_other
minecraft:chests/nether_bridge
minecraft:chests/village/village_cartographer
minecraft:chests/village/village_tannery
```

</details>

Once you have one you can duplicate it, which keeps the gate at "find one" rather than "find five":

| Recipe | In | Out |
| --- | --- | --- |
| **Duplicate** | 1 Template + 4 Leather + 2 String | 2 Templates |
| **Reverse** | 1 Template, alone in the grid | 4 Leather |

The reverse recipe gives back exactly what duplication costs, so a spare template is never dead
weight. It cannot collide with the duplication recipe, because vanilla matches shapeless recipes on
exact contents.

---

## Using a backpack

- **Right-click** while holding it to open.
- **Press B** to open a backpack without holding it. The held one wins; otherwise it opens the first
  one found scanning your inventory in order. The key is rebindable, under a category named
  *Overhaul*.

The keybind is a network payload to the server, and the **server searches the inventory itself**
rather than trusting a slot index from the client.

By default a backpack cannot be put inside another backpack (`allowNesting: false`) — nesting makes
it far too easy to lose track of where something is.

---

## Overburdening

Carrying more than **three loaded backpacks** at once gives you **Slowness** and **Mining Fatigue**,
and every bag past that raises both by a level, up to a cap of III.

### Why

Without a limit there is no reason not to carry a bag for every kind of loot, which makes the upgrade
ladder pointless — six leather bags would beat one netherite one. A limit on how many you can carry
comfortably makes the ladder the answer: **one bigger bag rather than more bags**.

Slowness and Mining Fatigue rather than damage, because being loaded down should change how you
travel and work, not threaten to kill you for organising your inventory badly.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn the whole thing off |
| `maxCarried` | `3` | Bags you can carry before it starts to weigh on you |
| `effects` | Slowness, Mining Fatigue | What being overburdened does, each with a base amplifier |
| `amplifierPerExtra` | `1` | Levels added per bag past the limit |
| `maxAmplifier` | `3` | Ceiling on that escalation |
| `ignoreEmpty` | `true` | Empty bags are just leather and do not count |
| `weighBySize` | `false` | Count rows instead of bags, so a netherite bag weighs six |
| `showParticles` | `false` | Effect particles, off because the effect is near-permanent |
| `checkIntervalTicks` | `20` | How often the check runs |

The amplifier for the *n*th bag over the limit is:

```
min(maxAmplifier, effect.amplifier + (excess - 1) × amplifierPerExtra)
```

### How it behaves

The effects are **topped up on a timer** rather than tracked — re-applied for three times the check
interval, every check interval. That means they simply fade a few seconds after you drop below the
limit, and there is nothing to clean up on death, logout, or a config change.

- **Creative and spectator players are exempt.**
- The count covers your **whole inventory**, including armour and offhand slots.
- Turning on `weighBySize` changes what `maxCarried` is measured in, from bags to rows — so with the
  default of 3 you could carry one iron backpack, but not two.

---

## Accessory mod support

Curios and its Fabric equivalents assign items to slots through **item tags**, so Overhaul publishes
these through the generated data pack, each containing every registered backpack:

```
curios:back
accessories:back
trinkets:back
overhaul:backpacks
```

With such a mod installed a backpack drops into the back slot on its own. Without one the tags sit
unused and nothing depends on them. **No accessory mod is required, and none is compiled against.**

---

## Adding or changing a tier

Tier order is the order of the `tiers` map, and each entry names the tier it upgrades from plus the
material the smithing table asks for. So adding a tier is a config edit — give it a name, a row count
between 1 and 6, an `upgradeFrom` and an `upgradeMaterial`, and the smithing recipe is generated for
it. All it needs from outside the config is a texture.

Removing one is the same in reverse: delete it and re-point the next tier's `upgradeFrom`.

```json
"emerald_backpack": {
  "enabled": true,
  "rows": 6,
  "fireResistant": false,
  "upgradeFrom": "overhaul:diamond_backpack",
  "upgradeMaterial": "minecraft:emerald",
  "recipes": {}
}
```
