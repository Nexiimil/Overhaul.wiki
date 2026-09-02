# Architecture

How the mod is put together, and why.

---

## Layout

```
src/main/java/com/overhaul/
  core/            module lifecycle, config loading, the generated data pack
  module/tasty/    food, crops, meals
  module/backpack/ backpacks and the upgrade template
  module/magical/  anvil rules, the two enchantments, bookshelf storage
  module/mob/      teams, mob tuning, dispensers and villagers
  module/inventory/ quick-stacking, sorting, locked slots, the bin
  module/multiplayer/ chunk claims, team settings, chunk loaders
  mixin/           the vanilla hooks the modules and the core need
src/client/java/   client-only: the keybinds, the container buttons and the lock marks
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
| `AnvilMenuMixin` | `AnvilMenu` | Lift the cost cap, drop the prior-work penalty, add the enchantment surcharge, and the two added anvil jobs |
| `MobTargetMixin` | `Mob` | Refuse a teammate as a target |
| `MobGoalAccess` | `Mob` | Accessor for goal manipulation |
| `AbstractSkeletonMixin` | `AbstractSkeleton` | Bow range and arrow spread |
| `CreeperMixin` | `Creeper` | Hand the creeper an effect just before it detonates |
| `EndermanTakeBlockGoalMixin` | `EndermanTakeBlockGoal` | Widen what an enderman may carry |
| `EndermanShroudMixin` | `EnderMan` | Make Shrouded do what a carved pumpkin does |
| `ThrownExperienceBottleMixin` | `ThrownExperienceBottle` | Give every bottle the same known payout |
| `DispenserBlockMixin` | `DispenserBlock` | Feed before dispensing |
| `VillagerMixin` | `Villager` | Follow a held emerald, after the brain has decided |
| `EnchantingTableBlockMixin` | `EnchantingTableBlock` | Only count a stocked bookshelf |
| `EnchantmentMenuMixin` | `EnchantmentMenu` | Keep the lapis in the table when the screen closes |
| `EnvironmentAttributeSystemMixin` | `EnvironmentAttributeSystem` | Report a pinned or rotated moon phase in place of the real one |
| `BlockItemMixin` | `BlockItem` | Notice that a banner was actually planted |
| `ServerExplosionMixin` | `ServerExplosion` | Take claimed chunks out of an explosion's block list |
| `PistonStructureResolverMixin` | `PistonStructureResolver` | Refuse a push that straddles two different claims |
| `FireBlockMixin` | `FireBlock` | Keep fire from spreading to or burning claimed blocks |
| `ServerScoreboardMixin` | `ServerScoreboard` | Release a team's land when the team is deleted |
| `PackRepositoryMixin` | `PackRepository` | Insert the generated pack |

And `src/client/resources/overhaul.client.mixins.json`, which holds one accessor:

| Mixin | Target | Why |
| --- | --- | --- |
| `ContainerScreenAccess` | `AbstractContainerScreen` | Read where the screen put its panel and which slot is hovered, so widgets can be hung off its edge |

**Mixins run whether or not their module is on**, because they are woven into vanilla classes at load
time. Every entry point belonging to a module checks that module's enabled flag first, so a disabled
module really is inert rather than merely quiet.

Two of them belong to **no module and always apply**: the moon override and the pack repository both
serve the core. The moon drives vanilla mob equipment and spawning whatever Overhaul is doing, and
the generated pack is what carries every other module's recipes — neither has a module toggle to
check.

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

### Bulk item operations are decided on the server

Sorting, quick-stacking, locking a slot and binning something are all requested by the client and
worked out by the server, against its own record of what the player has open and where they are
standing. A client that reordered its own view would have to be trusted with the result, and
everyone else looking into the same chest would see the old arrangement until it resynced.

The one exception is which way the sort buttons are set, which is a **client** preference in
`inventory-client.json` and travels with each request — so a player's preferred ordering follows
them onto every server, and the server has to remember nothing per player.

### Locked slots and the bin are data attachments

Both are per-player state that the client has to draw, so both are Fabric data attachments synced to
their owner and no-one else. That is what lets the client show a lock mark or the binned item
without this module inventing a packet for it.

They differ in one deliberate way: locks are copied on death, and the bin's contents are not. A slot
that held one item through death would be a keep-inventory slot for whatever you cared about most.

### Crop drops are produced directly

Not through a loot table — that is what keeps `bonusDropsMax` a config option, since a loot table
would have to be regenerated and reloaded to change it. A pack that wants full control over drops can
still override the block the usual way.

---

See **[Building and Testing](Building-and-Testing)** for the null-analysis setup and the gametests.

### Claims are built on vanilla teams

A server that wants claims already has some notion of who is with whom — scoreboard teams, behind
name colours and friendly fire — and a second one would immediately disagree with the first. Using
the vanilla teams means there is exactly one answer to the question.

The costs are real and were accepted deliberately. Teams have **no owner**, so leadership had to be
recorded separately and named explicitly. And vanilla can delete a team out from under its claims,
so `ServerScoreboard.onTeamRemoved` is hooked to release the land rather than leave it locked to a
name that no longer refers to anything.

### Claims are one map on the level, not a flag per chunk

A claim has to be answerable for a chunk that is **not loaded**: to stop a second team taking it, to
list what a team holds, and to name the owner of the chunk you are walking towards. A chunk
attachment can only answer for chunks already in memory.

The cost is a hash lookup on every block break, which is the same order as the block lookup that
prompted it.

### Chunk loaders track loaders, not chunks

Two loaders a few blocks apart hold many of the same chunks. Counting chunks would release a shared
one the moment either loader came down, so the module keeps the list of **loaders** and recomputes
the union each time one appears or disappears — which happens twice in the life of a loader.

Placement and removal are hooked on the block's own callbacks rather than on player events, so
`/setblock`-ing one away releases its chunks too.

### Enchantments are data pack files, not registrations

Enchantments have been pure data since 1.21. Emitting them into the generated pack rather than
registering them in code is what lets the config switch one off, retune its weight and cost, or keep
it out of the enchanting table, with no support needed for any of that — and it means a pack author
can override either file the way they would override a vanilla enchantment.

Neither carries a vanilla `effects` block, because neither does anything vanilla can express. Both
are inert data whose behaviour lives in Java.
