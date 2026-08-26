# 💀 Mob Module

`config/overhaul/mob.json` · module id `mob`

Factions that do not defuse themselves, and mobs with a shape of their own.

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

Endermen pick up **anything that renders as a full solid block**, plus stairs, slabs, glass, walls
and fences. They will rearrange your builds.

| Option | Default | What it does |
| --- | --- | --- |
| `carryAnySolidBlock` | `true` | Lets an enderman pick up anything that renders as a full solid block |
| `carryPartialBlocks` | `true` | Also anything in the `stairs`, `slabs`, `impermeable` (glass), `walls` and `fences` block tags, which are not solid blocks |
| `blocked` | see below | Never picked up, whatever the rules above say |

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
