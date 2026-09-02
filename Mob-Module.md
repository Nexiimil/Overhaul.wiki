# 💀 Mob Module

`config/overhaul/mob.json` · module id `mob`

Factions that do not defuse themselves, mobs with a shape of their own, and two things
villagers and dispensers should have been able to do all along.

Every behavioural tweak here is expressed as a **multiplier on the vanilla value** rather than an
absolute, so the numbers stay meaningful if Mojang retunes a mob.

---

## Teams

Mobs in the same faction can neither damage nor target one another.

| Team | Members |
| --- | --- |
| **Overworld** | Zombie, Zombie Villager, Husk, Drowned, Skeleton, Stray, Bogged, Creeper, Spider, Cave Spider, Silverfish |
| **Nether** | Ghast, Happy Ghast, Wither Skeleton, Piglin, Piglin Brute, Zombified Piglin, Hoglin, Zoglin, Magma Cube, Blaze, Strider |
| **Ender** | Enderman, Endermite, Shulker, Phantom |
| **Illager** | Witch, Pillager, Vindicator, Evoker, Illusioner, Ravager, Vex |

**This is the change that matters most.** A vanilla horde defuses itself the moment a skeleton clips
a creeper with an arrow — most large fights quietly turn into the mobs fighting each other. Keeping a
faction from turning on itself means a horde stays a horde.

Cancelling the damage alone is not enough: a mob would still walk over and swing forever. So
teammates are refused as **targets** too.

Damage is traced to the **causing** entity, not the direct one — the arrow or fireball is the direct
entity, and whoever fired it is the one whose allegiance matters.

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn teams off |
| `friendlyFire` | `false` | Whether a stray arrow or explosion from a teammate still hurts |
| `preventTargeting` | `true` | Teams also refuse to target each other, not just to damage each other |
| `members` | see above | Team name → list of entity ids |

Membership is a plain list of entity ids per team, so adding a modded mob to a faction — or splitting
the vanilla ones differently — is a config edit. A mob in no team is unaffiliated and behaves as it
always did.

---

## Hordes

On a bad night, a faction comes looking for you.

A horde is a group drawn from **one team**, all targeting the same player. Because they share a
faction they cannot defuse themselves on the way over — what sets out is what arrives. That is the
payoff for the teams system rather than a separate feature bolted next to it.

### What triggers one

All of these must hold, and then it is a roll:

| | |
| --- | --- |
| **After dark** | A dimension with no day cycle counts as permanently dark, so the Nether and End always qualify |
| **Elevated local difficulty** | The chunk must be at `minLocalDifficulty` or above — see below |
| **A team for the dimension** | `teamsByDimension` must name one, or nothing forms |
| **Off cooldown** | One horde per player per `cooldownTicks`, a full day by default |
| **Not creative or spectator** | |

Local difficulty is vanilla's own number, and it rises with **world age, how long the chunk has been
lived in, and the moon**. So the trigger is not "somewhere dangerous" but "somewhere you have
settled": the base you have spent months of nights in is what eventually draws one, and a player who
just spawned is left alone without needing a rule that says so.

### Where the threshold sits

Vanilla computes local difficulty as
`difficultyId × (0.75 + worldAge + chunkInhabitedTime + moon)`, which gives each setting a different
range:

| Setting | Fresh chunk, new world | Ceiling |
| --- | --- | --- |
| Peaceful | 0 | 0 |
| Easy | 0.75 | **1.5** |
| Normal | 1.5 | **4.0** |
| Hard | 2.25 | **6.75** |

The default threshold of **2.5** sits above Easy's ceiling on purpose — hordes are something the
harder settings opt into. On Normal it wants a world some way in and a chunk that has been lived in;
on Hard it comes into reach early.

Raise it toward 4 to make hordes rare, or drop it below 0.75 to have them on any setting.

The `0.75` in the formula is a constant, and on Easy only the terms *above* it are halved — which is
why Easy's floor is 0.75 rather than half of Normal's.

### How one is assembled

**Teammates already loaded nearby are gathered first**, then the shortfall is spawned into the dark
around you. A horde should make an already-dangerous area worse rather than doubling the mob count,
and recruiting first is what makes one feel like the night closing in rather than a group
materialising out of it.

Size scales with how far local difficulty is past the threshold:

```
size = clamp(minSize + (localDifficulty - minLocalDifficulty) × sizePerDifficulty, minSize, maxSize)
```

