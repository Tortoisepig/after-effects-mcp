# After Effects 自動化與 ExtendScript 最佳實踐

## 🔧 After Effects ExtendScript 文字分行樣式控制與字元範圍 (characterRange) 排版最佳實踐
**日期：** 2026-10-29
**情境：** 在 After Effects 單一文字圖層中對不同行（如人名與年份）套用不同字級與字重（例如第一行 Bold 80pt，第二行 Medium 50pt）。
**最佳實踐：**
- **characterRange 參數陷阱**：`td.characterRange(start, end)` 的第二個參數是「結束字元索引（End Index）」，而非「字元長度（Length）」。若要選取至文字結尾，必須傳入 `td.text.length`（例如 `td.characterRange(newlineIdx + 1, td.text.length)`），若誤傳長度會導致結尾字元遺漏未套用樣式。
- **視覺縮放 (Scale) vs 字級 (fontSize)**：在 AE 預覽視窗中使用滑鼠拖拉文字外框，改動的是圖層的 `Transform > Scale`，而非 Character 面板的 `fontSize`。自動化統一文字外觀時，必須先確認各圖層的 Scale 是否為 100%，避免產生視覺大小與屬性不一致的錯覺。
- **分行字元識別**：AE TextDocument 內部分行字元標準為 `\r` (Carriage Return)，部分情況可能包含 `\n`，分割與搜尋換行時建議以 `indexOf('\r')` 為主並 fallback `indexOf('\n')`。
- **UndoGroup 事務包裹**：批次修改多個圖層或文字屬性時，務必使用 `app.beginUndoGroup("...")` 與 `app.endUndoGroup()` 包裹，以便使用者在 AE 介面能單鍵 (Ctrl+Z) 完整復原。

## 🔧 AE MCP Bridge 進階控制、同名 Precomp 隔離與批次自動化最佳實踐
**日期：** 2026-12-09
**情境：** 處理大型商業專案（含多個同名 Precomp，如數十個 `Lower Thirds 02 Flat [P]`、`_PHOTO_SHOWCASE_TEMPLATE`）並進行批次 Expression 連結、背景 Precomp 檢視與畫面匯出。
**最佳實踐：**
- **永遠優先使用唯一 `compId` 定位合成**：`app.project.items` 常包含多個同名的 Precomp（例如多個複製出來的模板子合成）。`findComp(compName, compId)` 應優先比對 `item.id === compId`，並搭配 `getItemFolderPath(item)` 回傳專案資料夾路徑，避免僅靠名稱改錯目標。
- **不切換前景即可檢查背景 Precomp**：透過 `getLayerInfo({ compId })` 直接讀取背景 Precomp 的圖層結構、來源合成（`isPrecomp` / `sourceCompId` / `sourceCompName`）與文字內容，僅在需要畫面檢視時才呼叫 `openComposition`（`comp.openInViewer()`）。
- **巢狀屬性路徑與單一 UndoGroup 批次腳本**：
  - `setLayerExpression` 支援 `>` 分隔的巢狀屬性路徑解析（例如 `Effects > Box 03 Color > Color`），並依序 fallback `matchName` 與 `property(part)`。
  - 複雜的批次結構操作（如自動檢查並補加 `ADBE Fill`、跨多層 Shape Layer 批次寫入 Expression）應透過 `runScript` 在單一 `app.beginUndoGroup` / `app.endUndoGroup` 內執行，兼具效能與單鍵復原。
- **`sourceRectAtTime` 動態右對齊避免循環依賴**：在 AEJuice 類型的 Lower Thirds 模板中（如 `Text 01` 父層為 `Title 03`，`Text Box 01` 位置又參考 `Title 03` 或 `Text 01`），若需依底層不同長度的大標題動態將次標題對齊右上角，應改寫容器 Null（如 `Title 03`）的 `Position` Expression，並以 `sourceRectAtTime(2, false)` 讀取展開完成後的文字寬度加上 `Box Width` 補償，即可同時保留 `Text 01` 原有的進出場動畫關鍵影格且不觸發循環依賴。
- **`comp.saveFrameToPng(time, file)` 非同步寫檔注意**：ExtendScript 的 `saveFrameToPng` 為非同步執行，呼叫返回當下 `outFile.exists` 可能仍為 `false`（實際落盤約需 0.5–2 秒），外部流程讀取輸出 PNG 前須短暫輪詢等待檔案大小穩定。


