# 04SecondAge

Plugins for [Lost City](https://github.com/LostCityRS/Server) at revision **289**.

A proof of concept for content that installs alongside the game rather than being forked into it.
Each plugin is self-contained, carries no server-specific ids, and ships no game assets taken from a cache.

## Installing

Requires the plugin tooling from [Zanaris-rs/Engine-TS](https://github.com/Zanaris-rs/Engine-TS)
on branch `289-plugin`. `gull_isle` needs plugin API 1.3, `gurgle`, `mossgrave` and
`dragon_scimitar` need 1.2, `timber` needs 1.1, and the others need 1.0 or later.

```sh
cd engine
npx tsx tools/plugins/Install.ts https://github.com/Zanaris-rs/04SecondAge
npx tsx tools/plugins/SyncPluginPacks.ts
npx tsx tools/plugins/VerifyPluginPacks.ts
npm run build
```

Add `--plugin <name>` to install just one.

## What's here

| plugin | what it demonstrates |
| --- | --- |
| `dragon_scimitar` | an item: imported models, `iop2` wield, an attack-level gate |
| `ghost_chest` | scenery: a two-state loc with `oploc` scripts and `loc_change` |
| `kharzul` | a boss: Kharzul, the Ash Fiend, in the Demonic Ruins. Two phases, minions, telegraphed attacks, drops on core demons via the `npc_death` hook |
| `grizzlemaw` | a free-to-play boss: a she-bear west of Lumbridge whose cubs call her into the fight. Her pelt becomes a cape at Crafting 28 |
| `gurgle` | a river troll who throws stones at range and eats raw fish from your pack to heal. He drops fish to cook, and one kill in 16 a hood, a later revision's model, relabelled for this one |
| `forgebound` | an iron golem in the Dwarven Mine that shrugs off blades. It drops ore, and its core becomes gauntlets at Smithing 60 |
| `mossgrave` | a bog wyrm among the Wilderness green dragons: dragonfire, a poison miasma and wyrmlings. Drops hides, and a scale for a dragonhide body at Crafting 63, also a later revision's model |
| `gull_isle` | the map: an island in nine new map squares, reached by a rowing boat that a map patch puts on the Port Sarim beach, with a sou'wester whose model was made from scratch (API 1.3) |
| `timber` | a skill change: Woodcutting retuned by overriding one upstream script and patching one upstream config (API 1.1) |

The numbers behind the bosses, and the rules they are held to, are in [BALANCE.md](BALANCE.md).

The dragon scimitar shipped with Monkey Madness in December 2004 but is absent from the January
2005 cache this revision preserves, so it is a real gap rather than an invention.

## How a plugin is put together

```
plugins/<name>/
    plugin.json      identity, target revision and API, settings, spawns, asset sources
    plugin.pack      the ids it needs, as symbols
    configs/*.obj    .loc, .npc, ... game configs
    scripts/*.rs2    triggers and behaviour
```

**No ids.** `plugin.pack` says `auto`, not a number:

```
obj   auto dragon_scimitar
model auto plugin_dragon_scimitar
```

A fixed id is a fact about one server, not about the plugin, so hardcoding one guarantees a
collision with whatever else the installer has. The installing server assigns from a reserved
range and pins the choice, so an id never moves once given - ids reach player saves, and a
reshuffle silently rewrites what people own.

**No extracted assets.** Models taken from the game are declared, not shipped:

```json
"assets": [
    { "from": "377-wip", "model": "models/obj/obj_dragon_scimitar.ob2", "as": "plugin_dragon_scimitar" }
]
```

The installer copies them out of your own content checkout. A plugin is a recipe, so nothing
extracted from a cache is redistributed here.

A model the plugin's authors made is different: it ships in the plugin's `models/` folder and is
listed under `models` in `plugin.json`, and the installer moves it into place (API 1.3).
gull_isle's sou'wester is one, built in code by the engine's `tools/plugins/examples/SouWester.ts`.

A worn item or a dialogue head is *rigged*: its vertices carry labels that tie them to animation
groups, and Jagex renumbered those groups between revisions. Such an asset says which skeleton it
belongs to, and the installer relabels it onto this revision's as it copies it (API 1.2):

```json
{ "from": "377-wip", "model": "models/obj/obj_ham_hood_manwear.ob2", "as": "plugin_river_troll_hood_manwear", "rig": "human" }
```

`rig` is `human` for anything on the player's body and `chathead` for a dialogue head. The label map
is learned from the models both revisions share, and checked by a test that relabels two 377 models
and gets 289's own coif and gloves back byte for byte.

**A target revision.** `"revision": 289` is enforced at install. Ids are per-revision - npc and loc
both move between 289 and 377 - so a plugin used on the wrong one would not fail cleanly, it would
*half-work*, with content resolving to whatever now occupies those ids.

**A target API.** `"api": "^1.0"` says which plugin API the plugin was written for. A server
outside that range refuses it at verification. The API is specified in
[PLUGIN_API.md](https://github.com/Zanaris-rs/Engine-TS/blob/289-plugin/PLUGIN_API.md).

**Settings and spawns.** A plugin declares the numbers an operator may want to tune, and where its
npcs stand, rather than hardcoding either. `kharzul` is the worked example of both.

## Kharzul, the Ash Fiend

A level 238 demon in the Demonic Ruins, at level 46 Wilderness. He is force-multi, so a
group can fight him wherever he stands.

- **Melee**: up close, as any demon.
- **Fire volley**: a fire wave at everyone within 10 tiles. Protect from Magic blocks it.
- **Ash fall**: marks the tile under each nearby player. Three ticks later it lands on anyone
  still standing there. Move. An **ashen sigil** in your inventory halves it.
- **Enrage**: at half health he roars and releases two cinder spawn. They never fight back. They
  drift to him and heal him if they arrive. Kill them first. After this he swings faster and
  favours the ash fall.

Greater and black demons drop the ashen sigil, at 1 in 128 by default. Kharzul drops the ashen
cape at 1 in 24, plus a rune-tier table and a hard clue chance. Your kill count is kept.

| setting | default | |
| --- | --- | --- |
| `enrage_percent` | 50 | the share of his hitpoints at which he enrages |
| `spawn_heal` | 25 | hitpoints a cinder spawn restores |
| `volley_maxhit` | 28 | fire volley max hit |
| `ashfall_maxhit` | 32 | ash fall max hit |
| `cape_drop_rate` | 24 | 1 in this many kills |
| `sigil_drop_rate` | 128 | 1 in this many greater or black demon kills |

Staff commands on a non-production world: `::~kharzul` (his hitpoints, phase and mode, and your
kill count), `::~kharzul_next 1|2|3` (force melee, volley or ash fall next), `::~kharzul_summon`.

## Changing upstream content: timber

API 1.0 plugins can only add things. API 1.1 lets a plugin change what is already there, and
`timber` uses that to retune Woodcutting:

- **A script override.** `plugin.json` names the upstream script it replaces, with a hash of the
  upstream text: `"overrides": { "[label,get_logs]": "5bfcad4105" }`. The plugin's own
  `[label,get_logs]` is compiled in its place. If upstream changes that script, the hash stops
  matching and verification fails. A plugin never silently overrides code it hasn't seen.
- **A config patch.** `configs/maple.patch` lists the lines it removes and adds in
  `maple_tree_table`. If one of those lines changes upstream, the build stops.
- **Loc spawns.** Two extra maples near Seers' Village, declared in `plugin.json`, fell and grow back
  like any other tree.

Woodcutting is the worked example. The same three tools reach every skill.

## Known limits

- **An imported npc still needs re-rigging by hand.** `rig` covers the player's body and dialogue
  heads, whose skeletons are shared across hundreds of models. An npc's skeleton is its own, so
  there is nothing to learn its renumbering from. The tooling warns on import.
- **npc ids are scarce at 289** - the type is an 11-bit field, leaving a few hundred ids in total
  across every plugin on a server. Objects, scenery and varbits are effectively unlimited.
- **Plugin locs are not drawn on the minimap.** The client draws its map icons from its own copy
  of the map, so it does not know about them.
- **Item-on-item has one direction per pair.** Each item-on-item script belongs to one item. Where
  upstream already owns a tool's script (the needle, the hammer), a plugin must put its script on
  its own item. You use the needle on the pelt, not the pelt on the needle.
- **Custom animation frames are not supported**, because frame ids must stay dense and cannot use
  a reserved range.

## Licence

MIT for the plugin sources, including the models the authors made. Game assets are not included; the installer fetches them from your own
copy of the [content repository](https://github.com/LostCityRS/Content), whose assets remain the
intellectual property of Jagex Ltd.
