# 技術庫管理指南 / Toolkit Management

## 維護原則

1. 先讀根目錄 AGENTS.md、registry.json、collections/trpg.md，本目錄 README.md、registry.json 與 AGENT-HANDOFF.md。工具庫為引用索引，不屬於 AI Skills 的數量。
2. 接到新影片、專案網址或工具推薦：確認公開名稱及官方 repository / docs；社群主張不是實作證據。無法核實時標記待查，不猜測。
3. 檢查是否重複，判斷目標專案、用途、引擎/平台相容性、替代方案、預估整合成本、依賴與維護狀況。適用性評分是針對目標專案（五分制），不是整體工具品質。
4. 登錄初步審查的官方來源、審查日期、狀態、階段、限制與下一步；有可驗證的 README blob/ref 時記錄。未查證的 license、版本、測試一律明示 pending / null / false，不捏造數字。
5. 需要採用時另行確認：檢查所選 release、原始碼與 LICENSE/NOTICE、資產及其授權、第三方依賴與安裝時腳本、安全性、相容性、WASM/瀏覽器要求、效能與回復方式。記錄固定版本或 commit，禁止自動追最新版。需使用者明確授權，才能安裝、執行腳本、下載二進位或修改 TRPG 專案；公開 Repo 不得存放秘密、API key、私有資料或受限制素材。
6. 先在獨立測試分支或隔離 prototype 驗證，記錄環境、測試結果、耗用、缺陷、回復方案及相關 commit。不得只依 README 或影片宣稱已通過驗收。
7. 成熟後才改為 adopted；實際專案的 package.json、lockfile、版本及測試證據才是安裝真相。工具棄用時改 retired，保留歷史，不任意刪除。
8. 每次經授權的新增/改動均同步本目錄 registry.json、README.md（如摘要變動）、AGENT-HANDOFF.md（如決策/進度有變）和根 CHANGELOG.md。僅在入口規則更動時調整根 AGENTS.md。根 Skills registry.json 僅用於 Skills，不因工具庫新增項目而更新。
9. 維護觸發：使用者提供新來源、進入新開發階段、需要升級或出現問題時重查。未設定排程；無授權不自動安裝、升級或背景執行。

## 狀態轉移

- priority-research / planned-reference：候選、文件已查閱；不代表採用。
- baseline-planned：已決定方向，未在此庫驗證實際安裝。
- deferred-alternative / out-of-scope：現在不引入，保留理由。
- approved-for-test：已獲得限定測試範圍的使用者批准。
- adopted：有固定版本、實際依賴和測試證據。
- retired：停止採用，保留先前紀錄。

## 新增工具欄位

以 registry.json 現有物件為格式：id、name、category、status、priority、fit（1–5 或 null）、source、docs、web_sources、reviewed_readme_blobs、stage、assessment、trpg_use、next_action、reviewed_at、review_level、license_review、pinned_release、project_installation_verified、runtime_tested。收錄其他專案時應另寫明適用範圍，勿把 TRPG 的評分套用到全部專案。

### 導入後應補記
- 目標專案 / 分支 / 固定版本或commit / 安裝方式 / 授權及依賴審查。
- 測試平台、裝置、驗收條件、結果與已知問題。
- 變更 commit、回復方式、審核日期、下一步。
