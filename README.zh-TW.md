# riserbot-ui-common

[English](README.md) | 繁體中文

RiserBot 的 Pi UI 與桌面端共用的 UI 資源：配色、圖示表、字型和一個 C++ 標頭檔。這裡沒有東西需要編譯。

[riserbot-frontend](https://github.com/the-riser-bot/riserbot-frontend) 和 [riserbot-desktop](https://github.com/the-riser-bot/riserbot-desktop) 以 git submodule `external/ui-common` 引用它。

## 內容

| 路徑 | 說明 |
|---|---|
| `src/Singleton.h` | `RB_SINGLETON`：QML 與 C++ 共用同一個實例 |
| `qml/Palette.js` | Material 3 配色，九種強調色，深色與淺色（自動產生） |
| `qml/IconGlyphs.js` | 程式內的圖示名稱對應字型字符（自動產生） |
| `fonts/GoogleSansFlex.ttf` | UI 字型 |
| `fonts/MaterialSymbolsRounded.ttf` | 圖示字型，只含用到的字符（自動產生） |
| `fonts/licenses/` | 字型授權全文 |
| `scripts/` | 產生器，以及 `icons.json`（圖示名稱對應 Material Symbols 名稱） |

## 字型授權

| 字型 | 授權 | 全文 |
|---|---|---|
| Google Sans Flex | SIL Open Font License 1.1 | [`GoogleSansFlex_OFL.txt`](fonts/licenses/GoogleSansFlex_OFL.txt) |
| Material Symbols Rounded | Apache License 2.0 | [`MaterialSymbols_Apache2_LICENSE.txt`](fonts/licenses/MaterialSymbols_Apache2_LICENSE.txt) |

程式若附上這些字型，必須一併附上授權全文。

## 重新產生

自動產生的檔案不要手動修改。以下指令在 repo 根目錄執行。

配色（`qml/Palette.js`）：
```bash
python -m pip install materialyoucolor
python scripts/gen_palette.py
```

圖示（`qml/IconGlyphs.js` 與 `fonts/MaterialSymbolsRounded.ttf`）：

1. 在 `scripts/icons.json` 新增或修改項目。
2. 從 [google/material-design-icons](https://github.com/google/material-design-icons) 的 `variablefont/` 資料夾下載一次：
   - `MaterialSymbolsRounded[FILL,GRAD,opsz,wght].ttf`，存成 `build/_dl/MSR.ttf`
   - `MaterialSymbolsRounded[FILL,GRAD,opsz,wght].codepoints`，存成 `build/_dl/MSR.codepoints`
3. 執行：
   ```bash
   python -m pip install fonttools
   python scripts/gen_icons.py
   ```

圖示名稱也會透過協定傳送（[riserbot-contracts](https://github.com/the-riser-bot/riserbot-contracts) 裡快速啟動的 `icon` 欄位），改名或刪除會同時影響兩邊。

## 套用修改

在這裡 commit 後，到各個程式 repo 執行：
```bash
git submodule update --remote external/ui-common
git add external/ui-common
```
