# Compatibility

Overhaul is built to sit alongside other mods rather than assume it is the only one installed.

---

## Modded food

**It works without configuration.** Anything not named in `tasty.json`'s `ingredients` map falls back
to the conventional `c:foods/*` item tags, so a modded steak lands in the Meat family and a modded
berry in the Fruit family on its own — with the right quality, and therefore the right eligibility
for a cooked-only meal like a stew.

The tags Overhaul reads are listed on
**[Meals and Flavours § Modded food](Meals-and-Flavours#modded-food-works-without-configuration)**.

If a mod's food is not tagged, or you want it in a different family, name it explicitly:

```json
"ingredients": {
  "somemod:spicy_jerky": { "family": "spice", "quality": "cooked" }
}
```

Explicit entries always win over tags.

Meals will also happily take modded food as an ingredient — anything with a `FOOD` component
qualifies, whether or not Overhaul knows what family it belongs to.

## Accessory mods (Curios, Accessories, Trinkets)

Curios and its Fabric equivalents assign items to slots through **item tags**, so Overhaul publishes
`curios:back`, `accessories:back` and `trinkets:back` through its generated data pack, each containing
every registered backpack.

With such a mod installed a backpack drops into the back slot on its own. Without one the tag files
sit unused and nothing depends on them.

**No accessory mod is required, and none is compiled against.** There is no soft dependency to
resolve and no reflection to fail.

Overhaul also publishes `overhaul:backpacks` for anything else that wants to match them.

## Resource packs

Everything Overhaul adds is a normal item with a normal model, so a resource pack can retexture any
of it the usual way. Backpacks reuse the **vanilla chest screens** — one to six rows map exactly onto
`generic_9x1` through `generic_9x6` — so there is no custom GUI to break when a screen texture
changes.

The art shipped in the jar is generated placeholder pixel art: readable at inventory size, consistent
across the set, and easy to replace by dropping real PNGs over the output.

## Data packs

The config-generated pack is fixed at the **top** of the pack stack, but a **world data pack can still
override any individual recipe** by declaring the same id — normal pack precedence, unchanged.

Recipe ids follow `overhaul:<config key>_<recipe key>`, so the `"from_milk"` entry under `cheese`
becomes `overhaul:cheese_from_milk`.

## Other recipe types

The config's `type` field is passed through to the game, so a recipe type added by another mod can be
used in `tasty.json` or `backpack.json` without Overhaul knowing anything about it: fill in whichever
of `pattern`, `key` and `ingredients` that type expects, and it is emitted as-is for the game's own
serialiser to validate.

## Other mods that change the same vanilla behaviour

Overhaul touches vanilla through mixins in a small number of places. Another mod changing the same
thing may conflict:

| Overhaul changes | Where |
| --- | --- |
| Anvil cost cap and prior-work penalty | `AnvilMenu` |
| Mob targeting | `Mob` |
| Skeleton bow range and arrow spread | `AbstractSkeleton` |
| Creeper explosion | `Creeper` |
| Enderman block picking | `EndermanTakeBlockGoal` |
| Enchanting table power from bookshelves | `EnchantingTableBlock` |
| Pack repository sources | `PackRepository` |

Each of those hooks checks whether its module is enabled before doing anything, so **turning the
relevant module off in `overhaul.json` is a complete fix** for any conflict — the mixin is still
woven in, but it returns immediately.

## Servers

The mod is `environment: "*"` and is required on **both** sides. The server owns the config and the
generated data pack; the client needs it for the backpack keybind and the meal tooltips.

Config lives server-side in `config/overhaul/` — a client joining a server uses the server's values
for anything the server decides, and its own only for the keybind.
