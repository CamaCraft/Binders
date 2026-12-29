# Binders

A client-side Forge mod for Minecraft 1.20.1 that shows important keybinds on the screen. Pack and map makers choose which keys to show and when.

## Features

- Each entry shows a key, a label and an item icon.
- Entries appear when they matter, such as while flying, holding an item or looking at a block.
- An entry can disappear once the player has pressed its key a few times.
- The key shown is always the one the player has set.
- Keys managed by [No Conflict](https://github.com/CamaCraft/NoConflict) show how to reach them, such as `[Hold G]`.

## Installation

Binders needs Forge 47.4 or later and [Camafy](https://github.com/CamaCraft/Camafy) 0.1.0 or later. Put both jars in the client's `mods` folder. Servers don't need them.

## Adding keybinds

Edit `config/binders/binders_definitions.json`, then run `/binders reload`. `/binders dump` writes the ID of every keybind to `latest.log`.

```json
[
  {
    "keyBinding": "key.jump",
    "label": "Jump",
    "iconItem": "minecraft:feather",
    "context": "always",
    "color": "#FFFFFF",
    "scale": 1.0,
    "maxPresses": 5
  }
]
```

| Field | What it does |
| --- | --- |
| `context` | When the entry shows. Separate several contexts with commas. |
| `contextLogic` | `OR` needs one of the contexts, `AND` needs all of them. Default: `OR`. |
| `maxPresses` | Hides the entry after this many presses outside of menus. `-1` never hides it. |
| `resetOnLog` | `true` counts from zero each time the player joins. |
| `showLabel` | `false` shows only the key. |
| `dynamicIcon` | `true` shows the item or block the context is about. |
| `isRegex` | `true` reads `keyBinding` and the IDs in `context` as regular expressions. `keyIsRegex` and `contextIsRegex` do it for one of them. |
| `id` | A fixed name, so the press count survives a new label. |

A regex can match many keys at once. The label `{auto}` then shows each key's own name.

Contexts:

- `always`, `flying`, `creative`, `survival`, `sneaking`, `sprinting`, `swimming`, `on_ground`, `riding`, `raining`, `thundering`
- `holding:<item>`, `holding_main:<item>`, `holding_off:<item>`
- `wearing_head:<item>`, `wearing_chest:<item>`, `wearing_legs:<item>`, `wearing_feet:<item>`
- `looking_at_block:<block>`, `looking_at_tag:<block tag>`, `looking_at_entity:<entity>`
- `dimension:<id>`, `biome:<id>`, `health_below:<number>`, `hunger_below:<number>`

`*` stands for any item, block or entity. Health and hunger go from 0 to 20.

## Configuration

`config/binders-client.toml` sets where the list sits and how it fades. The "Binders Overlay" button in the Controls screen hides it.

## For developers

To add an entry from a mod, implement `net.cama.binders.api.IBinder` and pass it to `BinderRegistry.register`. Do this on the client, in `FMLClientSetupEvent` with `enqueueWork`. `BinderRegistry.unregister` removes it by ID.

You need Java 17 to build. Run `./gradlew publishToMavenLocal` in Camafy first, then `./gradlew build` here.

## License

GPL-3.0, see [LICENSE.txt](LICENSE.txt).
