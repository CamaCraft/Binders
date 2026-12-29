# Changelog

## [1.1.0, second build] — 2026-11-15

### Changed

- Binders now needs Camafy on the client.
- `color` also takes `#RGB` and `#AARRGGBB`. An invalid color is drawn white.
- The license is now GPL-3.0 instead of MIT.

### Fixed

- A key press no longer counts twice when No Conflict manages the key.

## [1.1.0] — 2026-07-18

### Added

- Support for No Conflict. A key it manages shows how to reach it: `[G]`, `[Hold G]` or `[G (menu)]`.
- New definition fields `id`, `keyIsRegex` and `contextIsRegex`. New API methods `BinderRegistry.unregister` and `IBinder.shouldTrackPresses`.

### Fixed

- A mistake in a JSON file no longer crashes the game. It is written to the log.
- The list fades smoothly and centers properly. Its button in the Controls screen is no longer cut off.

## [1.0.1] and earlier

- First releases: keybinds on the screen from a JSON file, with contexts, icons, press limits and the `/binders` commands.
