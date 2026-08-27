# Commands and Game Rules

Overhaul adds one command, `/overhaul`, and two game rules, `overhaul:fixed_moon_phase` and
`overhaul:moon_phase_offset`, for reading and retuning the two derived numbers that drive hordes.
The command requires **permission level 2** (gamemasters). All of them work with every Overhaul
module switched off — local difficulty and the moon drive vanilla mob equipment and spawning too.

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
- **Above the ceiling is impossible.** Inhabited time saturates — past a point, more buys nothing.
  Where that point sits is found the same way, by asking vanilla what an absurd inhabited time
  would be worth and then searching for the first one that reaches it, so no copy of vanilla's
  clamp is kept anywhere. On current versions it works out at 3,600,000 ticks.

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
| `/overhaul moon` | Report the current phase, its brightness, and anything bending it |
| `/overhaul moon <phase>` | Make tonight that phase, leaving the cycle running from there |
| `/overhaul moon reset` | Put the cycle back where the world clock says it should be |

The eight phases tab-complete: `full_moon`, `waning_gibbous`, `third_quarter`, `waning_crescent`,
`new_moon`, `waxing_crescent`, `first_quarter`, `waxing_gibbous`.

```
> overhaul moon
Moon
  Phase: full_moon (0)
  Brightness: 1.00

> overhaul moon new_moon
Moon is now new_moon, and the cycle carries on from there. Clock and local difficulty untouched.

> overhaul moon
Moon
  Phase: new_moon (4)
  Brightness: 0.00
  Rotated: +4 phases (overhaul:moon_phase_offset), true phase full_moon
```

### How it works

The moon is not a stored value. The phase is simply **which day of the eight-day lunar cycle the
world clock is on**, so the obvious way to set it is to move the clock by whole days — and that is
the wrong way. World time is an input to local difficulty, so moving the clock to fix the moon drags
difficulty along with it, silently, in the same breath as the command that exists to set difficulty
deliberately.

So `/overhaul moon` does not touch the clock. It works out how far round the cycle you have asked it
to turn and stores that rotation in `overhaul:moon_phase_offset`. **Tonight becomes the phase you
asked for, and the following nights carry on through the cycle from there at the ordinary rate** —
set a full moon and tomorrow is a waning gibbous, as it would be if the world had got there on its
own.

Nothing else moves: not the clock, not the time of day, not the world age, not local difficulty
beyond the moon's own contribution to it.

After setting the rotation the command **reads the phase back** and tells you if it did not land,
rather than trusting its own arithmetic — the value comes from the dimension's environment
attributes, which a data pack is free to redefine.

### Getting back

`/overhaul moon reset` clears the rotation and puts the cycle back on the clock. Without it, undoing
a rotation would mean already knowing the true phase, which is exactly what the rotation hides.

```
> overhaul moon reset
Moon cycle back on the clock, now waning_gibbous.
```

### Why this matters for hordes

The moon is one of the inputs to local difficulty: a full moon contributes up to a quarter of the
world-age term, which on Normal is the difference between reaching the horde threshold and not. Being
able to set it is often faster than raising inhabited time — and because it costs nothing in world
age, you can do it as often as you like.

---

## The `overhaul:moon_phase_offset` game rule

Holds the rotation that `/overhaul moon` sets. An integer from `0` to `7`; `0` is the default and
means the cycle runs where the clock puts it.

```
/gamerule overhaul:moon_phase_offset 3
/gamerule overhaul:moon_phase_offset 0
```

You rarely need to set this by hand — `/overhaul moon <phase>` solves for the right value and writes
it. It is a game rule rather than hidden state so that a bent moon is **visible**: without it a
rotated moon would read as a perfectly ordinary one, with nothing anywhere to say why it was not the
one the clock implied.

The moon still waxes and wanes normally while this is set. It only changes which phase the cycle is
currently on.

---

## The `overhaul:fixed_moon_phase` game rule

Holds the moon at one phase indefinitely, so it stops cycling altogether.

```
/gamerule overhaul:fixed_moon_phase full_moon
/gamerule overhaul:fixed_moon_phase none
```

Values are `none` plus the same eight phase names the command takes. `none` is the default and means
the ordinary cycle.

This is the difference between the two rules: `moon_phase_offset` **turns** the cycle and leaves it
running, `fixed_moon_phase` **stops** it. Where both are set the pin wins, because a frozen moon has
no cycle left to turn. Neither touches the clock — which matters, because a moon lock implemented by
winding the clock would suppress hordes by holding world age down with it.

### What they affect

Everything, together. Both overrides go in at the one point every reader passes through, so the moon
you *see* and the moon that drives *mechanics* cannot disagree:

| | |
| --- | --- |
| The moon in the sky | Held or rotated to match |
| Local difficulty | Uses that phase's brightness |
| Mob variants keyed to the moon | Use that phase |
| The clock item | Shows that phase |

Both rules live on the server, so their values are pushed to each client on join and whenever they
change. Without that a multiplayer client would carry on drawing the real moon over mechanics running
on a different one. They are cleared when a client disconnects, so a moon bent on one server does not
follow you into the next world you open.

### They persist

Both are game rules, so they ride in `level.dat` with the world and **come back after a restart** —
a moon pinned or rotated on a server is still pinned or rotated when it comes back up. There is no
separate state to lose, and nothing to re-apply on boot.

### While the pin is set

`/overhaul moon <phase>` refuses to run. The rotation underneath would still be applied, but the pin
would go on reporting the phase it is holding, so the command would look broken:

```
> overhaul moon full_moon
The moon is held at waxing_crescent by the overhaul:fixed_moon_phase game rule.
Set that rule to none first.
```

`/overhaul moon reset` still works while pinned — it clears the rotation underneath and says that the
pin is still in force.

Changes to either rule take effect within a second — they are polled rather than hooked, so that a
data pack or another mod writing them directly is picked up the same way a command is.
