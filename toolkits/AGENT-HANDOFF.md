# AI Agent 交接紀錄｜Game Development Toolkits

最後更新：2026-12-30（Asia/Taipei）。本紀錄供未來代理人續接；仍以使用者最新指令為準。

## 目標與已確認決策

- TRPG 專案： https://github.com/louis200630/trpg-web.git
- 共用技能庫： https://github.com/louis200630/ai-skills-library
- 目標為原創 Pixel Art、網頁互動與劇情探索，MVP 先採現有規劃的 Three.js + Rapier 3D 方向。不要把 Godot 當作已選定引擎；勿因影片推薦重新選型或複製商業遊戲具體素材。
- 使用者同意建立獨立技術庫並持續管理、交接。初次收錄 Effekseer、Recast Navigation JS 作為優先/未來候選；另外保留 Jolt、Terrain3D、Voxel Tools 的評估及 Three.js / Rapier 的既定方向。
- 使用者允許本次建立/更新此技術庫文件，不代表批准日後安裝套件、執行第三方腳本、新增技能、修改遊戲專案或對其他專案寫入。

## 目前進度

- 已核查影片公開貼文中的五個具名專案；讀取各自官方 README，確認工具類型和可用平台。其他五個尚無明確名稱，不列入。
- Effekseer 的 WebGL repo 提供 Three.js 整合範例，並指向新 EffekseerForWeb（WebGL/WebGPU）；採用時先確認正式 release 及現有 renderer 的相容性，勿混用舊版 API。
- Recast 的 JS/WASM 移植提供 Three.js helper。若探索是簡單格狀場景，優先 A* 或預設路徑；僅在較複雜導航需求出現時研究 NavMesh。
- Rapier 目前有重疊功能，Jolt 僅為未來對照。Terrain3D 和 Godot Voxel Tools 非當前方案。
- 尚未安裝/執行/完整審查 license 或 dependencies/測試任何新工具。本次沒有讀取 TRPG 的 package.json/lockfile，既有工具安裝狀態未驗證。沒有安排自動背景監測。

## 未來 Agent 如何接手

1. 從根 AGENTS.md、registry.json、collections/trpg.md 開始，查看對應 SKILL.md 與必要參考；再讀本目錄 [registry.json](registry.json)、[MANAGEMENT.md](MANAGEMENT.md)。
2. 判定工作屬技能指導或 runtime/工具選型。技能走原規範，技術工具使用獨立 registry；不重複安裝。
3. 如本次是技術研究：對照紀錄與最新官方文件，補齊相容性、授權、固定版本和理由，列明未查證項目。
4. 如接手開發：在獲准後讀取 TRPG 實際架構、套件與 lockfile，先確認已完成的 MVP 與當前分支，提議最小測試；正式版本不直接加入未驗證套件。
5. 有新進展時同步登錄表與本交接文件、根 CHANGELOG.md，附證據或 commit（不得杜撰）；讓下一任 Agent 能從已完成階段接續。

## 下一步（需求驅動，未排程）

| 順序 | 觸發條件 | 行動與通過條件 |
| --- | --- | --- |
| 1 | MVP 骰子或場景開發 | 查 Three.js / Rapier 實際版本及既有實作；維持已規劃流程。 |
| 2 | 需要複雜粒子效果 | 優先評估原生簡單粒子、2D sprite 和 Effekseer；測試原創單效果、透明度/深度、時間同步、重複播放、記憶體、行動端（含 iOS Safari）、桌面表現及回退。測量目標待使用者確認。 |
| 3 | NPC 自主移動需求 | 先確認腳本/格狀尋路是否足夠；如需引入 Recast，測試最小 NavMesh場景的路徑、障礙、失敗回復及行動端效能。 |
| 4 | Rapier 不符明確驗收 | 提議 Jolt 基準比較，需使用者同意才切換。 |

交接時說清楚完成／未完成／風險／下一步，以及此次是否有任何實際安裝、測試、版本或 Git 變更。不要把推薦收藏視為已採用。
