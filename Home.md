# 山寨帳房

《塔防山賊模擬器》的繁體中文存檔修改器。使用瀏覽器讀取 `.dat`，修改後匯出副本；存檔全程在本機處理。

**[開啟修改器](https://bandit.jakeuj.com/)** · [操作教學](操作教學) · [常見問題](常見問題)

## 第一次使用

1. 開啟修改器，選取要修改的遊戲進度 `.dat`。
2. 下載原檔備份，依需要修改並檢視變更。
3. 匯出修改副本，結束遊戲後改回原檔名，放回取出時的相同位置。
4. 重新開啟遊戲，載入對應存檔確認。

詳細步驟、批次操作及離線安裝請看[操作教學](操作教學)。

## 可以做什麼？

| 類別 | 主要功能 |
| --- | --- |
| 資源與材料 | 銅錢、共用經驗、魂魄、科技點、操練點，以及材料搜尋與批次修改 |
| 角色養成 | 名稱、角色／已習得職業／技藝經驗、符合資格的一般隨機角色基礎資質、九項技藝上限及天賦等級、丹藥增量 |
| 物品與裝備 | 普通裝備等級、品質、詞條係數、精準洗練及首次選槽 |
| 山寨與科技 | 山寨名稱、職業操練上限、進階科技 31–44 |
| 批次操作 | 多角色經驗、單角色全部已習得職業／技藝經驗、同庫普通裝備升滿、科技同值 |
| 查閱與比對 | 職業圖鑑、欄位圖鑑、兩份原始存檔比對及 CSV 匯出 |
| 復原與匯出 | 檢視變更、累計還原、復原一步、原檔備份與修改副本 |

實際可編輯範圍由功能資格與資料檢查決定；介面停用時請先閱讀原因，詳見[常見問題](常見問題)。

## 版本與範圍

本 Wiki 於 **2026-10-23** 依 repo 已提交文件整理：修改器 **v2.9**，知識對應遊戲 **V1.0.11.2**。遊戲改版後需重新核對相容性；存檔沒有可靠的完整 build 指紋，不能只靠檔案能載入就認定相容。

- 一般隨機角色天賦只開放合法等級，不能更換天賦 ID。
- 普通裝備功能不等於特殊裝備功能；套裝、寶物、內丹仍有排除限制。v2.8.1 起 z9 套裝等級維持唯讀。
- 新增功能與已完成驗收範圍見[各版功能與驗收紀錄](https://github.com/jakeuj/bandit-save-editor/blob/main/docs/releases.md)。

## 文件入口

- [專案 README](https://github.com/jakeuj/bandit-save-editor/blob/main/README.md)：完整功能與目前狀態。
- [各版功能與驗收紀錄](https://github.com/jakeuj/bandit-save-editor/blob/main/docs/releases.md)：逐版限制與實測證據。
- [維護索引](https://github.com/jakeuj/bandit-save-editor/blob/main/docs/maintenance.md)：開發與維護入口。
- [存檔知識調查](https://github.com/jakeuj/bandit-save-editor/blob/main/docs/research/save-knowledge.md)：欄位、公式與來源。
- [Mac 原生執行指南](https://bandit.jakeuj.com/mac.html)：實驗性啟動器的獨立指南，支援範圍請依該指南及版本紀錄判讀。
- [回報問題](https://github.com/jakeuj/bandit-save-editor/issues)。

本 Wiki 是玩家導覽；詳細規則與證據以 repo 文件為準。[本次整理基準](https://github.com/jakeuj/bandit-save-editor/tree/6f8f81652a9fa78144791ab130aa802976c4a3af)。
