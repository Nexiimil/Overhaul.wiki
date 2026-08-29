# 📖 Magical Module

`config/overhaul/magical.json` · module id `magical`

The changes here share one idea: **enchanted gear becomes something you maintain**, and the
enchanting setup around it becomes something you build up deliberately rather than a wall of
identical blocks.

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
