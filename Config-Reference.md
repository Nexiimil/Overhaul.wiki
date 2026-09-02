# Config Reference

Every option in every file, with its default. For how the config system works and what a recipe
object looks like, see **[Configuration](Configuration)**.

All files live in `config/overhaul/` and are read **at startup only**.

Any key you leave out keeps its default, so a config file only ever needs to contain the things you
actually changed — though with `rewriteConfigsOnLoad` on, Overhaul will fill the rest back in.

---

## `overhaul.json`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `modules` | map of string → boolean | all `true` | Which modules are enabled: `tasty`, `backpack`, `magical`, `mob`, `inventory`, `multiplayer` |
| `rewriteConfigsOnLoad` | boolean | `true` | Rewrite every config file after loading, filling in options added by a mod update |

---

## `tasty.json`

### `foods` — map of item path → entry

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Register this item at all |
| `edible` | boolean | `true` | `false` makes it a plain crafting ingredient, like flour |
| `nutrition` | int | `2` | Hunger restored |
| `saturationModifier` | float | `0.3` | Vanilla saturation modifier; absolute saturation is `nutrition × this × 2` |
| `alwaysEdible` | boolean | `false` | Edible on a full hunger bar |
| `eatSeconds` | float | `1.6` | How long eating takes |
| `drink` | boolean | `false` | Use the drinking animation and sound instead |
| `stackSize` | int | `64` | Max stack |
| `usingConvertsTo` | string | `""` | Item left behind after eating, e.g. `minecraft:bowl` |
| `effects` | list of effect | `[]` | Effects applied when this item is eaten **on its own** |
| `recipes` | map of name → recipe | `{}` | Recipes producing this item |

### `vanillaFoods` — map of item id → entry

The same entry shape as `foods`, applied to items that already exist. Setting `edible` to `false`
takes food away from an item instead of giving it. Works on any registered item.

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `minecraft:glistering_melon_slice` | entry | nutrition `4`, saturation modifier `1.2` | Makes glistering melon edible |

### `crops` — map of crop name → entry

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Register the crop block and its seed |
| `produce` | string | `""` | Item path of the produce dropped at full growth |
| `bonusDropsMax` | int | `2` | Extra produce dropped at full growth, on top of the guaranteed one |
| `seedRecipes` | map of name → recipe | `{}` | Recipes producing the seed item |

### `meals` — map of meal name → entry

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Register this meal |
| `base` | string | `minecraft:bowl` | Container item, always consumed when crafting |
| `minIngredients` | int | `2` | Fewest ingredients accepted |
| `maxIngredients` | int | `4` | Most ingredients accepted |
| `requiresCookedIngredients` | boolean | `false` | Only **cooked** or **golden** quality ingredients count |
| `baseCountsAsIngredient` | boolean | `false` | The base also contributes its own flavour |
| `allowedIngredients` | list of string | `[]` | Restricts what may go in. Item ids, or tags with a leading `#`. Empty means anything |
| `nutritionPerIngredient` | int | `1` | Flat nutrition added per ingredient |
| `ingredientNutritionScale` | float | `0.5` | Fraction of each ingredient's own nutrition that carries into the meal |
| `saturationBonus` | float | `1.0` | Flat saturation added on top |
| `effectDurationScale` | float | `1.0` | Multiplies the duration of every effect contributed |
| `convertsTo` | string | `minecraft:bowl` | Item returned **after eating**. Empty for none |
| `eatSeconds` | float | `1.6` | How long eating takes |
| `stackSize` | int | `16` | Max stack |

### `flavours` — map of family name → entry

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `effect` | string | `minecraft:speed` | The family's signature effect |
| `baseDuration` | int | `300` | Duration in ticks at **raw** quality |
| `amplifier` | int | `0` | Base amplifier level |

### `ingredients` and `flavourTags` — map of item id (or tag) → flavouring

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `family` | string | `""` | Which family this belongs to |
| `quality` | string | `raw` | One of `raw`, `cooked`, `golden` |

`ingredients` is checked first; `flavourTags` is the fallback for anything not named there.

### `quality`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `raw` | float | `1.0` | Duration multiplier for raw ingredients |
| `cooked` | float | `2.0` | Duration multiplier for cooked ingredients |
| `golden` | float | `3.0` | Duration multiplier for golden ingredients |
| `goldenAmplifierBonus` | int | `1` | Extra amplifier levels a golden ingredient grants |

### `ingredientEffects` — map of item id → list of effect

Explicit per-item effects that **bypass the family rules entirely**. Anything listed here wins over
its family. Reserved for ingredients whose behaviour is the point.

