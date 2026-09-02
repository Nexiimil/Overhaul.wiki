# Getting Started

## Requirements

| | |
| --- | --- |
| Minecraft | **26.2** (`~26.2`) |
| Mod loader | **Fabric Loader 0.19.0** or newer |
| Java | **25** or newer |
| Dependency | **Fabric API** (any version built for 26.2) |

Overhaul is `environment: "*"` — the same jar works on a client and on a dedicated server. It is
required on both: the server owns the config and the generated data pack, and the client needs it
for the backpack and inventory keybinds, the container buttons and the meal tooltips.

### Version numbers

Overhaul versions are **`<minecraft version>.<major>.<minor>`**, so `26.2.0.1` is the first minor
release for Minecraft 26.2. A build for a different Minecraft version keeps its own line —
`1.16.1.0.1` would be the same release on 1.16.1.

The Minecraft version a jar is for is therefore always the front of its own version number, which is
the whole reason for the scheme: you never have to check which build you downloaded.

## Installing

1. Install Fabric Loader for 26.2.
2. Drop **Fabric API** into `mods/`.
3. Drop **Overhaul** into `mods/`.
4. Launch once, then quit.

## First launch

On the first launch Overhaul writes its configuration to `config/overhaul/`:

```
config/overhaul/
  overhaul.json    which modules are enabled
  tasty.json       foods, crops, meals, flavour families
  backpack.json    tiers, sizes, upgrade ladder, overburdening
  magical.json     anvil rules and bookshelf behaviour
  mob.json         factions and per-mob tuning
  inventory.json   quick-stacking, sorting, locked slots, the bin
```

One more file, `inventory-client.json`, is written on the client the first time you change a sort
button. It is the only setting in the mod that is yours rather than the server's.

Nothing in the game changes until those files exist, which is why the first launch is worth doing
before you go looking for tomatoes. See **[Configuration](Configuration)** for what to do with them.

## Turning a module off

`config/overhaul/overhaul.json`:

```json
{
  "modules": {
    "tasty": true,
    "backpack": true,
    "magical": true,
    "mob": true,
    "inventory": true,
    "multiplayer": true
  },
  "rewriteConfigsOnLoad": true
}
```

Set one to `false` and that module registers nothing at all — no items, no recipes, no behaviour.
The mixin hooks that vanilla classes carry are woven in at load time regardless, but every one of
them checks whether its module is active before doing anything, so a disabled module really is
inert rather than merely quiet.

## Where the content shows up

| | |
| --- | --- |
| Foods, crops, meals | Creative tab: **Food and Drinks** |
| Backpacks, upgrade template | Creative tab: **Tools and Utilities** |
| Chunk loader | Creative tab: **Functional Blocks** |
| Backpack keybind | **B**, rebindable under a category named *Overhaul* |
| Quick-stack keybind | **V**, same category |
| Lock hovered slot keybind | **L**, same category |
| Sort, quick-stack and bin buttons | Beside any chest, barrel, shulker box, backpack or your own inventory |

## Playing with it

- **Tasty** — break grass until you find seeds, plant them, and put a bowl plus two things in a
  crafting grid. See **[Meals and Flavours](Meals-and-Flavours)**.
- **Backpack** — leather, string and a chest gets you the first bag. The tiers above it need an
  upgrade template out of a loot chest. See **[Backpack Module](Backpack-Module)**.
- **Magical** — repair something well-enchanted at an anvil that used to say *Too Expensive!*, and
  right-click books into a bookshelf. Then put a water bottle and lapis in that same anvil. See
  **[Magical Module](Magical-Module)**.
- **Mob** — go and get in a fight after dark. See **[Mob Module](Mob-Module)**.
- **Inventory** — stand near a chest that already holds cobblestone and press **V**. See
  **[Inventory Module](Inventory-Module)**.
- **Multiplayer** — `/overhaul claim team create <name>`, then plant a banner. See
  **[Multiplayer Module](Multiplayer-Module)**.
