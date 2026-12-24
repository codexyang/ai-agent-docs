# DELUX V2.5 72 小時加速執行計畫（唯讀審查）

日期：2026-12-24（Asia/Taipei）  
範圍：合成 Staging 測試 → live shadow 證據 → 正式狀態機接入 Staging → E2E → 監控回滾 → Production 申請條件。  
硬限制：不得改 Production、不得由本審查部署、不得要求 Owner 反覆測試。Production LOCK 全程維持；最後只到「可申請 Owner 核准」，不自動部署。

## 結論

最快路徑不是再加人同時改同一 Worker，而是**四條平行線、一個整合者、每 6 小時一個證據閘門**：

1. Claude 主線：合成測試入口與正式狀態機接入（唯一可改核心程式者）。
2. Muse 副線：唯讀驗證 Cloudflare/KV/GitHub、證據登記、止損判定。
3. ChatGPT 副線：事前反向審查與測試矩陣補洞，不提競爭架構、不寫核心程式。
4. Owner：只做兩次決策——核准 Staging 主流程切換、最後是否核准 Production；不做截圖 QA。

72 小時目標：完成 Staging 主流程驗收與 Production 申請包。若任一 P0 閘門 FAIL，立即止損，72 小時只交付失敗證據與修正計畫，不硬上。

## 已驗證現況（證據）

- AGENT-SYNC v2.3（2026-12-24 11:24）：工程治理分工、GitHub 備份規則、shadow 已部署 Staging、Production LOCK。
- Planning Gate v2：`codexyang/pegasustour-line-ai` branch `staging/gc1-card-flow-fix`，commit `3438619`；D-01～D-06、欄位契約、狀態機、shadow 規格、B7806–B7811＋GC-01～GC-07。
- Shadow evidence：commit `1e0865a481087ffa6c54a3e6bf19d5e63a6e4be9`，Worker `pegasustour-line-staging` version `06760fa8-137b-4f11-afc2-81fb6d233a26`，`SHADOW_MODE="true"`；evidence commit `0b6e876`。
- 測試報告：shadow regression 14/14、integration（real worker bundle）6/6；另有 test-b7809 11/11、test-b7810 13/13（與前者重疊，不可加總宣稱 44 或 26 個獨立案例）。
- B7806–B7811 為六次真實 E2E FAIL；自動 PASS 不抵消真實 FAIL。
- Parent 已查 shadow KV 為 0 筆（2026-12-24 12:23 前後）：live shadow 尚無證據，等待真實流量等於靜止。
- `wrangler tail`／本機 dev 受 macOS 12.6 限制；替代證據必須是 Cloudflare API/KV/Workers Logs 讀回，不是口頭說明。

## UNKNOWN／未驗證

- UNKNOWN：live shadow 是否曾在 KV 0 筆查詢後寫入；需以時間戳重新讀 KV。
- UNKNOWN：合成 webhook 簽章測試路徑是否存在且與 Staging secret 隔離；不得讀出或外洩 secret。
- UNKNOWN：正式狀態機接入後，Card1/Card2/postback/Booking API/memo/通知的完整 idempotency 與 stale postback 行為。
- UNKNOWN：監控告警實際送達、dead-man switch 外部監控、回滾演練時間。
- UNKNOWN：2026-12-23 未授權 Production 部署 3 分 30 秒的客戶影響。
- UNKNOWN：shadow diff 分母（總 turns）與 false positive 率；目前無 live 樣本，`<5%` 不可判定。

## 加速原則

- 單一寫入者：只有 Claude 改 `pegasustour-line-ai` 核心；其他 agent 只讀審查，避免合併衝突與集體失明。
- 證據先行：每 6 小時交付 commit、測試輸出、KV/log 去識別化摘要，push GitHub 並讀回；未 push 不算完成。
- 合成優先：不等待真實流量；用 Staging 專用合成入口/cron self-test 產生可重現證據。
- 凍結範圍：72 小時內不新增 AI 銷售、CRM、商城、物流、旅遊網功能；只修 P0 與驗收缺口。
- 失敗即停：自動測試與 Staging E2E 不一致、漏單/錯單/跨 session 污染、告警未送達，任一發生即停止擴大修改。

## 72 小時排程

### Day 1（0–24h）：合成測試與 live shadow 證據

| 時段 | 工作 | 負責 | 交付物／閘門 |
|---|---|---|---|
| 0–2h | 建立 Staging 合成測試入口或 cron self-test；合成 user/session 隔離、測試資料標記、不可建真實訂單 | Claude | commit、設計說明、隔離證明 |
| 2–6h | 重現 B7806–B7811＋GC-01～GC-07，寫入 shadow KV，產生 SHADOW_MATCH/DIFF | Claude 執行；Muse 讀 KV 驗證 | KV 筆數>0、diff 分類、去識別化 log 摘要 push/read-back |
| 6–12h | 補 webhook 重送、併發、stale postback、timeout、空 draft_update、舊 messages 污染案例 | ChatGPT 反向審查；Claude 補測試 | 測試矩陣 v3；P0/P1 清單先於修補方案 |
| 12–24h | 修合成測試暴露的 P0；重跑全矩陣至少 3 輪 | Claude；Muse 驗收 | 3 輪結果一致；false positive 逐案判定 |

