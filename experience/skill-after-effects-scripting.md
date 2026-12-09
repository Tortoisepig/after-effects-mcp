# After Effects Scripting 經驗庫

## 🔧 文字分行多字重多字級自動化與 characterRange 結束索引陷阱
**日期：** 2026-10-29
**技能：** after-effects-scripting
**情境：** 批次更新時間軸所有歷屆人物文字圖層，將第一行人名設為 Bold 80pt，第二行年份任職設為 Medium 50pt，中途出現末尾 4 個字未被套用樣式的問題。
**解法：**
- 檢查 `CharacterRange` 物件屬性發現其內部為 `characterStart` 與 `characterEnd`。
- 原程式碼誤寫為 `td.characterRange(newlineIdx + 1, yearLength)`，導致第 11~15 字元（如 `87任職`、`94任職`）被排除在選取範圍外。
- 修正為 `td.characterRange(newlineIdx + 1, td.text.length)` 即可全字串覆蓋至結尾。
- 透過 ExtendScript Bridge IPC，在檔案傳輸時使用 UTF-8 編碼確保繁體中文無亂碼。
**關鍵檔案/路徑：**
- src/scripts/mcp-bridge-auto.jsx
- build/scripts/mcp-bridge-auto.jsx
- C:\Users\garry\Documents\ae-mcp-bridge\ae_command.json
**keywords：** after-effects, extendscript, characterRange, textDocument, fontSize, fontStyle, typography, mcp-bridge

## 🔧 AE 2026 出現重複 mcp-bridge-auto 面板與 ScriptUI 安裝路徑衝突
**日期：** 2026-12-09
**技能：** after-effects-scripting
**情境：** After Effects 2026 的 Window 選單出現多個 `mcp-bridge-auto.jsx` 項目，且多個面板實例同時輪詢同一個 `#targetengine "ae_mcp_bridge"` 造成指令搶奪與版本混亂；同時部署到 `C:\Program Files\Adobe\...` 時遇到權限不足。
**解法：**
- 檢查並清除 `AppData\Roaming\Adobe\After Effects\26.0\Scripts\ScriptUI Panels\` 與 `26.3\Scripts\ScriptUI Panels\` 底下的舊版重複副本，統一只保留系統目錄 `C:\Program Files\Adobe\Adobe After Effects 2026\Support Files\Scripts\ScriptUI Panels\mcp-bridge-auto.jsx`。
- 更新系統目錄內的腳本時，須以「系統管理員身分執行」`copy_to_ae.bat`，不可直接由一般權限終端複製。
- AE 2025+ 從 Window 選單啟動 `new Window("palette")` 腳本時，會同時產生一個空白的可停靠分頁與一個浮動視窗；關閉空白分頁、保留浮動視窗即可正常運作。
**關鍵檔案/路徑：**
- src/scripts/mcp-bridge-auto.jsx
- copy_to_ae.bat
- C:\Program Files\Adobe\Adobe After Effects 2026\Support Files\Scripts\ScriptUI Panels\mcp-bridge-auto.jsx
**keywords：** after-effects, ae-2026, scriptui-panels, duplicate-panel, targetengine, copy_to_ae, permissions

## 🔧 mcp-bridge-auto.jsx 升級：compId 精準定位、巢狀屬性路徑、runScript 與動態右對齊 Expression
**日期：** 2026-12-09
**技能：** after-effects-scripting
**情境：** 專案 `OP` 內有 12 個同結構的 `Lower Thirds 02 Flat*`（內含同名子合成 `Lower Thirds 02 Flat [P]`）與 12 個 `_PHOTO_SHOWCASE_TEMPLATE`，需要：(1) 全部色彩控制項連結至 `OP` 的 `CONTROL` Effect；(2) 將各子合成左對齊大標題上方的 `Text 01` 依實際標題寬度動態移至右上角並微凸出；(3) 支援背景 Precomp 檢視與單一 UndoGroup 批次腳本執行。
**解法：**
- 在 `src/scripts/mcp-bridge-auto.jsx` 新增 `getItemFolderPath`、全指令支援 `compId` 優先查詢、`listCompositions` 回傳 `activeCompId` 與 `folderPath`、`getLayerInfo` 支援背景 Precomp（含 `isPrecomp`/`sourceCompId`/`sourceCompName`/`text`）、`openComposition`、`resolveLayerProperty`（支援 `>` 巢狀屬性路徑如 `Effects > Box 03 Color > Color`）、`runScript`（自動注入 helper 並以單一 `UndoGroup` 包裹），以及修復 `autoRunCheckbox.onClick` 輪詢開關。
- 透過 `runScript` 批次遍歷 `OP` 實際使用的 12 個 `Lower Thirds 02 Flat*` 與 12 個 `_PHOTO_SHOWCASE_TEMPLATE`，自動補加缺少的 `ADBE Fill` 並寫入對應 Expression。
- 對 `Lower Thirds 02 Flat [P]` 的 `layer(2)`（`Title 03`）改寫 `Position` Expression，結合 `layer(10)`（`Text Box 02`）與 `layer(4)`（`Text 01`）在 `t=2` 秒時的 `sourceRectAtTime(2, false)` 寬度及 `layer(5)` `Box Width` 與 `+100px` 偏移，達成依標題長度自適應右上角微凸對齊。
**關鍵檔案/路徑：**
- src/scripts/mcp-bridge-auto.jsx
- build/scripts/mcp-bridge-auto.jsx
- C:\Users\garry\Documents\ae-mcp-bridge\ae_command.json
- C:\Users\garry\Documents\ae-mcp-bridge\ae_mcp_result.json
**keywords：** after-effects, mcp-bridge, compId, precomp, runScript, resolveLayerProperty, expression, sourceRectAtTime, batch-automation


