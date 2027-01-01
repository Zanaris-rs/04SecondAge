# Balance sheet

The rules these plugins are held to, and the numbers behind each one. Change a plugin and this
sheet together.

## The rules

1. **Thematic over valuable.** A boss drops what it is made of. A bear drops bear meat and a pelt,
   a golem drops ore, a dragon drops hides. These raw drops feed a skill: hides go to Crafting,
   ore to Smithing, bones to Prayer, fish to Cooking.
2. **Raw and unnoted.** Nothing drops noted. A trip ends when the pack is full, the same way it
   does for any other monster.
3. **Slower than the monsters it resembles.** Mossgrave drops more hides per kill than a green
   dragon. She also takes several times as long to kill, and respawns twice as slowly. Per hour, a
   boss is a worse farm than the ordinary version, and a better story.
4. **Uniques are sidegrades.** Every unique sits inside the range of existing gear at its level.
   It never beats the best item for that slot. It is armour for players who want to take less
   damage, not a damage upgrade. Making it costs a skill level and some materials, and gives that
   skill's XP.
5. **Mechanics are telegraphed.** Every special prints a warning, then waits two or three ticks.
   You can step out of it, pray against it, or bank the thing it targets. A player who reacts takes
   little or nothing.
6. **Every rate is a setting.** Max hits, drop rates and thresholds are declared in `plugin.json`.
   An operator can tune them without editing a script.

## At a glance

| boss | members | level | hp | respawn | always drops | unique (default rate) | made into |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Grizzlemaw | no | 52 | 90 | 72s | big bones, 2 raw bear meat | grizzled pelt (1/12) | grizzled cape, Crafting 28 |
| Gurgle | yes | 84 | 130 | 72s | big bones, 3-6 raw fish | river troll hood (1/16) | worn as dropped |
| the Forgebound | yes | 104 | 200 | 90s | 3-10 ore | forgebound core (1/20) | forgebound gauntlets, Smithing 60 |
| Mossgrave | yes | 142 | 250 | 120s | dragon bones, 2 green dragonhide | bog scale (1/20) | bogscale body, Crafting 63 |
| Kharzul | yes | 238 | 280 | 90s | see the README | ashen cape (1/24) | worn as dropped |

The kill times below are estimates. They assume a player at the level you would expect to meet
the boss, using the weapon style the boss is weak to. They include its specials and the walk to
the bank. Treat them as a sanity check, not a measurement.

## Grizzlemaw

A free-to-play bear in the woods west of Lumbridge, guarding two cubs. **The fight:** hurt a cub
and she comes for you. One swing in four is a maul. She rears up, and two ticks later hits anyone
within two tiles of her (max 12 by default). Step back and it misses.

| | Grizzlemaw | for reference |
| --- | --- | --- |
| combat | att 40, str 46, def 38, hp 90 | |
| kill | about 60s at 40 combat | |
| per kill | big bones (15 Prayer XP), 2 raw bear meat | |
| table | coins 40-160, a third bear meat, an uncut sapphire 1/16, an easy clue at 1/64 | |

**The unique.** A grizzled pelt, worked with a needle and thread at Crafting 28, gives 90 Crafting
XP and makes the **grizzled cape**: defence +3 stab, slash and crush, +1 magic, +3 ranged.

| cape | stab / slash / crush | magic | ranged |
| --- | --- | --- | --- |
| dyed cape | 1 (slash and crush) | - | 2 |
| **grizzled cape** | **3** | **1** | **3** |
| Cape of Legends (members) | 7 | 7 | 7 |

That makes it the best free-to-play cape. It is still well short of the members cape.

## Gurgle

A members river troll on the bank below the Seers' Village fishing spots. **The fight:**

- If you stand out of reach, he throws river stones (max 14). Protect from Missiles blocks them.
- One swing in five, if you carry raw fish, he snatches the best one and eats it, healing 12.
  Bank your catch before you fight him.

| | Gurgle | for reference |
| --- | --- | --- |
| combat | att 72, str 78, def 66, hp 130 | a troll is level 69, 90 hp |
| per kill | big bones, plus one catch: 4-6 trout, 3-5 salmon or 3-5 pike, all raw | |
| table | 20-60 feathers or 15-40 bait, coins 1/8, a medium clue at 1/48 | |

