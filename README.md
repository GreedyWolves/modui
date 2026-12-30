# ModUi

Source library with a settings window for Vintage Story client mods (1.22.x): side menu with a search field, scrolled list of settings, switches and choices, movable and resizable window.

It is not a mod and players don't install it. Each mod keeps its own copy of the files.

## Use

1. Copy `src/*.cs` to `src/lib/` in the mod, without changes. To update, replace the files.
2. Create a `UiWindow` with a `UiWindowSpec`: the texts, the pages with their settings (`UiSetting.Switch`, `UiSetting.Choice`) and the window placement. The mod reads and saves the values itself.

The files avoid what the game's mod compiler has no references for (e.g. `System.Text.RegularExpressions`).

## License

MIT
