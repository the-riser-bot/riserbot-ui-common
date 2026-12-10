# riserbot-ui-common

[English](README.md) | [繁體中文](README.zh-TW.md)

UI assets shared by the RiserBot Pi UI and desktop app: colour palette, icon table, fonts and one C++ header. There is nothing to build here.

It is consumed as the git submodule `external/ui-common` by [riserbot-frontend](https://github.com/the-riser-bot/riserbot-frontend) and [riserbot-desktop](https://github.com/the-riser-bot/riserbot-desktop).

## Contents

| Path | Description |
|---|---|
| `src/Singleton.h` | `RB_SINGLETON`: one instance shared by QML and C++ |
| `qml/Palette.js` | Material 3 colour roles, nine accents, dark and light (generated) |
| `qml/IconGlyphs.js` | App icon name to font glyph (generated) |
| `fonts/GoogleSansFlex.ttf` | UI font |
| `fonts/MaterialSymbolsRounded.ttf` | Icon font, only the used glyphs (generated) |
| `fonts/licenses/` | Font licence texts |
| `scripts/` | Generators, and `icons.json` (app icon name to Material Symbols name) |

## Font licences

| Font | Licence | Text |
|---|---|---|
| Google Sans Flex | SIL Open Font License 1.1 | [`GoogleSansFlex_OFL.txt`](fonts/licenses/GoogleSansFlex_OFL.txt) |
| Material Symbols Rounded | Apache License 2.0 | [`MaterialSymbols_Apache2_LICENSE.txt`](fonts/licenses/MaterialSymbols_Apache2_LICENSE.txt) |

An app that ships these fonts must ship the licence text with them.

## Regenerating

Do not edit generated files by hand. Run these from the repo root.

Colour palette (`qml/Palette.js`):
```bash
python -m pip install materialyoucolor
python scripts/gen_palette.py
```

Icons (`qml/IconGlyphs.js` and `fonts/MaterialSymbolsRounded.ttf`):

1. Add or change an entry in `scripts/icons.json`.
2. Download once from [google/material-design-icons](https://github.com/google/material-design-icons), folder `variablefont/`:
   - `MaterialSymbolsRounded[FILL,GRAD,opsz,wght].ttf`, save as `build/_dl/MSR.ttf`
   - `MaterialSymbolsRounded[FILL,GRAD,opsz,wght].codepoints`, save as `build/_dl/MSR.codepoints`
3. Run:
   ```bash
   python -m pip install fonttools
   python scripts/gen_icons.py
   ```

Icon names are also sent over the protocol (the quick-launch `icon` field in [riserbot-contracts](https://github.com/the-riser-bot/riserbot-contracts)), so renaming or removing one affects both apps.

## Using a change

Commit here, then in each app:
```bash
git submodule update --remote external/ui-common
git add external/ui-common
```
