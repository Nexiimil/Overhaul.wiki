# Commands and Game Rules

Overhaul adds one command, `/overhaul`, and one game rule, `overhaul:fixed_moon_phase`, for reading
and retuning the two derived numbers that drive hordes. The command requires **permission level 2**
(gamemasters). Both work with every Overhaul module switched off — local difficulty and the moon
drive vanilla mob equipment and spawning too.

Both of these exist because neither number is *stored*. There is no field to set and no way to reach
a given state except by waiting for it, which is the difference between tuning the mob module in
minutes and tuning it over several in-game months.

---

## `/overhaul difficulty`

Reads and retunes the **local difficulty of the chunk you are standing in**.

| Command | What it does |
| --- | --- |
| `/overhaul difficulty` | Report this chunk's local difficulty, the range achievable here, its inhabited time, the world difficulty and the moon |
| `/overhaul difficulty set <value>` | Put this chunk at that local difficulty |
| `/overhaul difficulty inhabited <ticks>` | Set the chunk's raw inhabited time |
| `/overhaul difficulty reset` | Set inhabited time to zero |

```
> overhaul difficulty
Chunk 0, 0
  Local difficulty: 2.27
  Range here: 2.27 to 5.27
  Inhabited time: 0 ticks (0.0% of cap)
  World difficulty: hard
  Moon: new_moon

> overhaul difficulty set 3.0
Chunk 0, 0 is now at local difficulty 3.00 (inhabited time 875259 ticks).
```

### Why `set` can refuse

Local difficulty is not stored anywhere. Vanilla derives it fresh every time it is asked:

```
effective = difficultyId × (0.75 + worldAge + chunkInhabitedTime + moon)
```

Of those inputs only **chunk inhabited time** is per-chunk and writable, so "set the local difficulty
here" really means "work out what inhabited time would produce that, and store it". Overhaul solves
for it by binary search, asking vanilla's own difficulty maths what each candidate would be worth
rather than reimplementing the formula — so the answer stays correct even if Mojang retunes it.

That indirection has two edges, and the command reports both rather than silently doing nothing:

- **Below the floor is impossible.** The `0.75` is a constant, so on Hard a fresh chunk already sits
  at about 2.27 and nothing can bring it lower.
- **Above the ceiling is impossible.** Inhabited time saturates at 3,600,000 ticks. Past that, more
  buys nothing.

```
> overhaul difficulty set 6.0
Cannot exceed 5.27 on hard — inhabited time saturates there. Raise the world difficulty.
```

The floor and ceiling both scale with the world difficulty setting, so the range you can reach on
Easy is far narrower than on Hard. Peaceful pins local difficulty at zero whatever this command has
written. See **[Mob Module § Hordes](Mob-Module#where-the-threshold-sits)** for the per-setting
ranges.

The command only ever touches the chunk you are in, and only a chunk that is **already loaded** — it
never forces one in. On a server with no players nearby, `forceload add` the chunk first.

---

## `/overhaul moon`

Reads and sets the moon phase.

| Command | What it does |
| --- | --- |
| `/overhaul moon` | Report the current phase and its brightness |
| `/overhaul moon <phase>` | Move to that phase, keeping the time of day |

The eight phases tab-complete: `full_moon`, `waning_gibbous`, `third_quarter`, `waning_crescent`,
`new_moon`, `waxing_crescent`, `first_quarter`, `waxing_gibbous`.

```
> overhaul moon
Moon
  Phase: full_moon (0)
  Brightness: 1.00

> overhaul moon new_moon
Moon set to new_moon, 4 days on. Time of day unchanged.
```

### How it works, and why it only goes forward

The moon is not a stored value either. The phase is simply **which day of the eight-day lunar cycle
the world clock is on**, so setting it means moving the clock by whole days. The time of day is
preserved exactly — only which lunar day it is changes.

It only ever moves **forwards**. Winding a world backwards would take the world-age term of local
difficulty with it, and that is the other half of what these commands exist to control. Asking for
the phase you are already on advances a full cycle rather than doing nothing.

After moving the clock the command **reads the phase back** and tells you if it did not land, rather
than trusting its own arithmetic — the value comes from the dimension's environment attributes, which
a data pack is free to redefine.

A dimension with no clock of its own has no moon to set, and the command says so.

### Why this matters for hordes

The moon is one of the inputs to local difficulty: a full moon contributes up to a quarter of the
world-age term, which on Normal is the difference between reaching the horde threshold and not. Being
able to set it is often faster than raising inhabited time.

### The cost of using it

Because it works by moving the clock, each use permanently adds **up to seven days to the world age**
— and world age is itself an input to local difficulty. One use is negligible; using it repeatedly to
hold a phase would drift the world forward noticeably.

If you want a phase held rather than set once, use the game rule below instead. It does not touch the
clock at all.

---

## The `overhaul:fixed_moon_phase` game rule

Holds the moon at one phase indefinitely.

```
/gamerule overhaul:fixed_moon_phase full_moon
/gamerule overhaul:fixed_moon_phase none
```

Values are `none` plus the same eight phase names the command takes. `none` is the default and means
the ordinary cycle.

This is not the same thing as `/overhaul moon`. The command **moves the clock once**; the rule
**overrides what everything reads**, and never touches the clock. Nothing about world age, the day
count or the time of day changes while it is set — which matters, because a moon lock implemented by
winding the clock would suppress hordes by holding world age down with it.

### What it affects

Everything, together. The override goes in at the one point every reader passes through, so the moon
you *see* and the moon that drives *mechanics* cannot disagree:

| | |
| --- | --- |
| The moon in the sky | Held at the set phase |
| Local difficulty | Uses the set phase's brightness |
| Mob variants keyed to the moon | Use the set phase |
| The clock item | Shows the set phase |

The rule lives on the server, so its value is pushed to each client on join and whenever it changes.
Without that a multiplayer client would carry on drawing the real moon over mechanics running on a
different one. It is cleared when a client disconnects, so a phase pinned on one server does not
follow you into the next world you open.

### While it is set

`/overhaul moon <phase>` refuses to run, rather than moving the clock underneath a pin that would go
on reporting the phase it is holding:

```
> overhaul moon full_moon
The moon is pinned to waxing_crescent by the overhaul:fixed_moon_phase game rule.
Set that rule to none first.
```

Changes take effect within a second — the rule is polled rather than hooked, so that a data pack or
another mod writing it directly is picked up the same way a command is.