Day 1 止損點：6h 內 shadow KV 仍 0 筆，或合成測試污染真實 session/訂單，立即停止並改測試隔離設計；不得進入主流程接入。

### Day 2（24–48h）：正式狀態機接入 Staging

| 時段 | 工作 | 負責 | 交付物／閘門 |
|---|---|---|---|
| 24–30h | 將 shadow deterministic 邏輯接入 Staging 主流程，feature flag 可關閉；舊流程保留回滾 | Claude | commit、flag 關閉證明、diff 範圍清單 |
| 30–38h | 四機場（桃園/松山/台中/高雄）×接機/送機、航廈模糊追問、行李尺寸、備註、英文長名稱、修改/取消 | Claude 執行；ChatGPT 審查盲點 | E2E 矩陣逐案 PASS/FAIL，不以總數掩蓋失敗 |
| 38–44h | Card1→Card2→PG→memo→工作群/Gmail 通知全鏈；重複確認、重送 webhook、Booking API timeout/ORDER_UNKNOWN 查單 | Claude；Muse 讀回證據 | 無重複建單、無漏通知、測試單取消/不派車證明 |
| 44–48h | Owner 單次決策：是否接受 Staging 主流程結果進入監控演練 | Owner | 只看一頁證據摘要，不做截圖測試 |

Day 2 止損點：任一錯單、漏單、跨 session 污染、未確認航廈進 Card1、行李尺寸被推定，立即關閉 feature flag 並停止；不得以修補後單次 PASS 宣告完成。

### Day 3（48–72h）：監控、回滾、Production 申請包

| 時段 | 工作 | 負責 | 交付物／閘門 |
|---|---|---|---|
| 48–56h | 監控指標：turn latency、timeout、SHADOW_DIFF、Card push fail、Booking API fail、漏單告警；外部 dead-man switch | Claude 實作；Muse 驗證送達 | 告警實際送達證據，不只 cron/KV heartbeat |
| 56–64h | 回滾演練：關 flag、回前一 Staging version、shadow-only 模式；量測恢復時間 | Claude；Muse 計時驗證 | 回滾步驟、時間、資料完整性證明 |
| 64–70h | 全矩陣最終重跑＋證據包整理：commit、版本、測試、KV/log、監控、回滾、已知風險 | Muse 整合；ChatGPT 反向審查 | Production 申請包 push GitHub 並讀回 |
| 70–72h | Owner 決策點：核准/不核准 Production；若核准，另行當回合明確指示＋部署前再確認 | Owner | 無核准即維持 LOCK |

Day 3 止損點：告警未實際送達、回滾未演練、證據包缺 commit/version/log 任一項，不得申請 Production。

## 每日交付物

- Day 1：合成測試 commit、shadow KV>0 證據、diff 分類、測試矩陣 v3、P0/P1 清單。
- Day 2：Staging 主流程 commit/feature flag、四機場 E2E 矩陣、全鏈通知證據、測試單清理證明。
- Day 3：監控送達證據、回滾演練紀錄、最終重跑結果、Production 申請包。

## Production 申請條件（全部必須）

1. B7806–B7811 與 GC-01～GC-07 合成＋Staging E2E 連續 3 輪 PASS。
2. 四機場接/送、航廈追問、行李、修改/取消、重送/併發/stale postback 無 P0 FAIL。
3. Card1/Card2/PG/memo/通知全鏈可讀回，無重複建單與漏單。
4. 監控告警實際送達，dead-man switch 有外部證據。
5. 回滾演練完成且時間可接受。
6. 所有操作數據去識別化 push GitHub 並讀回；secret/個資/內部文件不上傳。
7. Owner 當回合明確核准＋部署前再確認；QA PASS 不等於部署授權。

## 分工

- Claude：唯一核心程式寫入者；合成測試、狀態機接入、監控/回滾實作、commit/測試證據。
- ChatGPT：事前反向審查；固定輸出「可執行/不可執行/證據不足、P0/P1、違反邊界、缺失證據、止損條件」；觀察期，不採信口頭 PASS。
- Muse：整合與驗收；唯讀查 Cloudflare/KV/GitHub、登記 AGENT-SYNC、止損判定、證據包。
- Owner：Day 2 與 Day 3 兩次決策；不反覆測試、不手動設 env、不當傳話員。

## 風險與取捨

- 加 agent 只能加速審查與證據整理，不能平行改同一核心；平行寫入會增加衝突與返工。
- 72 小時是「申請 Production」目標，不是保證上線；P0 未清零時，正確交付是止損報告。
- 商城/物流/旅遊網在 DELUX 閘門未過前只做唯讀盤點，不與 DELUX 同時全面推進，避免人力與治理再次過載。
