# 🚩 Multiplayer Module

`config/overhaul/multiplayer.json` · module id `multiplayer`

Two things a shared world needs and vanilla does not have: **land that belongs to someone**, and
**chunks that keep running when nobody is standing in them**.

With no claims placed, this module does nothing at all. Every check falls through to yes until
somebody says *this is mine*.

---

## Claims

### The idea

A claim belongs to a **team**, not to a player.

Overhaul uses the **vanilla scoreboard teams** you already have — the ones behind name colours,
friendly fire and the scoreboard — rather than inventing a group system of its own. A server that
wants claims already has some idea of who is with whom, and a second one would immediately disagree
with the first.

It also means a claim outlives the person who made it. Land owned by whoever planted the banner
would become unbuildable by their own teammates the moment they stopped playing.

### Claiming a chunk

| | |
| --- | --- |
| Plant a **banner** in an unclaimed chunk | Claims it for your team |
| `/overhaul claim here` | The same thing, without the banner |
| `/overhaul claim` | Who owns the chunk you are standing in |
| `/overhaul claim release` | Give this chunk back |
| `/overhaul claim list` | Every chunk your team holds in this dimension |

Breaking the banner does **not** release the chunk. Several banners in one claim is a normal thing
to build, and land that unclaimed itself whenever one of them came down would be land nobody could
decorate.

Claims are **per dimension**. The same coordinates in the Nether are somewhere else entirely, and
claiming your base should not hand you the roof of the Nether above it.

### Who may do what

Everyone standing in a claimed chunk is one of three things:

| | Build | Interact |
| --- | --- | --- |
| **A member of the owning team** | Always | Always |
| **An ally** | Yes by default | Yes by default |
| **Anyone else** | No by default | No by default |

*Build* is placing and breaking, and also using an item on a block — bone meal, buckets, hoes,
flint and steel. All of them change the world.

*Interact* is right-clicking anything that responds: doors, trapdoors, buttons, levers, chests,
beds, item frames, minecarts. Everything is blocked for outsiders by default, which is the point of
a claim.

### Exceptions

Each of the two visitor classes has a rule and a list of **exceptions to it**, and an exception
*reverses* the rule for whatever it names:

```
/overhaul claim access outsiders except add minecraft:crafting_table
```

Outsiders may now use a crafting table on your land and nothing else. Going the other way:

```
/overhaul claim access allies except add #minecraft:chests
```

Allies may use everything on your land except your chests.

Exceptions take an **item or block id**, an **entity type id**, or a **`#tag`**. A tag covers a
whole family at once, which is usually what is meant — `#minecraft:doors` rather than every wood
type separately — and it is what makes a modded door behave like a door with nothing configured.

### Pistons

A piston only moves blocks **within one claim**.

A piston has no owner to ask about — by the time it fires there is only a redstone pulse — so the
rule is about the two ends instead: every block it would move or destroy has to belong to whoever
owns the chunk the piston is standing in. A piston built outside a claim therefore cannot reach into
one, which is the oldest way there is of getting through a wall you are not allowed to break.

It is symmetric on purpose, so a claim cannot push blocks out into a neighbour's land either. The
cost is that a piston on the boundary of your own claim will not push a block out into unclaimed
ground.

### Fire

Fire does not spread to blocks inside a claim, and does not burn them away.

Fire already placed still burns and still goes out; what stops is the spreading. A campfire, a
fireplace and a lit nether portal all behave, while a fire started next door stays next door.

Turn it off with `preventFireSpread`.

### Explosions

An explosion takes **nothing** from a claimed chunk.

Every other rule here asks who is doing something. An explosion is the one thing that changes a
claim with nobody to ask: whoever lit the fuse is out of the picture by the time the blocks go, and
a creeper never had an opinion. Any explosion is stopped rather than only a player's, because a
creeper walked into a claim on purpose is exactly as effective as a lit fuse.

Entities caught in the blast are left alone. A claim is about the land; an explosion that still
hurt was the point of standing near it.

### What a claim does not stop

Claims answer for players, explosions, pistons and fire. Two things are deliberately still open, and
both are worth knowing before you rely on a claim:

