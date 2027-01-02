# ModUi

Source library with a settings window for Vintage Story client mods (1.22.x): side menu with a search field, scrolled list of settings, switches and choices, movable and resizable window.

It is not a mod and players don't install it. Each mod keeps its own copy of the files.

## Use

1. Copy `src/*.cs` to `src/lib/` in the mod, without changes. To update, replace the files.
2. Create a `UiSettingsWindow` with a `UiWindowSpec`: the texts, the pages with their settings (`UiSetting.Switch`, `UiSetting.Choice`) and the window placement. The mod reads and saves the values itself.

### One window for several mods

Mods with the same `Family` share one window: each has its own group of pages in the side menu and its own hotkey, which opens the window on its pages. The mods don't depend on each other; a mod alone simply has its own window. To join:

- in `UiWindowSpec`, set `Id` (the mod id), `Family`, and `Order` (place in the menu, different in every mod). The name in the menu is the title of the window, or `Group` if set;
- add `public object SharedSettings() => window?.Share();` to the mod's `ModSystem`, where `window` is the `UiSettingsWindow`.

`Family = "greedywolves"` is for the mods published in this organization; use your own name for yours. Without a `Family` the window is never shared.

The files avoid what the game's mod compiler has no references for (e.g. `System.Text.RegularExpressions`).

## License

MIT