Spawned members appear in a ring `spawnRadiusMin`–`spawnRadiusMax` blocks out, on solid ground, in
loaded chunks, and in the dark if `requireDarkSpawn` is on. **Only hostile members of the team are
spawned** — a faction lists everything that shares its allegiance, including striders and happy
ghasts, and those are fine as teammates but absurd as a horde.

If nothing can be gathered and nowhere can be spawned into — a well-lit base, say — no horde forms,
and that player is left alone for a minute rather than re-rolled every check.

### How one ends

Members are **retargeted on every check**, which is what keeps a horde together: vanilla goals drop
a target the moment it goes out of sight, and without it the group would dissolve back into ordinary
wandering mobs the first time you broke line of sight.

It ends when the last member is dead, or when **every** member has been beyond `leashRadius` for
`despawnGraceTicks` — so outrunning the fast half of a horde is not the same as escaping it. Dying,
logging out or changing dimension also ends it; the mobs stay where they are and go back to normal.

Nothing about a horde is saved. It is a fact about some mobs' current target, not a thing in the
world, so a restart simply ends it and leaves the mobs behind.

### Options

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn hordes off. Also requires `teams.enabled` |
| `requiresNight` | `true` | Only form after dark |
| `minLocalDifficulty` | `2.5` | Threshold described above |
| `teamsByDimension` | overworld / nether / ender | Which faction forms a horde in which dimension |
| `minSize` | `4` | Smallest horde |
| `maxSize` | `12` | Largest horde |
| `sizePerDifficulty` | `1.5` | Extra members per point of difficulty above the threshold |
| `recruitRadius` | `40` | How far out teammates are gathered from |
| `spawnRadiusMin` | `12` | Nearest a topped-up member may appear |
| `spawnRadiusMax` | `28` | Furthest a topped-up member may appear |
| `requireDarkSpawn` | `true` | Only spawn where a hostile mob could normally stand |
| `checkIntervalTicks` | `200` | How often a player is considered |
| `chancePerCheck` | `0.05` | Chance a qualifying player actually gets one |
| `cooldownTicks` | `24000` | Quiet spell after one ends — a full day by default |
| `leashRadius` | `96.0` | How far a horde will follow |
| `despawnGraceTicks` | `600` | How long you must stay clear for it to break up |
| `announce` | `true` | A sound and a message when one forms |
| `bossBar` | `true` | A bar tracking how many are left |

**Hordes require `teams.enabled`.** A horde with no faction behind it would turn on itself on the
way over, so the module does not start them without it.

### Testing one without waiting a month

Both trigger inputs can be set directly — see **[Commands](Commands)**:

```
overhaul difficulty set 4
overhaul moon full_moon
```

Dropping `chancePerCheck` to `1.0` in the config as well means the next check forms one immediately.

The `illager` team is deliberately absent from `teamsByDimension`: vanilla already has its own
arrival for those, and a second one would step on it. Add it if you want it.

---

## Zombies

| Option | Default | What it does |
| --- | --- | --- |
| `minSpeedMultiplier` | `0.75` | Slowest a zombie can roll |
| `maxSpeedMultiplier` | `1.35` | Fastest a zombie can roll |
| `callForHelpChance` | `0.12` | Chance per hit that a wounded zombie calls one of its own |
| `maxHelpers` | `2` | How many any one zombie may summon |
| `helpCooldownTicks` | `300` | Minimum gap between calls, per zombie |
| `helpSearchRadius` | `6` | How far away a helper may surface |
| `riseAsSkeletonChance` | `0.15` | Chance a zombie's corpse gets back up as a skeleton |

**Varied speed.** Each zombie picks a movement speed from the range, seeded from **its own UUID** —
so it keeps the speed it was born with across chunk unloads instead of being re-rolled every time it
comes back into view. A pack therefore arrives strung out rather than as one wall.

**Calling for help.** A wounded zombie may drag another up out of the ground nearby, which then
targets whoever hit it. The count and cooldown are tracked **per zombie**, so a long fight cannot
turn into an unbounded spawner. The helper only surfaces where there is air to stand in and solid
ground beneath.

**Rising as a skeleton.** A zombie's corpse sometimes gets back up as a skeleton, targeting its
killer.

---

## Skeletons

Frailer and slower, but they open fire from much further out, and their arrows fly far straighter
than vanilla's. **Dangerous at distance, weak up close.**