- **Fluids.** Lava or water poured just outside a claim still flows into it.
- **Mob griefing other than explosions.** Ravagers and villager farming ignore claims. So do
  **endermen** — and with the [Mob module](Mob-Module#endermen) on they take the solid bulk out of
  builds by design, claimed or not. Stairs, glass and fences are safe from them; stone walls are
  not.

### Knowing where you are

Claims are invisible, which makes them feel arbitrary the first time one refuses you. Walking
across a boundary puts the owner's name on your **action bar**, and a refusal says whose land it
is — at most once every couple of seconds, so leaning on a locked door produces one line rather
than one a tick.

Turn it off with `announceOnEnter`.

---

## Teams

### The problem

Vanilla's `/team` is gated at gamemaster level **on its root literal**, so every subcommand
inherits it — including simply joining one. Left at that, claims would not be a player feature at
all: an operator would have to run a command for every player joining every team, forever.

### The change

`/overhaul claim team` does the same work on the same scoreboard teams, gated on being that team's
**leader** rather than on holding operator permissions.

| Command | Who | What it does |
| --- | --- | --- |
| `team create <name>` | Anyone not on a team | Makes the team, joins you, puts you in charge |
| `team invite <player>` | Leader | Offers them a place |
| `team invites` | Anyone | What is waiting on you |
| `team join <team>` | Anyone invited | Accepts |
| `team leave` | Any member | Leaves |
| `team kick <member>` | Leader | Removes someone, online or not |
| `team transfer <player>` | Leader | Hands the team on |
| `team disband <name>` | Leader | Closes it down and releases all its land |

`/team` keeps its operator requirement for everything else it can do — which matters, because it
can also delete *other people's* teams, and doing that now takes their land with it.

### Leadership

A scoreboard team is a flat list of names with **no owner**, so somebody has to be named one before
there is anyone to ask about a team's settings.

- **Whoever creates a team leads it.** There is no question who a team belongs to at the moment
  somebody types its name into existence.
- **An operator can reassign it** at any time with `/overhaul claim leader <team> <player>`. This is
  also how a team made with vanilla `/team` gets a leader, and how a team whose leader has left for
  good gets a new one.
- **Operators count as leader** of whatever team they are on, so a team is never permanently stuck.

What a leader decides:

| Command | What it sets |
| --- | --- |
| `/overhaul claim settings` | Shows all of it |
| `/overhaul claim claiming anyone` \| `leader` | Whether any member may claim, or only the leader |
| `/overhaul claim ally add` \| `remove <team>` | Who counts as a guest rather than a stranger |
| `/overhaul claim access outsiders` \| `allies build <true\|false>` | Whether they may place and break |
| `/overhaul claim access outsiders` \| `allies interact <true\|false>` | Whether they may use blocks |
| `/overhaul claim access outsiders` \| `allies except add` \| `remove <id>` | Exceptions to that |

### Invitations

Invitations are **not saved**. An invitation is a conversation between two people who are both
playing right now, and one that outlived a restart would be a surprise rather than a convenience —
the player accepting it a fortnight later would have no idea what they were agreeing to.

They lapse after five minutes by default, are **single use**, and a player may hold several at once.

### When a team is deleted

Deleting a team — with `/overhaul claim team disband` or with vanilla `/team remove` — **releases
every chunk it held, in every dimension.**

Without that, land owned by a name that no longer refers to anything would be unbuildable by
everyone and releasable by nobody.

---

## Chunk loaders

### The change

A block that keeps its own chunk loaded while you are somewhere else, so everything that stops when
you walk away carries on: furnaces, crops, breeding, and every machine on the far side of a rail
line.

**The recipe is an enchanting table's, in more expensive materials:**

```
    Eye of Ender
Star  Obsidian  Star
Obsidian Obsidian Obsidian
```

Nether stars where the diamonds go, an eye of ender where the book goes. Two nether stars means two
withers, which is a long way past the point where keeping one chunk running is the cheapest problem
you have — and reading as *an enchanting table, but* tells you roughly what it costs before you have
looked it up.

### How it works

Chunks are held through **vanilla's own forced-chunk mechanism**, the one `/forceload` uses. A
loader therefore keeps working through a server restart without any of this code running, and an
operator can see what is held with `/forceload query`.

The module tracks the **loaders**, not the chunks. Two loaders a few blocks apart hold many of the
same chunks, and a system that counted chunks would release a shared one the moment either loader
came down.

Placing and breaking are hooked on the block itself rather than on player events, so
`/setblock`-ing one away releases its chunk too. A loader is **obsidian-hard, blast proof and
immovable by pistons** — a chunk hold that could be pushed around would be a chunk hold anyone with
a sticky piston could move.

### What it does not do

A loaded chunk is not an inhabited one. Two things follow from that, and both are worth knowing
before you allow loaders on a server.

**It does not raise local difficulty.** Inhabited time is incremented in
`ServerChunkCache.tickSpawningChunk`, and that only ever runs on chunks from
`ChunkMap.collectSpawningChunks` — which filters every candidate on whether a **non-spectating
player is within 128 blocks**. Force-loading puts a chunk in the *ticking* sets, not in that list, so
a loader parked in the wilderness accrues no inhabited time however long it runs.

That matters for [hordes](Mob-Module#hordes), which gate on local difficulty. You cannot farm the
threshold with chunk loaders; the place that eventually comes looking is still the place you
actually live.

**It does not spawn mobs.** Natural spawning runs off that same player-filtered list, so a held
chunk with nobody near it spawns no hostiles. This is ordinary `/forceload` behaviour and the loader
inherits it exactly.

What a loader *does* keep running is block ticking — furnaces, crops, brewing, machines — which
takes a different path (`ChunkMap.forEachBlockTickingChunk`) and is not gated on players at all.
That is the whole point of the block.

---

## Options

### `claims`

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn claims off entirely |
| `claimWithBanner` | `true` | Planting a banner claims the chunk |
| `maxChunksPerTeam` | `0` | Most chunks one team may hold **per dimension**. `0` for no limit |
| `bypassPermission` | `"gamemasters"` | Who ignores claims: `none`, `moderators`, `gamemasters`, `admins`, `owners` |
| `creativeBypasses` | `true` | Creative mode ignores claims |
| `protectFromExplosions` | `true` | Explosions take no blocks from a claim |
| `protectEntities` | `true` | Item frames, armour stands, paintings and minecarts follow the claim's rules |
| `protectFromPistons` | `true` | A piston only moves blocks within one claim |
| `preventFireSpread` | `true` | Fire does not spread to, or burn away, blocks in a claim |
| `announceOnEnter` | `true` | Name the owner on the action bar at a boundary |
| `playersMayCreateTeams` | `true` | `/overhaul claim team` is available to players |
| `maxTeamSize` | `0` | Most members one player-made team may have. `0` for no limit |
| `maxTeamNameLength` | `24` | Longest name a player-made team may have |
| `inviteExpirySeconds` | `300` | How long an invitation stands |
| `outsiders` | build `false`, interact `false` | What a **new** team allows strangers |
| `allies` | build `true`, interact `true` | What a **new** team allows allies |

`outsiders` and `allies` are only the values a team **starts out with**. Once a leader has changed
something, that team keeps its own settings and stops following the config; a team nobody has
configured keeps following it, so changing these later moves every untouched team with them.

### `chunkLoaders`

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Registers the block and its recipe |
| `radius` | `0` | Chunks held either side of the loader's own. `1` makes it a three by three |
| `maxPerLevel` | `0` | Most loaders one dimension may hold. `0` for no limit |

---

## Notes for server operators

- **Nothing here needs you.** Players make their own teams, name their own leaders and claim their
  own land. Set `playersMayCreateTeams` to `false` to take that back, in which case teams are made
  with `/team` and their leader named with `/overhaul claim leader`.
- **You ignore claims** by default, at gamemaster level and up. Set `bypassPermission` to `none` if
  you would rather be subject to them like everyone else.
- **`/overhaul claim leader` is the recovery tool** for a team whose leader has gone, and the only
  way to give a vanilla-made team a leader.
- **Deleting a team releases its land.** That includes `/team remove`, so be deliberate with it.
- **Claims live in the world**, not in the config: the chunk map is saved with each dimension and
  team settings with the server. They survive restarts, and they travel with a world backup.