### `mealTuning`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `maxNutrition` | int | `20` | Cap on a meal's nutrition |
| `maxSaturation` | float | `20.0` | Cap on a meal's saturation |
| `diminishingRepeats` | float | `0.5` | Each repeat of an ingredient contributes this fraction of the previous one |
| `maxEffectDuration` | int | `6000` | Longest any single meal effect may last, in ticks |
| `varietyBonusThreshold` | int | `4` | Distinct ingredients needed for the extra amplifier level |
| `varietyBonusEnabled` | boolean | `true` | Turn the variety bonus off |
| `showTooltip` | boolean | `true` | Show the ingredient list and resulting effects on the meal tooltip |

### The effect object

Used by `foods[].effects` and `ingredientEffects`.

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `effect` | string | `minecraft:speed` | Effect id |
| `duration` | int | `200` | Ticks |
| `amplifier` | int | `0` | Level, zero-indexed — `0` is level I |
| `chance` | float | `1.0` | Probability it applies |

---

## `backpack.json`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `allowNesting` | boolean | `false` | Whether a backpack may hold another backpack |
| `openWithKeybind` | boolean | `true` | Honour the **B** keybind |

### `tiers` — map of item path → entry

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Register this tier |
| `rows` | int | `1` | Rows of nine slots. **Must be 1–6** — backpacks reuse the vanilla chest screens |
| `fireResistant` | boolean | `false` | Survives lava and fire |
| `upgradeFrom` | string | `""` | Item id of the tier this upgrades from. Empty means crafted from scratch |
| `upgradeMaterial` | string | `""` | Item the smithing table consumes to perform the upgrade |
| `recipes` | map of name → recipe | `{}` | Direct crafting recipes, usually only for the base tier |

Tier order is the order of the map.

### `upgradeTemplate`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Register the template. Disabling it also disables every smithing upgrade |
| `lootTables` | list of string | 13 tables | Loot tables the template can appear in |
| `lootChance` | float | `0.2` | Chance for it to appear in each of those chests |
| `recipes` | map of name → recipe | duplicate + reverse | Recipes involving the template |

### `overburden`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Turn overburdening off |
| `maxCarried` | int | `3` | Bags carried before it starts to weigh on you |
| `weighBySize` | boolean | `false` | Count rows rather than bags, so a netherite bag weighs six |
| `ignoreEmpty` | boolean | `true` | Empty bags do not count |
| `amplifierPerExtra` | int | `1` | Levels added per bag past the limit |
| `maxAmplifier` | int | `3` | Ceiling on that escalation |
| `showParticles` | boolean | `false` | Effect particles |
| `checkIntervalTicks` | int | `20` | How often the check runs; effects are refreshed for three times this long |
| `effects` | list of burden effect | Slowness, Mining Fatigue | What being overburdened does |

A burden effect is `{ "effect": "minecraft:slowness", "amplifier": 0 }`. There is no duration on
purpose — it is topped up while you are over the limit and fades once you are not.

---

## `magical.json`

### `anvil`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `removeTooExpensiveCap` | boolean | `true` | Removes the *"Too Expensive!"* wall at 40 levels |
| `removePriorWorkPenalty` | boolean | `true` | Removes the doubling prior-work penalty |
| `materialPerEnchantmentLevel` | float | `1.0` | Extra repair material demanded per level of enchantment. `0` disables the surcharge |
| `countEnchantmentsNotLevels` | boolean | `false` | Count each enchantment once instead of once per level |
| `maxExtraMaterial` | int | `32` | Upper bound on the surcharge |

### `enchantments.shrouded` and `enchantments.veinMine`

Both are written out as **data pack enchantment files** built from these numbers, so switching one
off removes its file rather than leaving a disabled enchantment in the registry.

| Key | Type | Shrouded | Vein Mine | Meaning |
| --- | --- | --- | --- | --- |
| `enabled` | boolean | `true` | `true` | Emit the enchantment at all |
| `maxLevel` | int | `1` | `1` | Highest level |
| `weight` | int | `4` | `2` | How often it comes up relative to others. Vanilla runs 1 to 10 |
| `anvilCost` | int | `4` | `8` | Levels added to an anvil job carrying it |
| `minCost` | int | `10` | `20` | Lowest enchanting power it can appear at |
| `maxCost` | int | `40` | `55` | Highest enchanting power it can appear at |
| `costPerLevelAboveFirst` | int | `0` | `0` | Widens that range per level |
| `inEnchantingTable` | boolean | `true` | `true` | Offered by an enchanting table |
| `tradeable` | boolean | `true` | `true` | Villagers may sell it as a book |
| `inLoot` | boolean | `true` | `true` | Appears on randomly enchanted loot |

