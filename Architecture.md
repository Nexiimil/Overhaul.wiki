# Architecture

How the mod is put together, and why.

---

## Layout

```
src/main/java/com/overhaul/
  core/            module lifecycle, config loading, the generated data pack
  module/tasty/    food, crops, meals
  module/backpack/ backpacks and the upgrade template
  module/magical/  anvil rules and bookshelf storage
  module/mob/      teams and mob tuning
  mixin/           the vanilla hooks each module needs
src/client/java/   client-only: the backpack keybind
src/gametest/java/ the client gametest mod
tools/             asset and texture generators
```

## The module lifecycle

Every module implements `OverhaulModule` and is driven through the same fixed sequence by
`ModuleManager`:

| Phase | What happens |
| --- | --- |
| `loadConfig()` | Read the module's JSON, fill in defaults, write it back. **Runs for every module**, enabled or not |
| `registerContent()` | Register items and blocks. Enabled modules only |
| `registerBehaviour()` | Register events, ticks, loot modifications. Enabled modules only |
| `registerClient()` | Client-side setup. Enabled modules only |
| `buildRecipes(pack)` | Contribute to the generated data pack. Enabled modules only |

Registration order is fixed by insertion order so ids stay stable across launches, and **nothing
depends on another module being present**, so disabling one never breaks another.

Config is loaded for disabled modules too — that is what makes a fresh install produce a complete,
self-documenting toggle list in `overhaul.json` rather than only listing modules that happened to run.

## Config

`ConfigManager` reads and writes the JSON tree under `config/overhaul/` with Gson.

The important property: **missing fields keep the value they were initialised with in the POJO.** A
config class is a plain Java object with field initialisers, so adding a new option is always
backwards compatible — an old file simply does not mention it, and the default stands. Files are
rewritten after load (unless `rewriteConfigsOnLoad` is off) so new options show up on disk
immediately.

Defaults live in a separate `*Defaults` class per module and are applied with `putIfAbsent`, so a user
who deletes an entry does not have it silently restored — only genuinely new keys are filled in.

## The generated data pack

Each enabled module hands its recipes and data files to a `DataPackBuilder`. The result is a
`RuntimeDataPack`, served **straight out of memory**, marked required and fixed at the **top** of the
pack stack.

The point of generating a data pack rather than parsing recipes directly is that everything emitted
is a **plain vanilla recipe**. A user who changes a `type` from `crafting_shaped` to `smelting` gets a
real smelting recipe with no special support needed, and anything vanilla can express stays
expressible. See **[Configuration § The recipe format](Configuration#the-recipe-format)**.

The same mechanism carries item tags and, for the client, a texture override — which is how the empty
bookshelf texture only applies while that feature is switched on, instead of shipping in the jar and
applying unconditionally.

## Mixins

`src/main/resources/overhaul.mixins.json`:

| Mixin | Target | Why |
| --- | --- | --- |
| `AnvilMenuMixin` | `AnvilMenu` | Lift the cost cap, drop the prior-work penalty, add the enchantment surcharge |
| `MobTargetMixin` | `Mob` | Refuse a teammate as a target |
| `MobGoalAccess` | `Mob` | Accessor for goal manipulation |
| `AbstractSkeletonMixin` | `AbstractSkeleton` | Bow range and arrow spread |
| `CreeperMixin` | `Creeper` | Hand the creeper an effect just before it detonates |
| `EndermanTakeBlockGoalMixin` | `EndermanTakeBlockGoal` | Widen what an enderman may carry |
| `EnchantingTableBlockMixin` | `EnchantingTableBlock` | Only count a stocked bookshelf |
| `PackRepositoryMixin` | `PackRepository` | Insert the generated pack |

**Mixins run whether or not their module is on**, because they are woven into vanilla classes at load
time. Every entry point they call checks the module's enabled flag first, so a disabled module really
is inert rather than merely quiet.

## Some decisions worth explaining

### Meals are vanilla food

A finished meal carries its nutrition, saturation and effects as vanilla `FOOD` and `CONSUMABLE`
components. Eating one runs entirely through vanilla code, and anything else that reads those
components sees a normal food item. The only Overhaul component on a meal is its ingredient list, and
that exists purely for the tooltip.

### Backpacks reuse vanilla chest screens

One to six rows map exactly onto `generic_9x1` through `generic_9x6`. There is no custom GUI, which
is why `rows` is capped at 6 — and why a resource pack that changes chest screens does not break
anything here.

### Upgrading is a smithing transform

A smithing transform makes the result inherit the base's data components, **including its contents**.
Upgrading a full backpack therefore keeps everything in it without a single line of code to move
items.

### Bookshelf contents are a chunk attachment

Vanilla's bookshelf is a plain `Block`. The only way to give it a block entity is to make every block
in the game an `EntityBlock` and then unpick the consequences — far too large a blast radius for
storing six item stacks. Contents live in a chunk data attachment instead.

The trade-off is that stored books are not visible on the shelf.

### Overburdening is topped up, not tracked

The effects are re-applied on a timer for three times the check interval. That means they fade a few
seconds after you drop below the limit, and there is nothing to clean up on death, logout, or a config
change. Running on a timer rather than every tick also keeps the inventory scan off the hot path.

### Zombie speed is seeded from the mob's UUID

Rolling a speed at random each time a chunk loads would mean a zombie changed pace every time it left
render distance. Seeding from its own id fixes it for the mob's life without storing anything.

### Crop drops are produced directly

Not through a loot table — that is what keeps `bonusDropsMax` a config option, since a loot table
would have to be regenerated and reloaded to change it. A pack that wants full control over drops can
still override the block the usual way.

---

See **[Building and Testing](Building-and-Testing)** for the null-analysis setup and the gametests.
