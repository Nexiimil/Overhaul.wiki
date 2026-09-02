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
| Keeping the lapis in the enchanting table | `EnchantmentMenu` |
| Container screen panel position and hovered slot (read-only accessor) | `AbstractContainerScreen` |
| The reported moon phase | `EnvironmentAttributeSystem` |
| Pack repository sources | `PackRepository` |

Most of those hooks check whether their module is enabled before doing anything, so **turning the
relevant module off in `overhaul.json` is a complete fix** for a conflict there — the mixin is still
woven in, but it returns immediately.

The last two belong to no module and **always apply**. The moon override reports whatever
`overhaul:fixed_moon_phase` and `overhaul:moon_phase_offset` say, and with both at their defaults
that is the phase vanilla would have reported anyway; the pack repository insert is what mounts the
generated pack, which every other module's recipes ride on. Neither has a module toggle to turn off.

The `AbstractContainerScreen` entry is an **accessor**, not an injection: it exposes fields vanilla
already declares for its own subclasses, and changes nothing about how a screen draws or behaves.

## Other inventory and sorting mods

The inventory module claims **no mouse buttons**. Sorting and quick-stacking are buttons and a key,
and the slot lock is a key over a hovered slot, so nothing here overloads a click another mod may
already have taken. If a key does collide, all three are rebindable under the *Overhaul* category.

Its buttons are drawn beside the vanilla container screens only. A mod that replaces those screens
outright will not get them, and the keys will still work.

Turning `buttons.enabled` off in `inventory.json` leaves the keys working with no widgets drawn,
which is the smallest change that resolves a visual clash.

## Servers

The mod is `environment: "*"` and is required on **both** sides. The server owns the config and the
generated data pack; the client needs it for the keybinds, the container buttons and the meal
tooltips.

Config lives server-side in `config/overhaul/` — a client joining a server uses the server's values
for anything the server decides. The one exception is `inventory-client.json`, which holds which way
that player's sort buttons are set and stays with the client.

## Other claim and protection mods

Overhaul's claims are ordinary listeners on the Fabric block-break, block-use and entity-interact
events, plus one mixin that filters an explosion's block list. They stack with another protection
mod rather than fighting it: whichever says no first wins.

If you already run a claim system, turn `claims.enabled` off in `multiplayer.json` and keep the
chunk loaders, or switch the whole `multiplayer` module off.

Two things worth knowing either way:

- **Vein mining fires the same events a normal break does**, once per block, so another mod's
  protection applies to every block in a vein rather than only the one that was clicked.
- **Claims use vanilla scoreboard teams.** Anything else that reads `/team` sees the same teams, and
  anything that *writes* them — including another mod deleting one — releases the land, because
  deletion is hooked at the scoreboard rather than at the command.