| Option | Default | Meaning |
| --- | --- | --- |
| `healthMultiplier` | `0.65` | 13 HP instead of 20 |
| `speedMultiplier` | `0.85` | Slower on foot |
| `followRangeMultiplier` | `1.75` | Notices you from much further away |
| `bowRange` | `26.0` | Blocks at which it opens fire — vanilla is 15 |
| `inaccuracyMultiplier` | `0.35` | Arrow spread; below one, so they stay accurate at the longer range |

Cutting max health leaves the current value above the new maximum until something clamps it, so it is
brought down explicitly rather than showing a skeleton at 20/13 hearts.

---

## Creepers

A creeper carries a random status effect into its explosion, which vanilla then turns into a
lingering cloud.

| Option | Default | What it does |
| --- | --- | --- |
| `lingeringChance` | `0.6` | Chance the explosion leaves a lingering cloud behind |
| `durationTicks` | `300` | Effect duration — **doubled** for a charged creeper |
| `maxAmplifier` | `1` | Strongest the effect may roll |
| `effectPool` | see below | Effects a creeper may be carrying |

The effect is handed to the creeper immediately before it detonates, and **vanilla** is what turns a
carried effect into a lingering cloud — so the cloud, its radius, its decay and its particles are all
vanilla's, and a creeper poisoned by some other means still behaves exactly as it always did. The
amplifier is rolled between `0` and `maxAmplifier` inclusive.

<details>
<summary>The default effect pool</summary>

```
minecraft:poison            minecraft:slowness
minecraft:weakness          minecraft:blindness
minecraft:nausea            minecraft:levitation
minecraft:mining_fatigue    minecraft:wither
minecraft:glowing           minecraft:hunger
minecraft:instant_damage    minecraft:darkness
```

</details>

---

## Endermen

Endermen pick up **anything that renders as a full solid block**. They will rearrange your builds,
and that is the point: a base becomes something you maintain rather than something you finish.

**Stairs, slabs, glass, walls, fences and ladders are safe.** That is a deliberate line rather than
an accident of which tags vanilla happens to use. A missing block of stone from a wall reads as
weathering and gets patched on the next pass; a missing stair from a roof or a single pane out of a
window reads as broken. Taking the solid bulk is enough damage to make maintenance a thing you do,
without making detail something you regret building.

| Option | Default | What it does |
| --- | --- | --- |
| `carryAnySolidBlock` | `true` | Lets an enderman pick up anything that renders as a full solid block |
| `carryPartialBlocks` | `false` | Also anything in the `stairs`, `slabs`, `impermeable` (glass), `walls` and `fences` block tags, which are not solid blocks |
| `blocked` | see below | Never picked up, whatever the rules above say |

