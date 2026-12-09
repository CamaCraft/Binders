# Binders

A client-side mod for Forge 1.20.1 that puts chosen keybinds on the screen, with an icon and a label, when they matter: a pack maker or a map maker names the keybinds in a JSON file and says when each shows (always, while flying, while holding a sword, in the Nether, when looking at a chest...). A binder can hide after the key was pressed enough times, so new players are guided and old ones are left alone. The keybinds shown follow remapping, so the display is always the key in force.

**Requires:** Minecraft 1.20.1, Forge 47.4+, Camafy 0.1.0+ (client). Client side only: a server needs nothing. **Optional:** No Conflict (a keybind it routes shows its real key and how it is reached).

## Install

The jar in the client's `mods`, Camafy beside it. The definitions are `config/binders/binders_definitions.json`; press counts go to `config/binders/binders_stats.json`.

## Features

### On-screen keybinds
Each binder draws its key, an item icon and a label at a place on the screen, with a colour, a scale and an animation. One definition with a regex `keyBinding` makes one binder per matching key (`"label": "{auto}"` takes each key's own name). `"dynamicIcon": true` shows the item that made the context true (the sword you hold).

### Contexts: when a binder shows
`context` lists conditions separated by commas, joined by `contextLogic` (`OR`, the default, or `AND`):
- `always`, `flying`, `creative`, `survival`, `sneaking`, `sprinting`, `swimming`, `on_ground`, `riding`, `raining`, `thundering`
- `holding:<item>`, `holding_main:<item>`, `holding_off:<item>`; `wearing_head|chest|legs|feet:<item>`
- `dimension:<id>`, `biome:<id>`, `health_below:<n>` (half hearts), `hunger_below:<n>`
- `looking_at_block:<id>`, `looking_at_entity:<id>`, `looking_at_tag:<tag>`
- `*`, `any` or `*:*` as a wildcard for an item, block or entity; regexes with `"isRegex": true` (both the key and the ids), or `keyIsRegex` / `contextIsRegex` for one of them.

### Press counting
`maxPresses` (0 or more) hides the binder after that many presses, counted while no screen is open and kept across sessions in `binders_stats.json`; `"resetOnLog": true` counts per session. Give a binder an `"id"` so its count survives a renamed label.

### No Conflict
A keybind that No Conflict routes shows its real physical key instead of "Not Bound", and how it is reached: `[G]` for the tap selection, `[Hold G]` for the hold selection, `[G (menu)]` when it is picked from the radial menu. One physical press counts once even when the keybind is both the tap and the hold selection.

## Configuration

`config/binders/binders_definitions.json`, a list of definitions:

```json
{
  "keyBinding": "key.jump",
  "label": "Jump",
  "iconItem": "minecraft:feather",
  "context": "always",
  "contextLogic": "OR",
  "color": "#FFFFFF",
  "scale": 1.0,
  "showLabel": true,
  "maxPresses": -1,
  "resetOnLog": false,
  "isRegex": false,
  "dynamicIcon": false
}
```

Optional: `id`, `keyIsRegex`, `contextIsRegex`. `color` takes `#RRGGBB`, the shorthand `#RGB` or `#AARRGGBB` (the alpha is ignored); anything else is drawn white with a warning in the log. A malformed file is logged and loads nothing (it is never overwritten); a duplicate definition or an unknown item id is logged and skipped. `/binders dump` lists every keybind id in `latest.log` to pick from.

### Client settings

`config/binders-client.toml`, section `[general]`:

| Key | Default | What it does |
| --- | --- | --- |
| `showOverlay` | `true` | Shows or hides the whole list. The "Binders Overlay: ON/OFF" button at the top right of the Controls screen flips it. |
| `anchor` | `BOTTOM_RIGHT` | Where the list sits: `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_RIGHT`, `CENTER_LEFT`, `CENTER_RIGHT`. |
| `offsetX`, `offsetY` | `-10`, `-20` | Moves the list from its anchor, in GUI pixels. |
| `easing` | `EASE_OUT_BACK` | The fade's curve (`LINEAR`, the `EASE_IN_` / `EASE_OUT_` / `EASE_IN_OUT_` families, `..._BACK`, `..._ELASTIC`). |

## Commands

| Command | What it does |
| --- | --- |
| `/binders dump` | Writes every keybind id to `latest.log`. |
| `/binders reload` | Reads the definitions again without restarting. |

## Building

`./gradlew build` (Java 17, Forge 1.20.1) with Camafy published to mavenLocal first; the jar lands in `build/libs`. The version history is `changelog.md`; `AUDIT.md` holds the code audit its 1.1.0 fixes refer to.

## Licence

GPL-3.0 (`LICENSE.txt`).
