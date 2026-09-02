# Building and Testing

## Gradle tasks

```sh
./gradlew build              # jar lands in build/libs/
./gradlew runClient          # play the mod in a dev client
./gradlew runServer          # dev dedicated server
./gradlew runClientGameTest  # automated client tests, see below
./gradlew vscode             # regenerate VS Code launch configs
```

Requires **JDK 25**. If you do not have one, Gradle downloads it automatically the first time you
build, via the Foojay toolchain resolver.

| | |
| --- | --- |
| Minecraft | 26.2 |
| Fabric Loader | 0.19.3 |
| Fabric API | 0.158.0+26.2 |
| Loom | 1.17-SNAPSHOT |
| Java release target | 25 |

Version numbers live in `gradle.properties`.

The build uses **split environment source sets** — `src/main` is common, `src/client` is
client-only — so anything that will not exist on a dedicated server cannot be referenced from common
code by accident.

## IDE setup

| IDE | Task |
| --- | --- |
| VS Code | `./gradlew vscode` |
| IntelliJ | `ideaSyncTask` |
| Eclipse | `genEclipseRuns` |

`./gradlew vscode` writes `.vscode/launch.json` with entries for the client, the server and both
gametest runs, so they can be started from the Run panel or with **F5**. It is **not committed**,
because it contains absolute paths — regenerate it after cloning.

---

## Testing

Some of this mod only exists once a world is running: whether a backpack screen actually opens,
whether a meal comes out of the grid with the effects the flavour table promises, whether carrying
too much really slows you down. Those are covered by **client gametests** — a real client, launched
by Gradle, that creates a world and asserts against the live game.

```sh
./gradlew runClientGameTest
```

The tests live in `src/gametest/` as a separate mod (`overhaul-test`). They currently check:

| Test | What it asserts |
| --- | --- |
| Content registered | Every module's content reaches the registry |
| Elote flavours | Cooked corn plus a chilli crafts into an elote carrying **both** Speed and Fire Resistance |
| Backpack opens | An iron backpack opens a 27-slot screen |
| Overburdening | Four loaded backpacks apply Slowness and Mining Fatigue, which then **expire** once the bags are gone |
| Quick-stack | Items go to the chest that already holds them, and not to the one that does not |
| Sorting | Both toggles are honoured — name against by-mod, rows against columns |
| Locked slots | A locked slot keeps exactly what it held through a sort and a quick-stack |
| The bin | Binning destroys what was there, and clicking again hands the last item back |
| Shulker box in hand | Right-clicking a held box opens it where it sits |
| Enchanting lapis | The table keeps its lapis on close, and returns the item being enchanted |
| Enchantments loaded | Both generated enchantments reach the registry, sit in the enchanting-table pool, and go on the right items |
| Vein mine | A 27-block deposit goes entirely; a 40-block seam stops at 32 |
| Bottling experience | A bottle costs **exactly 11** points, and the right inputs are consumed |
| Thrown bottles | A thrown bottle gives back **exactly 10**, which is what makes the price mean anything |
| Splitting a book | Sharpness comes off first, Unbreaking stays behind, three levels are charged |
| Glistering melon | It is edible, at four hunger and richly saturating |
| Golden baked potato | The recipe matches through the real recipe manager |
| Dispenser feeding | A cow in front is fed and one already in love is not |
| Villager leading | A held emerald sets the walk target, and putting it away clears it |
| Added trades | The farmer trade is loaded **and** in the level 1 farmer pool |
| Claims | Stranger, ally and member each get the right answer, and a tag exception reverses only what it names |
| Banner claiming | Planting a real banner claims the chunk |
| Explosions | A claimed cube survives a blast that flattens an identical one outside |
| Pistons | One outside a claim cannot push in; one wholly inside still works |
| Fire | Claimed blocks are safe, unclaimed ones are not |
| Endermen | Solid blocks yes; stairs, glass, fences, ladders and block entities no |
| Chunk loader | Vanilla's own force-load set gains the chunk on place and loses it on break |
| Chunk loader recipe | The enchanting-table shape matches |
| Deleting a team | Its land is released |
| `/team` is still op-only | The premise the team commands exist for |
| Player-run teams | A source with **no permissions** creates a team, leads it, claims land and disbands it |
| Invitations | Joining is refused without one, works with one, and the invitation is used up |
| Moon | Bending the moon changes the phase and **does not** move the world clock |
| Difficulty ceiling | Where inhabited time saturates is derived from vanilla's own maths, not assumed |

Three more run against a **reopened save**, which is a restart in every way that matters to state
meant to outlive one:

| Test | What it asserts |
| --- | --- |
| Moon survives a restart | A rotated and a pinned moon both come back |
| Bin survives a restart | The binned item is still recoverable |
| Claims survive a restart | The chunk map **and** the team's settings come back — the two use different halves of the attachment API

Screenshots land in `build/run/clientGameTest/screenshots/`.

This needs a display, so it is deliberately **not** part of `./gradlew build`. The build does run the
headless server-side `runGameTest`, which keeps ordinary builds and CI safe; add `-x runGameTest` to
skip even that.

### Why it was worth writing them

Worth stating plainly: writing these has found real bugs twice.

The first: the mod replaced `PackRepository.sources` with an immutable set, and the Fabric resource
loader adds to that same field when the world creation screen opens — so creating a new singleplayer
world crashed.

The second: the explosion mixin returned a filtered list built with `Stream.toList()`, which is
immutable. Vanilla **shuffles that list in place** before acting on it, so every explosion near a
claim threw. It only shows up when something is actually filtered out, which means only inside a
claim.

Nothing in compiling the mod, starting a dedicated server, or opening a client to the title screen
goes anywhere near either path.

---

## Null analysis

Minecraft 26.2 ships **JSpecify** annotations — its packages are `@NullMarked` and its nullable
returns are marked — so an IDE with null analysis on will check every call into it.

This mod is null-marked too: each package has a `package-info.java` declaring `@NullMarked`, and
anything genuinely nullable carries `@Nullable`. That is what makes the analysis useful rather than
noisy, because both sides of every call have a contract.

Two deliberate exceptions:

- **`com.overhaul.mixin` is not null-marked.** Mixin classes are stubs — `@Shadow` fields are never
  assigned by this source and the methods are spliced into vanilla classes at load time, so a null
  contract there would describe code that does not exist yet. Hooks that genuinely take a nullable
  value annotate the parameter directly.
- **`nullUncheckedConversion` is off** in `.settings/org.eclipse.jdt.core.prefs`. It fires whenever a
  value from an un-annotated library crosses into annotated code, and the JDK, Gson and most of the
  Fabric API carry no null annotations — well over a hundred call sites that no change here could
  fix. Everything that finds real problems stays on.

Those settings are committed so the whole project sees the same result. To turn the analysis off
entirely instead, set `"java.compile.nullAnalysis.mode": "disabled"` in VS Code.

**None of this affects the build.** `javac` ignores the annotations, and the jar is identical either
way.

---

## Asset generation

```
tools/TextureGen.java
tools/genassets.sh
tools/genlang.sh
```

These regenerate the textures, the model JSON and the language file. The art is generated placeholder
pixel art — readable at inventory size and consistent across the set, and easy to replace by dropping
real PNGs over the output.
