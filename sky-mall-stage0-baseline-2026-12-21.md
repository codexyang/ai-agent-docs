# SKY 商城階段0唯讀盤點＋分支修復計畫（2026-12-21 15:36 Owner 核准）

Owner 核准：SKY Shopping 商城恢復正常、穩定運作為最高優先。順序：階段一 Release Gate 分支修復 → 階段二備份/Restore Drill → 階段三功能驗證 → 階段四 6–8h soak。凍結：直播推廣、艾莉商轉、DELUX 新功能/擴張、AI 銷售/CRM、三產業擴大宣傳、Production 未授權修改。

本文件為階段0唯讀盤點，未 push main、未 deploy、未改 DB/env、未刪資源。

## Baseline 證據（唯讀查證 2026-12-21）
- Repo codexyang/sky-shopping-v1，main HEAD 04962fa0f9bfb766cff137316e228a094f83a5f7（2026-12-21 11:37 CST，只刪 HANDOFF 文件）；前一 commit 085c232（2026-10-22）。
- Release Gate run 50722467243 失敗 68 秒、11 annotations；根因 workflow 順序錯誤（tsc/test 在 prisma generate 前）＋ gate.test.ts NODE_ENV readonly 2 errors，tsc 共 54 errors。詳見 sky-release-gate-failure-2026-12-21.md。
- workflow 實讀確認：checkout→setup-node20→npm ci→brand:check→tsc→npm test→prisma generate && next build（DATABASE_URL 假值）→security grep。觸發：PR/push 到 main/dev。
- gate.test.ts 實讀確認：finally 區塊 delete/assign process.env.NODE_ENV（readonly）。
- INC-2026-001 OPEN/HIGH：Mall 備份自 2026-07-23、Logistics 自 2026-06-24 靜默失敗；Healthchecks Stage A 告警已驗證送達（11:16）；P0-②B 物流 env 搬移完成；P0-②A Mall pooler 待 Yang 本機填；Restore Drill 目標未定。
- 商城 public beta 未正式營運；首頁 DB 錯誤根因未以 log 證實；商品/結帳 E2E 未驗證。
- 未取得：Vercel 現行 deployment/stable 回復點、branch 保護設定（MCP 無此工具、Vercel 未連接）— 標 UNKNOWN，不假設。

## 分支修復計畫（階段一，Claude 執行、Muse 驗證）
1. 從 main 04962fa 開修復分支（建議 fix/release-gate-order-20261221），不直接改 main。
2. 最小修改僅兩處：
   a. .github/workflows/release-gate.yml：npm ci 後、tsc 前加 prisma generate 步驟（DATABASE_URL 用既有假值）；build 步驟可保留 generate 或簡化為 next build，二選一在 diff 說明。
   b. tests/ai-cs/gate.test.ts NODE_ENV：改 Object.defineProperty 或 cast（優先，保留測試覆蓋）；tsconfig exclude 為備選。
3. 分支 push 觸發 gate（PR 到 main 亦觸發）；brand/tsc/test/build/security 全綠才算過，任一 FAIL 停下回報。
4. 合併 main＝Production 部署：分支全綠後附 diff＋run 證據另報 Yang 明確核准才合併；合併後 Post-Deployment Health Check（首頁/商品 API/購物車/結帳/訂單 API/DB）。
5. 不順手改其他程式、不加功能、不改 schema/env。

## 後續階段門檻
- 階段二：Yang 本機填 Mall Session Pooler（不經聊天）→唯讀驗 host→核准實跑備份＋完整性＋告警實測→隔離 Restore Drill（Storage/Auth/Edge/RLS）→Owner 確認才關 INC-2026-001。觀察 2026-12-22 03:00 排程。
- 階段三：商品展示/搜尋/購物車/結帳/訂單/付款/Email 通知/後台 E2E（測試單標記）。
- 階段四：6–8h soak、斷線恢復、訂單付款對帳、告警送達、Owner 最終核准。通過前不推廣直播、不商轉。

## 待 Yang 下一步
- 核准 Claude 開分支執行階段一（或指定執行者）；本機填 pooler；Restore Drill 目標（建議本機 Homebrew Postgres，安裝另核准）。
