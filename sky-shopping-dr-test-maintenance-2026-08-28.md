# SKY Shopping DR-Test 維護檢查報告（2026-08-28，ChatGPT）

登記日期：2026-12-21（Yang 貼上 ChatGPT 對話，Muse 整理登記）
報告性質：歷史維護紀錄。狀態以報告當時（2026-08-28）為準，不代表 2026-12-21 現行狀態；現行狀態以 AGENT-SYNC 摘要與最新證據為準。
結論：**PARTIAL / BLOCKED，不能標記 PASS。**

## 核心結論

- GitHub 側可直接驗證部分完成；真正的 Supabase Resume 與線上環境驗證因連接權限未接上而未執行。
- 阻塞原因：當時執行環境已連接 GitHub，但 Supabase 與 Vercel 連接器雖存在，尚未安裝／授權到該執行環境。缺的是帳戶連接授權，不是功能不存在。
- ChatGPT 已暫停「SKY 每週 DR-Test 維護」自動任務，避免每週重複產生不完整報告；待 Supabase 與 Vercel 授權後再重新啟用。

## GitHub 側已驗證（PASS，限報告當時）

- Repository 存取、dev Branch、最新 Commit 盤點、Migration 檔案盤點：PASS。
- dev 分支停在 commit `2128eb30e27a1f2db7c619b4a2a5ac6d82bff26a`，訊息 `restore-vercel-build-command-for-production`，提交日期 2026-07-13；自上次檢查至報告日無新 GitHub 程式碼提交。
- 該 commit 的 GitHub 狀態顯示 Vercel Deployment success——僅證明 2026-07-13 那次部署成功，不代表報告當日線上環境、資料庫或 DR-Test 狀態正常。
- Prisma 正式 migrations 5 個：`init`、`add_site_stats`、`add_admin_log`、`add_admin_table`、`make_address_optional`。僅證明檔案存在；無 DR-Test Database 連線時，不能宣稱已實際套用，也不能判定 schema drift。
- `package.json` 有 build、lint、test、db:migrate、db:reset；`npm test` 只執行 Merchant Token 與 Merchant Permissions 單元測試，不是完整商城 Smoke Test。
- 正式 build 含品牌檢查、prisma generate 與 Next.js build。Repository 無 `.github/workflows`，無 GitHub Actions CI／Smoke Test 結果可作替代證據。
- 專案 Agent 規則要求 `.env.local` 必須有實際 `DATABASE_URL`，無連線資料不得猜測；故未冒險碰 Production、未假裝完成 DB 驗證。

## 未執行／BLOCKED（報告當時）

| 項目 | 結果 |
|---|---|
| DR-Test Active / Paused 狀態確認 | BLOCKED（無 Supabase 連線） |
| Pause → Resume 演練 | 未執行 |
| Resume 成功／失敗、所需時間 | 無法取得（N/A） |
| DR-Test Database 連線驗證 | BLOCKED |
| DB Migration 實際套用狀態／Schema Drift | BLOCKED |
| Vercel Environment Variables | BLOCKED |
| 首頁／商品／Admin／訂單 Smoke Test | BLOCKED |
| 物流／多商家 Smoke Test | BLOCKED |
| Production DB 未受影響 | 無法由 Supabase 側驗證；GitHub 側未發現新 Commit |

## 授權後應完成的完整流程

Paused → Resume → 記錄恢復時間 → Database → Migration drift → Environment → Smoke Test → Production 隔離確認。

## 與現行狀態的關係（2026-12-21 登記註記）

- 本報告與 INC-2026-001（備份靜默失敗，OPEN）及 P0-③ Restore Drill 待定互為佐證：DR-Test 長期未完成 Resume／Restore 驗證，備份存在不等於可復原。
- 報告中的 dev commit `2128eb30` 與 HARD LOCK 規定的 Production 唯一基準 `main` 不同分支；不得以 dev 狀態推定 Production 狀態。
- 本檔不含任何 secret、連線字串、token。