> **Claims do not stop them.** If the [Multiplayer module](Multiplayer-Module) is on, an enderman
> will still take blocks out of a claimed build. That is intentional — see
> [what a claim does not stop](Multiplayer-Module#what-a-claim-does-not-stop).

They never take anything with a **block entity**, anything **unbreakable**, or anything on the
blocklist.

<details>
<summary>The default blocklist</summary>

```
minecraft:bedrock              minecraft:obsidian
minecraft:crying_obsidian      minecraft:respawn_anchor
minecraft:reinforced_deepslate minecraft:end_portal_frame
minecraft:budding_amethyst     minecraft:spawner
minecraft:trial_spawner        minecraft:vault
minecraft:ancient_debris
```

</details>

---

## Spiders

| Option | Default | What it does |
| --- | --- | --- |
| `webOnHurtChance` | `0.2` | Chance per hit that a wounded spider leaves a cobweb where it stood |

Only below **half health**, and only into an air block.

---

## Fleeing

Any mob, hostile or passive, that drops below half health tries to **break off and run** rather than
fight to the end.

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn fleeing off |
| `healthFraction` | `0.5` | Below this fraction of max health a mob tries to run |
| `speedMultiplier` | `1.3` | How much faster it runs than it walks |
| `durationTicks` | `120` | How long it keeps running before considering a fight again |
| `hostilesFlee` | `true` | Hostile mobs flee |
| `passivesFlee` | `true` | Passive mobs flee |
| `excluded` | see below | Mobs that never flee |

<details>
<summary>Excluded by default</summary>

```
minecraft:ender_dragon    minecraft:wither
minecraft:warden          minecraft:elder_guardian
minecraft:iron_golem      minecraft:snow_golem
minecraft:shulker         minecraft:ravager
```

Bosses, and a few others that cannot meaningfully walk away.

</details>

---

## Villagers

### Leading them with an emerald

A villager holds still and follows nothing, so moving one is currently a job of boats, rails and
minecarts — none of which is a mechanic so much as a workaround for the absence of one. Every other
mob you might want to relocate has a food you can hold.

**Hold an emerald and villagers walk to you.** An emerald block works too, so a stack of them is one
slot rather than sixteen.

They stop a couple of blocks short rather than crowding into you, and a villager mid-trade is left
alone — it is being talked to, and yanking it away would close its screen.

| Option | Default | What it does |
| --- | --- | --- |
| `leadWithEmeralds` | `true` | Turn leading off |
| `leadItems` | emerald, emerald block | Items a villager will follow |
| `leadRange` | `10.0` | How far away one notices the emerald, in blocks |
| `leadSpeed` | `0.6` | Walk speed while following, relative to their usual pace |
| `leadStopDistance` | `2.5` | How close they get before they stop walking |
| `leadBabies` | `true` | Baby villagers follow too |

Done through the **brain's walk target** rather than by adding a goal. Villagers are brain-driven
and their goal selector barely runs, so a tempt goal would fight whatever the brain had decided and
produce a villager visibly torn between two destinations.

### Expanded trades

Villager trades became **data** in 26.2, so the additions here are real trade files emitted into the
vanilla pools — not code, and overridable by a data pack like any other.

**Eighteen trades** are added by default, aimed at the two places vanilla trading is thinnest: the
farmer, who buys four crops and sells almost nothing worth walking to a village for, and the middle
levels of everything else.

| Profession | What it gains |
| --- | --- |
| Farmer | Buys tomatoes, lettuce and corn; sells seeds, flour, cheese, honey glazed ham, golden baked potato |
| Butcher | Fried eggs, cooked rabbit, trail mix |
| Fisherman | Cooked salmon, lanterns |
| Librarian | Bottles o' enchanting |
| Leatherworker | A **backpack**, for 12 emeralds and 6 leather |
| Cleric | Glistering melon slices |
| Toolsmith | Flint and steel |
| Mason | Calcite |

Adding to a pool **widens the range rather than lengthening the list**. A villager still rolls the
usual number of trades per level; there are simply more things it could have rolled. A farmer who
*might* buy tomatoes is more interesting than one who always does.

Most of these sell items belonging to other Overhaul modules. A trade naming an item that is not
registered — because that module is switched off, or because of a typo — is **skipped** when the
data pack is built, rather than becoming an error on every world load.

| Option | Default | What it does |
| --- | --- | --- |
| `expandedTrades` | `true` | Add the trades below to the vanilla pools |
| `addedTrades` | 18 entries | The trades themselves |

Entries are keyed exactly the way the game names a trade — `<profession>/<level>/<name>` — so
`farmer/1/tomato_emerald` becomes `overhaul:farmer/1/tomato_emerald` in the level 1 farmer pool. Add
your own by adding a key.

<details>
<summary>The fields of a trade</summary>

| Field | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn one trade off |
| `wants` / `wantsCount` | `minecraft:emerald` / `1` | What the player hands over |
| `alsoWants` / `alsoWantsCount` | empty / `1` | A second input, for trades that take two things |
| `gives` / `givesCount` | — / `1` | What the villager hands back |
| `maxUses` | `12` | Uses before the trade locks until the villager restocks |
| `villagerExperience` | `10` | Experience the villager earns per trade, which is how it levels up |
| `reputationDiscount` | `0.05` | How much the price moves with your reputation in that village |

</details>

---

## Dispensers

A dispenser already has a facing, an inventory and a redstone trigger. Feeding is the only thing you
can do with food that it could not do — a gap rather than a decision, and the one part of animal
husbandry vanilla leaves entirely manual.

**A dispenser pointed at an animal feeds it** instead of throwing the food on the floor. Adults go
into love mode, babies grow.

An animal that is not hungry — already in love, or on breeding cooldown — is **passed over rather
than fed for nothing**, so a dispenser aimed at a full pen stops consuming wheat instead of quietly
eating a double chest of it. With nothing to feed, the dispenser falls through to its normal
behaviour, so one loaded with both wheat and arrows still shoots.

What counts as food is **asked of the animal**, using the same method your own right-click consults.
A modded animal that eats a modded berry works with nothing configured.

| Option | Default | What it does |
| --- | --- | --- |
| `feedAnimals` | `true` | Turn feeding off |
| `feedRange` | `1` | How many blocks out in front the dispenser reaches |