Shrouded only:

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `calmsProvokedEndermen` | boolean | `false` | An enderman that has already been hit also loses interest |

Vein Mine only:

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `maxBlocks` | int | `32` | Blocks per break, **counting the one you broke** |
| `extraBlocksPerLevel` | int | `16` | Added per level above the first, for packs that raise `maxLevel` |
| `supportedItems` | string | `#minecraft:enchantable/mining` | Which items may carry it |
| `requiresCorrectTool` | boolean | `true` | Require the tool that actually gets drops from the block |
| `includeDiagonals` | boolean | `true` | Count blocks touching at a corner, not just face to face |
| `axeIncludesLeaves` | boolean | `true` | Felling a log takes that wood's leaves with it |
| `blocked` | list of string | `[]` | Block ids never vein mined |

### `xpBottles`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Water bottle + lapis makes a bottle o' enchanting at an anvil |
| `experiencePerBottle` | int | `10` | What a bottle is worth, both to make and when thrown |
| `fixThrownBottleValue` | boolean | `true` | Apply that value to **every** experience bottle, not just made ones. Off leaves vanilla's random 3–11, and the price stops matching |
| `surchargePercent` | float | `10.0` | Charged on top of the bottle's value |
| `lapisPerBottle` | int | `1` | Lapis consumed per bottle |

### `bookSplitting`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Enchanted book + plain book lifts the first enchantment onto the blank one |
| `levelCost` | int | `3` | Levels charged per split |
| `minEnchantments` | int | `2` | Books with fewer enchantments than this are left alone |

### `enchanting`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `keepLapis` | boolean | `true` | Leave the lapis in the enchanting table when the screen closes. The item being enchanted still comes back |

### `bookshelves`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Turn the bookshelf changes off |
| `slots` | int | `6` | How many books one shelf holds |
| `useEmptyTexture` | boolean | `true` | Serve an empty bookshelf texture in place of vanilla's |
| `dropsSelf` | boolean | `true` | Drop the bookshelf itself instead of three books |
| `craftWithoutBooks` | boolean | `true` | Remove books from the bookshelf crafting recipe |
| `booksForEnchantingPower` | int | `1` | Books a shelf needs before it powers an enchanting table |
| `acceptedItems` | list of string | 6 book items | Item ids a shelf will accept |
| `acceptedTag` | string | `minecraft:bookshelf_books` | Also accepts anything in this item tag. No leading `#` |

---

## `mob.json`

### `teams`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Turn teams off |
| `friendlyFire` | boolean | `false` | Whether a stray arrow or explosion from a teammate still hurts |
| `preventTargeting` | boolean | `true` | Teams also refuse to target each other |
| `members` | map of team → list of entity ids | 4 teams | Faction membership |

### `hordes`

