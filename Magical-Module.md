# 📖 Magical Module

`config/overhaul/magical.json` · module id `magical`

The changes here share one idea: **enchanted gear becomes something you maintain** — kept, taken
apart and moved around rather than rolled once and used as it came — and the enchanting setup
around it becomes something you build up deliberately rather than a wall of identical blocks.

---

## Anvils

### The problem

Vanilla stops you repairing an item once its accumulated prior-work cost passes 40 levels — the
*"Too Expensive!"* wall. And that cost **doubles after every anvil use**. Between them, a
well-enchanted tool is a consumable with a countdown on it.

### The change

| | |
| --- | --- |
| The 40-level wall | **Gone** |
| The doubling prior-work penalty | **Gone** |
| In its place | Repairs cost **more raw material** the more enchanted the item is |

Removing the cap on its own would make repairs nearly free, so the cost moves to somewhere the player
can actually pay it: **one extra ingot, diamond or plank per level of enchantment on the item**,
capped so a fully enchanted item is still repairable in one go.

Of the two vanilla rules, the doubling penalty is the one that actually makes gear disposable. The
40-level wall is only where you notice it.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `removeTooExpensiveCap` | `true` | Removes the *"Too Expensive!"* wall at 40 levels |
| `removePriorWorkPenalty` | `true` | Removes the doubling prior-work penalty |
| `materialPerEnchantmentLevel` | `1.0` | Extra repair material demanded per level of enchantment |
| `countEnchantmentsNotLevels` | `false` | Count each enchantment once instead of once per level, so Sharpness V costs the same surcharge as Sharpness I |
| `maxExtraMaterial` | `32` | Upper bound on the surcharge |

Both halves can be turned off independently, and the surcharge can be disabled by setting
`materialPerEnchantmentLevel` to `0`.

### How it works

The surcharge is applied **after** vanilla has settled on a result, which means the vanilla repair
maths — including how much durability a single unit of material restores — is left completely alone.
Only the amount of material taken changes.

If you do not have enough material for the surcharge, the anvil shows **nothing** rather than
offering a cheap repair.

---

## Bottling experience

### The problem

Experience is the one thing in the game you cannot put in a chest, which makes it the one thing a
death takes from you for good.

### The change

**Water bottle + lapis lazuli, at an anvil, gives a bottle o' enchanting.**

It is priced in **experience points**, not levels, so what a bottle costs and what it gives back are
the same currency. The anvil shows how many levels paying it will drop you.

There is a **surcharge** on top — ten percent by default. Bottling experience is for carrying it
somewhere or handing it to someone, not for holding it indefinitely at no cost.

### Why thrown bottles change too

Vanilla bottles give a **random 3 to 11**, which is fine while they only come from witches and
villagers. It stops being fine the moment you can buy one at a fixed price: a price quoted in
experience against a payout that is not is not a trade anyone can reason about.

So every experience bottle — brewed, looted, traded or made here — is worth a **fixed 10**. Two
stacks of the same item that were worth different amounts would be worse than either rule on its
own.

Set `fixThrownBottleValue` to `false` to leave vanilla's roll alone. The anvil will keep charging a
fixed price for something worth an average of seven, which is your business.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn the recipe off |
| `experiencePerBottle` | `10` | What a bottle is worth, both to make and when thrown |
| `fixThrownBottleValue` | `true` | Apply that value to every experience bottle, not just made ones |
| `surchargePercent` | `10.0` | Charged on top of the bottle's value |
| `lapisPerBottle` | `1` | Lapis consumed per bottle |

A water bottle does not stack in vanilla, so this is one at a time.

---

## Splitting enchanted books

### The problem

A book with five enchantments on it is close to unusable. Applying it means taking **all five**,
whether or not the item wants them — so the good enchantment on a dungeon book arrives welded to
four you did not ask for.

### The change

**Enchanted book + plain book, at an anvil, lifts the first enchantment onto the blank one.**

The source book stays in its slot **holding the rest**. Repeat and a five-enchantment book becomes
five books you can actually use, three levels at a time.

"The first" means the one at the **top of the tooltip** — the same `tooltip_order` the game itself
sorts by, so it is the one you can see. A book that gives up its last enchantment becomes a plain
book again rather than an enchanted book with nothing on it.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn splitting off |
| `levelCost` | `3` | Levels charged per split |
| `minEnchantments` | `2` | Books with fewer than this are left alone |

At the default of two, splitting is only ever useful: splitting a single-enchantment book would just
hand it back to you.

---

## Enchantments

Two, both **data pack files** generated from the config rather than registered in code. That is what
lets you retune a weight or a cost, keep one out of the enchanting table, or switch it off entirely
— and a pack can override either file the way it would override a vanilla enchantment.

Both are ordinary non-treasure enchantments by default: available at a table, tradeable from a
librarian, and found on random loot.

### Shrouded

**Helmets. Endermen do not react to being looked at through it.**

Vanilla already has this — it is a carved pumpkin — and the reason nobody wears one is that it costs
a helmet slot and most of the screen. Shrouded is that answer without the trade.

It hooks the same check the pumpkin does, so everything downstream follows: no staring, no
teleporting to you, no freezing them in place by looking back.

**Being provoked is left alone.** Hitting an enderman while wearing a pumpkin still starts a fight,
and an enchantment that made you unattackable rather than unnoticed would be a different and much
larger thing. Set `calmsProvokedEndermen` to `true` if you want that anyway.