The catch is roughly a minute of fishing per kill, and it is something to cook.

**The unique: the river troll hood.** Defence +4 stab, +5 slash, +6 crush, +2 magic, +4 ranged,
+1 prayer. That is a little below the coif (4/6/8, +4 magic, +4 ranged) on every defence, with
+1 prayer where the coif has +2 ranged attack. It is a trophy with a small use, not an upgrade.

## The Forgebound

A members iron golem deep in the Dwarven Mine. Stab and slash barely mark it (stab defence 160,
slash 150). Crush (40) and magic (10) are the way in. **The fight:** one swing in four its seams
glow white-hot. Three ticks later the heat hits anyone within two tiles of it (max 18). Step back.

| | the Forgebound | for reference |
| --- | --- | --- |
| combat | att 85, str 92, def 115, hp 200 | |
| kill | about 2 minutes with a crush weapon, far longer with a sword | |
| per kill | one load of raw ore: 6-9 iron, 6-10 coal or 3-5 mithril | |
| also | adamantite ore 1/6, runite ore 1/96, a hard clue at 1/96 | |

Per hour that comes to about two minutes of mining. It is worth smelting, and nobody will retire
on it.

**The unique.** A forgebound core, two steel bars and a hammer at Smithing 60 give 150 Smithing XP
and make the **forgebound gauntlets**: defence +6 stab, slash and crush, +3 ranged, -2 magic
attack, Defence 40 to wear. Steel gauntlets give 8/9/7, so these are a little worse on every melee
stat. Neither has any attack or strength bonus.

## Mossgrave

A members bog wyrm among the green dragons of the deep Wilderness. She is force-multi, so a group
can fight her. **The fight:**

- **Bite.** Up close, as any dragon.
- **Dragonfire.** The same code as a green dragon's. An anti-dragon shield, Protect from Magic or
  an antifire potion turns it down in exactly the same way.
- **Miasma.** She marks the tile each nearby player stands on. Three ticks later it erupts on
  anyone still there: max 10, plus poison. Move.
- **Wyrmlings.** At half health, two wyrmlings hatch and fight for her. After that she uses the
  miasma more often. When she dies, her wyrmlings die with her.

| | Mossgrave | green dragon |
| --- | --- | --- |
| combat | att 105, str 108, def 100, hp 250 | att 68, str 68, def 68, hp 75 |
| respawn | 120s | 36s |
| kill | about 2-3 minutes | under 30s |
| per kill | dragon bones, 2 green dragonhides | dragon bones, 1 green dragonhide |
| table | a third hide 1/4, nature or law runes, coins, mithril kiteshield, adamant full helm; hard clue 1/48 | |

A green dragon run gives far more hides per hour than Mossgrave does. She is the more dangerous
fight, with the better table and the scale.

**The unique.** A bog scale stitched onto a green dragonhide body with a needle and thread, at
Crafting 63, gives 120 Crafting XP and makes the **bogscale body**. It has the same wear
requirements as the green body: 40 Ranged and 40 Defence, and Dragon Slayer.

| body | stab | slash | crush | magic | ranged | ranged attack |
| --- | --- | --- | --- | --- | --- | --- |
| green dragonhide | 40 | 32 | 45 | 20 | 40 | +15 |
| **bogscale** | **44** | **36** | **49** | **24** | **44** | **+15** |
| blue dragonhide | 45 | 37 | 50 | 30 | 45 | +20 |

It sits between green and blue on armour, with the green body's ranged bonus. It costs a green
body, a scale and a level 63 Crafting step.

## Woodcutting: timber

`timber` is a skill change rather than a boss, and the proof that a plugin can change an upstream
script and config without forking them.

| change | upstream | timber default |
| --- | --- | --- |
| maple success chance, rune axe (level 1 / 99, out of 256) | 28 / 87 | 35 / 109 |
| a normal tree falls after each log with chance | 1 | 1 in 4 (`normal_fell_chance`) |
| a felled hardwood tree leaves one extra log with chance | - | 1 in 4 (`windfall_chance`) |

The maple success chance goes up by about a quarter at every axe tier, which makes maples a
quicker step between willows and yews. Normal trees no longer fall after every log, so the first few levels
are less walking and more cutting. The windfall is a small reward for felling a tree, at most one
log per tree. These are XP changes, not money: maple logs and normal logs stay cheap.
