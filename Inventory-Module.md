# 🧰 Inventory Module

`config/overhaul/inventory.json` · module id `inventory`

Handling items in bulk: quick-stacking into the containers around you, sorting the one in front of
you, marking slots to be left alone, binning something, and opening a shulker box in your hand
rather than having to place it down first.

This module adds **no items and no blocks**. It is buttons, two keys and a slot.

All of it is *driven* from the client and none of it is *decided* there. The client says
"quick-stack from my inventory" or "lock the slot I am pointing at"; the server works out what that
means against its own record of what the player has open and where they are standing. Nothing a
modified client sends can reach a container the player is not at, or a slot they do not own.

---

## Quick-stack

**Default key: V**, or the **Stack** button on a container screen.

The rule is one line: **a stack is sent to a nearby container that already holds that item.** Not to
the nearest container, not to the first one with space — one that already has some. So a chest
becomes a filing destination by having something filed in it once, and there is nothing to configure
per chest.

| | |
| --- | --- |
| **From your inventory** | The three main rows. Never the hotbar, never a locked slot |
| **From an open container** | Its whole contents, into the *other* containers around you |
| **Never moved** | Backpacks, whatever the config says, and anything in `neverStack` |

Pressing **V** with nothing open quick-stacks from your inventory. The button on a chest screen
quick-stacks *that chest* into its neighbours; the button on your own inventory screen quick-stacks
you.

You are told what happened either way — *"Stacked 12 item(s) into nearby containers"*, or
*"Nothing nearby wanted any of that"* when no neighbour claimed anything.

### The hotbar is never touched

What is on your hotbar was put there on purpose. A quick-stack that emptied it would take your tools
along with the cobblestone, so those nine slots are simply not part of the operation — which is also
why they cannot be locked: the protection is already unconditional.

### What counts as a container

An **allowlist**, not a blocklist:

```json
"containers": [
  "minecraft:chest",
  "minecraft:trapped_chest",
  "minecraft:barrel",
  "#minecraft:shulker_boxes"
]
```

Furnaces, brewing stands, droppers and hoppers are containers too, and without a list a quick-stack
would scatter fuel and ingredients across every machine in the room. Entries are block ids, or a tag
with a leading `#` — the same shorthand the tasty module's ingredient lists use.

### Details that matter in practice

- **Each container is read before anything moves.** Otherwise the first stack of cobblestone would
  make every subsequent one follow it into whichever chest happened to be nearest.
- **A container's own rules are respected**, because insertion goes through the same code a hopper
  uses. A shulker box will not accept another shulker box here either.
- **A double chest is one destination**, not two, and **the container you have open is never a
  target of itself** — including when the game hands out a fresh view of the same double chest.
- **Unloaded chunks are never forced in.** Anything unloaded is by definition not within a few
  blocks of a player standing in a loaded one.
- **`matchComponents` is off by default.** Matching on the item alone is what files all your swords
  into the sword chest; turning it on means an enchanted sword only joins identically enchanted
  ones.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `quickStackEnabled` | `true` | Turn quick-stacking off |
| `radius` | `5.0` | How far a container can be, measured from the player. Capped at 32 |
| `containers` | chest, trapped chest, barrel, `#minecraft:shulker_boxes` | What counts as a target |
| `matchComponents` | `false` | Require an exact component match, not just the same item |
| `neverStack` | `[]` | Items a quick-stack always leaves where they are |
| `cooldownTicks` | `10` | Minimum ticks between one player's quick-stacks |

The cooldown is what caps a client holding the key down: without it the server would rescan the
player's surroundings sixty times a second.

---

## Sorting

Two buttons, and **they are the toggles as well as the trigger**:

| Button | Cycles between |
| --- | --- |
| **A-Z** / **By Mod** | Purely by display name, or vanilla items first and then each mod's together |
| **Rows** / **Columns** | Fill the grid row by row, or column by column |

Changing either one immediately sorts with it, which is why there is no separate "sort now" button:
setting the buttons to what you want *is* asking for it.

Sorting works on **any nine-wide container you have open** — chest, barrel, shulker box or
backpack — and on **your own inventory**, where it covers the three main rows and leaves the hotbar
alone.

Partial stacks are **merged first**. Sorting without that leaves three half stacks of cobblestone
sitting next to each other, which is the mess the sort was there to clear up.

The **preference is yours, not the server's.** It lives client-side in
`config/overhaul/inventory-client.json` and travels with every request, so your preferred ordering
follows you onto every server rather than being reset by each one.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `sortEnabled` | `true` | Turn sorting off |

