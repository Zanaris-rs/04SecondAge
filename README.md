# 04SecondAge

Plugins for [Lost City](https://github.com/LostCityRS/Server) at revision **289**.

A proof of concept for content that installs alongside the game rather than being forked into it.
Each plugin is self-contained, carries no server-specific ids, and ships no game assets.

## Installing

Requires the plugin tooling from [Zanaris-rs/Engine-TS](https://github.com/Zanaris-rs/Engine-TS)
on branch `289-plugin`.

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

The dragon scimitar shipped with Monkey Madness in December 2004 but is absent from the January
2005 cache this revision preserves, so it is a real gap rather than an invention.

## How a plugin is put together

```
plugins/<name>/
    plugin.json      identity, target revision, dependencies, asset sources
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

**No assets.** Models are declared, not shipped:

```json
"assets": [
    { "from": "377-wip", "model": "models/obj/obj_dragon_scimitar.ob2", "as": "plugin_dragon_scimitar" }
]
```

The installer copies them out of your own content checkout. A plugin is a recipe, so nothing
extracted from a cache is redistributed here.

**A target revision.** `"revision": 289` is enforced at install. Ids are per-revision - npc and loc
both move between 289 and 377 - so a plugin used on the wrong one would not fail cleanly, it would
*half-work*, with content resolving to whatever now occupies those ids.

## Known limits

- **Rigged models do not port between revisions.** Vertex and face labels are reassigned per
  model, so an imported humanoid deforms when animated. A model bound to few label groups, like a
  weapon held in one hand, is usually fine. The tooling warns on import.
- **npc ids are scarce at 289** - the type is an 11-bit field, leaving a few hundred ids in total
  across every plugin on a server. Objects, scenery and varbits are effectively unlimited.
- **Custom animation frames are not supported**, because frame ids must stay dense and cannot use
  a reserved range.

## Licence

MIT for the plugin sources. Game assets are not included; the installer fetches them from your own
copy of the [content repository](https://github.com/LostCityRS/Content), whose assets remain the
intellectual property of Jagex Ltd.