### Vein Mine

**Any mining tool. Breaks the rest of the vein.**

| | |
| --- | --- |
| How many | **32 blocks**, counting the one you broke |
| What counts | The **same block**, literally — not a tag, not a category |
| The exception | On a **log**, that wood's own **leaves** come too |
| The catch | Your tool must be **the right tool for the block** |

The correct-tool requirement is the whole balance of it rather than a technicality. Without it, a
vein miner turns every block in the world into a thirty-two block strip mine; with it, it only
finishes a job the tool in your hand was already right for. A pickaxe will not clear dirt.

Blocks are broken exactly as if you had broken them yourself, so **Fortune, Silk Touch, dropped
experience and durability all behave**, and it stops early if your tool gives out. It also fires the
same events a normal break does, so a claim or another mod's protection still applies to every block
in the vein.

The log-to-leaves pairing is worked out from the block ids — `oak_log` and `oak_leaves`,
`stripped_cherry_wood` and `cherry_leaves` — which is a convention every mod that adds a tree
already follows. A wood with no leaves under that name, such as crimson stems, simply never matches.

### Options

Both enchantments share the definition fields:

| Option | Shrouded | Vein Mine | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | `true` | Emit the enchantment at all |
| `maxLevel` | `1` | `1` | Highest level |
| `weight` | `4` | `2` | How often it comes up, relative to others. Vanilla runs 1 to 10 |
| `anvilCost` | `4` | `8` | Levels added to an anvil job carrying it |
| `minCost` / `maxCost` | `10` / `40` | `20` / `55` | Enchanting power range it can appear in |
| `costPerLevelAboveFirst` | `0` | `0` | Widens that range per level |
| `inEnchantingTable` | `true` | `true` | Offered by a table |
| `tradeable` | `true` | `true` | Villagers may sell it as a book |
| `inLoot` | `true` | `true` | Appears on randomly enchanted loot |

Shrouded adds:

| Option | Default | What it does |
| --- | --- | --- |
| `calmsProvokedEndermen` | `false` | An enderman that has already been hit also loses interest |

Vein Mine adds:

| Option | Default | What it does |
| --- | --- | --- |
| `maxBlocks` | `32` | Blocks per break, counting the one you broke |
| `extraBlocksPerLevel` | `16` | Added per level above the first, for packs that raise `maxLevel` |
| `supportedItems` | `#minecraft:enchantable/mining` | Which items may carry it |
| `requiresCorrectTool` | `true` | Require the tool that actually gets drops from the block |
| `includeDiagonals` | `true` | Count blocks touching at a corner, not just face to face |
| `axeIncludesLeaves` | `true` | Felling a log takes that wood's leaves with it |
| `blocked` | `[]` | Block ids never vein mined |

---

## Enchanting

### The change

The enchanting table **keeps its lapis** when you close it. A table you use often is stocked once,
rather than carried to and from with a stack of lapis every time.

The item being enchanted is still returned. That one you are holding mid-task, and leaving it behind
would mean walking away from a table having quietly put your sword in it.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `keepLapis` | `true` | Leave the lapis in the table when the screen closes |

### How it works

The lapis is taken out of the slot when the screen opens and put back when it closes, rather than
read where it sits. That is what makes it safe with **two players at one table**: the first to open
it is holding the lapis, so the second finds the table empty rather than a second copy of it.

---

## Bookshelves

### The change

Vanilla bookshelves start **empty** and hold books that you put in them.

| | |
| --- | --- |
| Right-click with a book | Put it in |
| Right-click empty-handed, or sneak-click | Take the last one back out |
| Break the shelf | Everything in it drops |

Because shelves no longer contain books, two things follow:

- They are **crafted from planks alone** — the books come out of the recipe.
- They **drop themselves** when broken, instead of three books.

And an empty shelf **no longer powers an enchanting table**, so reaching level 30 means actually
stocking your library rather than walling yourself in with sixteen identical blocks.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn the bookshelf changes off |
| `slots` | `6` | How many books one shelf holds |
| `useEmptyTexture` | `true` | Replaces the vanilla bookshelf texture with an empty one |
| `dropsSelf` | `true` | Drops the bookshelf itself instead of three books |
| `craftWithoutBooks` | `true` | Removes books from the bookshelf crafting recipe |
| `booksForEnchantingPower` | `1` | Books a shelf needs before it powers an enchanting table |
| `acceptedItems` | see below | Item ids a shelf will accept |
| `acceptedTag` | `minecraft:bookshelf_books` | Also accepts anything in this item tag |

Accepted by default: `book`, `written_book`, `writable_book`, `enchanted_book`, `knowledge_book`,
`recovery_compass` — plus anything in the `minecraft:bookshelf_books` tag. Add to `acceptedItems` to
let a shelf hold modded tomes and scrolls without any code changes.

The recipe replacement works by **overriding the vanilla recipe id**, because the generated pack sits
above the vanilla data pack in the stack. The empty texture is served through that same pack rather
than shipping in the jar, so that it only applies while the feature is actually switched on.

### Where the books are stored

Contents are stored as a **chunk data attachment**, not a block entity.

Vanilla's bookshelf is a plain `Block`. The only way to give it a block entity is to make every block
in the game an `EntityBlock` and then unpick the consequences — far too large a blast radius for
storing six item stacks.

**The trade-off:** stored books are **not visible** on the shelf. It renders empty whether it holds
one book or six.