---

## Locked slots

**Default key: L**, pointing at a slot in your own inventory.

A locked slot is skipped by **sorts and quick-stacks**, and marked with an amber tint so you can see
which ones they are.

**That is the whole feature.** Picking the item up, shift-clicking it, dropping it — all work exactly
as they did. Locking a slot against your own mouse would mean fighting vanilla's click handling for
no gain; what people actually want protected from is a bulk operation they asked for without looking
at what it would sweep up.

- Only your own **36 inventory slots** can be locked. The hotbar is excluded because it is already
  never sorted or emptied, so a lock there would describe a protection you already have.
- The marks are drawn from what the **server** says is locked, not from what the client guessed, so
  what you see is always what will actually be respected.
- Locks **survive logout and death**, the way the inventory they describe does.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `lockSlotsEnabled` | `true` | Turn slot locking off, marks and all |

---

## The bin

A **slot**, not a button, sitting under the others — and it holds exactly one thing.

| | |
| --- | --- |
| Click it **holding an item** | That goes in, destroying whatever was in there |
| Click it **empty-handed** | Take back what is in there |

Vanilla's only ways to destroy an item are to throw it on the ground and wait, or to find lava, so
this fills a real gap rather than saving a click.

**Holding the last item is what makes it safe to click.** A trash slot that destroyed on contact
would turn one misclick on an enchanted pickaxe into the whole argument against having one — and
because the slot *shows* what it holds, the thing you are about to lose is visible before you lose
it, rather than a warning nobody reads.

### It survives a restart, but not death

The contents are saved with the player, so a crash cannot be the thing that empties the bin — a
recovery worth having has to outlive the session, since a crash is exactly when you find out you
wanted something back.

It deliberately does **not** survive death. Vanilla drops your inventory when you die, and a slot
that held one item through that would be a keep-inventory slot for whatever you cared about most:
bin the netherite sword before a risky fight, take it back afterwards. Saving through a restart costs
nothing, because logging out does not drop anything.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `trashEnabled` | `true` | Turn the bin off |

---

## Shulker boxes in the hand

Right-click a shulker box **you are holding** to open it, the same gesture that opens a backpack.

Three rows, and no shulker box inside a shulker box — the same rules the placed block enforces, so
opening one in place behaves exactly as opening the block would. Contents live on the stack as the
vanilla `CONTAINER` component, so they ride through being dropped, picked up and moved like they
always have.

**Placement is untouched.** Putting a block down goes through a different interaction entirely, so
aiming at a block still places the box as it always did. Only a use with nothing in front of you
opens it.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `openShulkerBoxes` | `true` | Right-clicking a held shulker box opens it instead of doing nothing |

---

## The buttons and the keys

Buttons are drawn beside **any nine-wide container screen** — chest, barrel, shulker box or
backpack — stacking up from the **bottom right** of the panel, or its bottom left if the window is
too narrow to fit them beside it. Bottom rather than top because the top right is where the game
draws its toasts, and an advancement popping up over the buttons is most likely exactly when an
inventory screen is open.

The creative inventory is left out on purpose: it is a container screen with a search field in it,
and a letter key that both types into the box and locks a slot would be nobody's idea of a shortcut.

**Which buttons appear is the server's decision**, sent to the client on join. A server without the
mod, or with this module switched off, sends nothing and nothing is drawn — so you never get a button
that quietly does nothing. They are cleared on disconnect too, so buttons from one server do not
linger into a single-player world where the module is off.

| Key | Default | What it does |
| --- | --- | --- |
| Quick Stack To Nearby Containers | **V** | Quick-stack from your inventory, without opening anything |
| Lock/Unlock Hovered Slot | **L** | Toggle the lock on the slot the cursor is over |

Both are rebindable, under a category named *Overhaul* — the same one the backpack key lives in.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `buttons.enabled` | `true` | Draw the buttons at all. The keys still work without them |
| `buttons.inPlayerInventory` | `true` | Also draw them on your own inventory screen, next to the recipe book |

---

## If you ran the `quickstack` build

This module was called `quickstack` before it grew past quick-stacking. The rename is handled for
you on startup: `quickstack.json` becomes `inventory.json`, `quickstack-client.json` becomes
`inventory-client.json`, and the `quickstack` entry in `overhaul.json` becomes `inventory`. Your
settings come across intact and there is nothing to edit by hand.

---

## Everything in one place

See **[Config Reference § inventory.json](Config-Reference#inventoryjson)** for the file as a single
table.
