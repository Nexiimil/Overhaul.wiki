# FAQ

### Do I need all four modules?

No. Each one is independent and can be turned off in `config/overhaul/overhaul.json`. A disabled
module registers nothing — no items, no recipes, no behaviour.

### Do I need this on the server, the client, or both?

**Both.** The server owns the config and the generated data pack; the client needs it for the backpack
keybind and the meal tooltips.

### I edited a config file and nothing changed.

Config is read **at startup only**. `/reload` will not pick it up — restart the game or the server.

### My config file keeps getting reformatted and my comments disappear.

That is `rewriteConfigsOnLoad`, which is on by default so that options added by a mod update show up
on disk. Set it to `false` in `overhaul.json` to hand-edit and keep your own formatting — the trade is
that new options will not appear until you delete the file and let it regenerate.

### Why does eating a tomato not give me an effect?

Because effects only ever come from **meals**. Eating plain food just feeds you, which is what makes
cooking worth the trouble rather than an optional flourish. Put the tomato in a bowl with something
else. See **[Meals and Flavours](Meals-and-Flavours)**.

### Why is my stew being rejected?

A stew takes **cooked-only** ingredients — an ingredient qualifies if its quality is `cooked` or
`golden`. Raw beef will not go in; cooked beef will. Same for skewers.

### Why did five steaks make a worse meal than five different things?

Diminishing repeats. Each repeat of the same ingredient contributes half of the one before it, so a
meal of five identical ingredients is worth roughly two of them. Four *distinct* ingredients also
earns the variety bonus: one extra amplifier level on everything the meal grants.

### Where do I find the backpack upgrade template?

Loot chests — 20% in each of 13 tables, including dungeons, mineshafts, strongholds, desert pyramids,
jungle temples, bastions and two village chests. Once you have one you can duplicate it with 4 leather
and 2 string, so the gate is "find one", not "find five". Full list on
**[Backpack Module](Backpack-Module)**.

### Will upgrading a backpack spill its contents?

No. Each tier is a **smithing transform**, and a smithing transform makes the result inherit the base
item's data components, contents included.

### Why am I slow with lots of backpacks?

That is overburdening: more than three *loaded* backpacks gives you Slowness and Mining Fatigue, each
extra bag adding a level up to III. Without it there is no reason not to carry a bag per loot type,
which makes the whole upgrade ladder pointless. Empty bags do not count, and creative and spectator
players are exempt.

Turn it off with `overburden.enabled: false` in `backpack.json`, or just raise `maxCarried`.

### Can a backpack go inside a backpack?

Not by default — `allowNesting` is `false`, because nesting makes it very easy to lose track of where
something is. Set it to `true` if you want it.

### I put books in a bookshelf and it still looks empty.

It will. Contents are stored as a chunk data attachment rather than a block entity, and the shelf
renders empty whether it holds one book or six. The books are there — right-click it empty-handed to
take one back out.

### Why don't my bookshelves power my enchanting table any more?

Because they are empty. Shelves now start empty and need at least one book in them
(`booksForEnchantingPower`) before they count. Reaching level 30 means actually stocking the library.

### Do my old bookshelves lose their books?

Vanilla bookshelves never held books, so there is nothing to lose. Existing shelves simply start empty
and will accept books from now on.

### Can I still get "Too Expensive!"?

Not by default. Both the 40-level wall and the doubling prior-work penalty are removed. In their place
a repair costs one extra unit of material per level of enchantment on the item, capped at 32. If you
do not have enough material, the anvil shows nothing rather than a cheap repair.

### Why do skeletons feel so much worse?

They open fire from **26 blocks** instead of 15, and their arrows are far more accurate. In exchange
they have 13 HP instead of 20 and move slower. Close the distance.

### Why won't the mobs fight each other any more?

That is the teams system, and it is the change the module is really about. A vanilla horde defuses
itself the moment a skeleton clips a creeper. Turn it off with `teams.enabled: false` in `mob.json`,
or allow `friendlyFire` while keeping the targeting rule.

### A modded mob is fighting everything. Can I put it in a faction?

Yes — `teams.members` is a plain list of entity ids per team. Add it to whichever faction fits.

### Does modded food work in meals?

Yes, without configuration. Anything not named in `ingredients` falls back to the conventional
`c:foods/*` tags, so a modded steak lands in Meat and a modded berry in Fruit on its own. Name it in
`ingredients` if you want to override that. See **[Compatibility](Compatibility)**.

### Can I add my own food / crop / backpack tier / faction?

Yes. The `foods`, `crops`, `meals`, `tiers` and `teams.members` maps register whatever is in them, so
adding an entry works as well as editing one. The only thing a new item needs from outside the config
is a texture.

### Another mod conflicts with Overhaul's changes to X.

Turn off the module that owns it in `overhaul.json`. Every mixin hook checks its module's enabled flag
before doing anything, so a disabled module is genuinely inert. The mapping of mixin to module is on
**[Compatibility](Compatibility#other-mods-that-change-the-same-vanilla-behaviour)**.

### The textures look like placeholders.

They are. The shipped art is generated placeholder pixel art — readable at inventory size and
consistent across the set. Dropping real PNGs over it in a resource pack is expected.