A faction that comes looking for a player on a bad night. Requires `teams.enabled`. See
**[Mob Module § Hordes](Mob-Module#hordes)** for how the trigger and assembly work.

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Turn hordes off |
| `requiresNight` | boolean | `true` | Only form after dark. Dimensions with no day cycle always count as dark |
| `minLocalDifficulty` | float | `2.5` | Local difficulty a chunk must reach. Ceilings are 1.5 Easy, 4.0 Normal, 6.75 Hard |
| `teamsByDimension` | map of dimension id → team | overworld, nether, ender | Which faction forms a horde in which dimension. A dimension with no entry never forms one |
| `minSize` | int | `4` | Smallest horde |
| `maxSize` | int | `12` | Largest horde |
| `sizePerDifficulty` | float | `1.5` | Extra members per point of local difficulty above the threshold |
| `recruitRadius` | int | `40` | How far out existing teammates are gathered from |
| `spawnRadiusMin` | int | `12` | Nearest a spawned member may appear |
| `spawnRadiusMax` | int | `28` | Furthest a spawned member may appear |
| `requireDarkSpawn` | boolean | `true` | Only spawn where a hostile mob could normally stand in the dark |
| `checkIntervalTicks` | int | `200` | How often a player is considered for a horde |
| `chancePerCheck` | float | `0.05` | Chance a qualifying player actually gets one on a given check |
| `cooldownTicks` | int | `24000` | Quiet spell after a horde ends, per player |
| `leashRadius` | double | `96.0` | How far a horde will follow before losing interest |
| `despawnGraceTicks` | int | `600` | How long every member must be beyond that radius for it to break up |
| `announce` | boolean | `true` | A sound and an action-bar message when one forms |
| `bossBar` | boolean | `true` | A bar tracking how many of the horde are left |

### `zombies`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | |
| `minSpeedMultiplier` | float | `0.75` | Slowest a zombie can roll |
| `maxSpeedMultiplier` | float | `1.35` | Fastest a zombie can roll |
| `callForHelpChance` | float | `0.12` | Chance per hit that a wounded zombie calls one of its own |
| `maxHelpers` | int | `2` | How many any one zombie may summon |
| `helpCooldownTicks` | int | `300` | Minimum gap between calls, per zombie |
| `helpSearchRadius` | int | `6` | How far away a helper may surface |
| `riseAsSkeletonChance` | float | `0.15` | Chance a zombie's corpse gets back up as a skeleton |

### `skeletons`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | |
| `healthMultiplier` | float | `0.65` | Relative to vanilla |
| `speedMultiplier` | float | `0.85` | Relative to vanilla |
| `followRangeMultiplier` | float | `1.75` | Relative to vanilla |
| `bowRange` | float | `26.0` | Blocks at which it opens fire. Vanilla is 15 |
| `inaccuracyMultiplier` | float | `0.35` | Arrow spread, relative to vanilla |

### `creepers`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | |
| `lingeringChance` | float | `0.6` | Chance the explosion leaves a lingering cloud behind |
| `durationTicks` | int | `300` | Effect duration; doubled for a charged creeper |
| `maxAmplifier` | int | `1` | Strongest the effect may roll |
| `effectPool` | list of string | 12 effects | Effects a creeper may be carrying |

### `endermen`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | |
| `carryAnySolidBlock` | boolean | `true` | Anything that renders as a full solid block |
| `carryPartialBlocks` | boolean | `false` | Stairs, slabs, glass, walls and fences |
| `blocked` | list of string | 11 blocks | Never picked up |

### `spiders`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | |
| `webOnHurtChance` | float | `0.2` | Chance per hit, below half health, of leaving a cobweb |

### `fleeing`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | |
| `healthFraction` | float | `0.5` | Below this fraction of max health a mob tries to run |
| `speedMultiplier` | float | `1.3` | How much faster it runs than it walks |
| `durationTicks` | int | `120` | How long it keeps running before considering a fight again |
| `hostilesFlee` | boolean | `true` | |
| `passivesFlee` | boolean | `true` | |
| `excluded` | list of string | 8 mobs | Mobs that never flee |

### `dispensers`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `feedAnimals` | boolean | `true` | A dispenser holding food feeds an animal in front of it |
| `feedRange` | int | `1` | How many blocks out in front the dispenser reaches |

### `villagers`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `leadWithEmeralds` | boolean | `true` | Villagers walk towards a player holding one of `leadItems` |
| `leadItems` | list of string | emerald, emerald block | Items a villager will follow |
| `leadRange` | double | `10.0` | How far away one notices, in blocks |
| `leadSpeed` | float | `0.6` | Walk speed while following, relative to their usual pace |
| `leadStopDistance` | double | `2.5` | How close they get before they stop walking |
| `leadBabies` | boolean | `true` | Baby villagers follow too |
| `expandedTrades` | boolean | `true` | Add `addedTrades` to the vanilla pools |
| `addedTrades` | map of key → trade | 18 entries | The trades themselves |

`addedTrades` is keyed exactly the way the game names a trade — `<profession>/<level>/<name>`, such
as `farmer/1/tomato_emerald`. Adding a key adds a trade. A trade naming an item that is not
registered is skipped when the pack is built, so entries for a disabled module cost nothing.

#### A trade entry

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Turn one trade off |
| `wants` | string | `minecraft:emerald` | What the player hands over |
| `wantsCount` | int | `1` | How many |
| `alsoWants` | string | `""` | A second input, for trades that take two things. Empty for none |
| `alsoWantsCount` | int | `1` | How many |
| `gives` | string | `""` | What the villager hands back |
| `givesCount` | int | `1` | How many |
| `maxUses` | int | `12` | Uses before the trade locks until the villager restocks |
| `villagerExperience` | int | `10` | Experience the villager earns per trade, which is how it levels up |
| `reputationDiscount` | float | `0.05` | How much the price moves with reputation in that village |

---

## `inventory.json`

See **[Inventory Module](Inventory-Module)** for what each of these does in play.

Entries in `containers` and `neverStack` are block or item ids, or a tag written with a leading
`#` — the same shorthand the tasty module's ingredient lists use. An id naming a mod that is not
installed simply never matches.

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `quickStackEnabled` | boolean | `true` | Turn quick-stacking off |
| `sortEnabled` | boolean | `true` | Turn sorting off |
| `lockSlotsEnabled` | boolean | `true` | Whether a key can mark one of your slots to be left out of sorts and quick-stacks |
| `trashEnabled` | boolean | `true` | Whether the bin appears |
| `openShulkerBoxes` | boolean | `true` | Whether right-clicking a held shulker box opens it |
| `radius` | double | `5.0` | How far a container can be and still be quick-stacked into. Capped at 32 |
| `containers` | list of string | chest, trapped chest, barrel, `#minecraft:shulker_boxes` | What counts as a quick-stack target. An allowlist, so fuel is not scattered across every furnace in the room |
| `matchComponents` | boolean | `false` | Require an exact component match, so an enchanted sword only joins identically enchanted ones |
| `neverStack` | list of string | `[]` | Items a quick-stack always leaves where they are. Backpacks are excluded whatever this says |
| `cooldownTicks` | int | `10` | Minimum ticks between one player's quick-stacks |

### `buttons`

Sent to the client on join, so a server with the module off produces no buttons at all rather than
buttons that quietly do nothing.

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Draw the buttons at all. The keys still work without them |
| `inPlayerInventory` | boolean | `true` | Also draw them on the player's own inventory screen, next to the recipe book |

---

## `inventory-client.json`

The one file in the mod that is **client-side**. It holds which way the sort buttons are currently
set and is written by clicking them in game — so your preferred ordering follows you onto every
server rather than being reset by each one.

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `mode` | string | `ALPHABETICAL` | `ALPHABETICAL` or `BY_MOD` |
| `order` | string | `HORIZONTAL` | `HORIZONTAL` (fill row by row) or `VERTICAL` (column by column) |

A name that is not one of the two listed values falls back to the default rather than failing to
load.

---

## `multiplayer.json`

See **[Multiplayer Module](Multiplayer-Module)** for what each of these does in play.

Almost nothing about a claim is in this file. Who owns a chunk, who leads a team and what that team
allows all live **in the world** and are set in game with `/overhaul claim`. What is here is the
shape of the system around it.

### `claims`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Turn claims off entirely |
| `claimWithBanner` | boolean | `true` | Planting a banner claims the chunk it stands in |
| `maxChunksPerTeam` | int | `0` | Most chunks one team may hold **per dimension**. `0` for no limit |
| `bypassPermission` | string | `gamemasters` | Who ignores claims: `none`, `moderators`, `gamemasters`, `admins`, `owners` |
| `creativeBypasses` | boolean | `true` | Creative mode ignores claims |
| `protectFromExplosions` | boolean | `true` | Explosions take no blocks from a claimed chunk |
| `protectEntities` | boolean | `true` | Item frames, armour stands, paintings and minecarts follow the claim's rules |
| `protectFromPistons` | boolean | `true` | A piston only moves blocks whose chunk has the same owner as the piston's own |
| `preventFireSpread` | boolean | `true` | Fire does not spread to, or burn away, blocks in a claimed chunk |
| `announceOnEnter` | boolean | `true` | Name the owner on the action bar when a boundary is crossed |
| `playersMayCreateTeams` | boolean | `true` | `/overhaul claim team` is available to players |
| `maxTeamSize` | int | `0` | Most members one player-made team may have. `0` for no limit |
| `maxTeamNameLength` | int | `24` | Longest name a player-made team may have |
| `inviteExpirySeconds` | int | `300` | How long an invitation stands before it lapses |
| `outsiders` | access | build `false`, interact `false` | What a **new** team allows strangers |
| `allies` | access | build `true`, interact `true` | What a **new** team allows allies |

`outsiders` and `allies` are only what a team **starts out with**. Once a leader changes something,
that team keeps its own settings; a team nobody has configured keeps following these, so changing
them later moves every untouched team with them.

#### An access entry

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `build` | boolean | — | Placing and breaking blocks, and using items on them |
| `interact` | boolean | — | Right-clicking anything that responds |
| `interactExceptions` | list of string | `[]` | Blocks or entities where `interact` is **reversed**, by id or `#tag` |

### `chunkLoaders`

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Register the block and its recipe |
| `radius` | int | `0` | Chunks held either side of the loader's own. `1` makes it a three by three |
| `maxPerLevel` | int | `0` | Most loaders one dimension may hold. `0` for no limit |
