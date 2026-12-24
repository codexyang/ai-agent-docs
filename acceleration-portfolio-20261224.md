# 加速審查：AI STUDY LAB 與整體事業排序

日期：2026-12-24（Asia/Taipei）  
範圍：唯讀審查；未發布、未改 Production。  
目標：14 天內先讓一個系統穩定營運並產生現金，不平行全面推進。

## 結論

**第一優先：DELUX／LINE 訂車核心。**  
它直接保護既有機場接送與包車收入，減少漏單、錯單與人工處理；穩定後才具備賣給同業與收維護費的條件。Shadow mode 已部署 Staging，但 live `SHADOW_DIFF`／KV 證據仍未取得，不能宣告完成。

**第二優先：AI STUDY LAB 招生與收款閉環。**  
課程已上線，但尚無學生；問題不是再做更多課程，而是流量、免費體驗、LINE 加入、付費入口、權限開通與轉換追蹤未形成閉環。14 天內只做最小可收款版本與一輪可量測招生，不擴充 COURSE 02、數位人或新教材。

**SKY／物流只做 P0 安全維護，不做成長。**  
SKY 仍為 public beta、未正式營運，INC-2026-001 備份／Restore Drill 未關閉；未通過前不導入供應商、不直播擴張。物流與 SKY 共用備份風險，只處理備份、告警與還原證據。

**旅遊網與社群只維持既有獲客節奏。**  
每日草稿與核准後發布繼續，內容導向訂車；不重建旅遊網、不新增平台、不做甲種旅行社收購推進，僅保留低頻資訊收集。

## 現況與阻塞

| 系統 | 已有資產 | 現金／營運狀態 | 主要阻塞 | 14 天處置 |
|---|---|---|---|---|
| DELUX／LINE 訂車 | Production 訂車、Card1/Card2、備忘卡、Staging shadow | 已連接真實營運，但 P0 未關閉 | B7806–B7811 連續 E2E FAIL；session/messages 污染；terminal 契約；timeout；live shadow 證據缺失；Production LOCK | 全力收尾：合成測試、shadow 證據、正式狀態機、重複 E2E、監控告警、回滾 |
| AI STUDY LAB | Lessons 01–20 雙版本上線、延伸教材、LINE @822skkdw、真實事故案例 | 尚無學生，無已證實課程收入 | 流量與轉換未量測；Lesson 05 原設計付費卻公開；金流／會員閘門未定；Lesson 01 時長標示錯誤；操作畫面多為模擬；內容多、入口弱 | 只做招生漏斗、最小收款／權限方案、追蹤表；停止新增課程與數位人 |
| SKY Shopping | 商城、商品、直播功能、監控告警 | Public beta，未正式營運 | INC-2026-001：Mall 備份靜默失敗、Restore Drill 未完成；HARD LOCK；供應商導入 HOLD | 只做 pooler、備份、Restore Drill、E2E 前置；不推廣 |
| 物流 | 獨立物流系統、與 SKY bridge | 營運細節與收入證據不足 | 備份曾靜默失敗；架構／流程盤點不完整 | 只跟 SKY P0 做備份／還原；不擴功能 |
| 旅遊／社群 | 飛馬、楊舜程、Threads、IG、YouTube、每日內容流程 | 支援既有訂車獲客 | 內容產量高但轉換證據不足；AI 標籤與發布驗證需持續 | 維持每日節奏，量測詢問／訂車；不重建網站 |
| AI 銷售／CRM | 已規劃 | 未開始 | 依賴 DELUX 核心與客戶資料邊界 | 凍結，14 天後再評估 |

## 14 天資源配置

以可支配 AI／工程資源為 100%：

| 配置 | 比例 | 負責 | 產出證據 |
|---|---:|---|---|
| DELUX／訂車收尾 | 55% | Claude 實作；Muse 整合驗收；ChatGPT 風險審查 | 合成 shadow 證據、狀態機接入、E2E 矩陣、log、監控、回滾、GitHub read-back |
| AI STUDY LAB 招生收款 | 25% | Muse 漏斗與追蹤；ChatGPT 文案審查；Claude 僅做核准的最小閘門／金流技術評估 | 免費體驗入口、LINE 加入、付費方案決策、權限流程、每日轉換表 |
| SKY／物流 P0 | 10% | Claude 執行；Muse 驗證 | 備份成功、完整性、Restore Drill、告警送達 |
| 旅遊社群維持 | 10% | Muse | 每日草稿、核准後發布、原生 AI 標籤與連結驗證、詢問紀錄 |
| AI 銷售／CRM／新功能 | 0% | 無 | 凍結 |

Yang 時間只保留三類決策：Production 授權、AI STUDY LAB 收款方案、SKY pooler 本機填寫。其餘由 AI 準備證據與選項，不讓 Yang 反覆測試或轉貼。

## 14 天排程

### 第 1–2 天：解除靜止

- DELUX：建立 Staging 合成測試入口或 cron self-test，不等真實流量；重現 B7806–B7811，產生 shadow KV、`SHADOW_DIFF`、去識別化 log，push GitHub 並讀回。
- AI STUDY LAB：盤點現有入口：課程站、LINE、貼文 CTA、免費體驗、付費／權限現況；建立一張漏斗表：曝光→點擊→LINE 加入→免費體驗→詢問→付款。
- SKY：確認 Mall pooler 填寫與 Restore Drill 目標；未完成前不開新工作。

### 第 3–5 天：DELUX 正式狀態機

- 將 shadow 驗證過的 deterministic state machine 接入 Staging 主流程。
- 完成 session 隔離、terminal_raw／terminal_code、normalize 無條件執行、timeout fallback、stale postback、webhook 重送與 idempotency。
- AI STUDY LAB：決定最小收款方式與 Lesson 05 閘門；未核准前不改 Production。

### 第 6–8 天：重複 E2E 與招生第一輪

- DELUX：四機場、接機／送機、模糊航廈、行李尺寸未知、舊草稿、新訂單、修改、重複確認、timeout、Booking API 失敗，全部自動化並重複執行。
- AI STUDY LAB：以真實事故／驗收案例做一輪招生，CTA 只導向免費體驗與 LINE；每日記錄轉換，不以按讚代替招生。
- SKY：執行備份與 Restore Drill；失敗即停在 P0，不進 E2E 擴張。

### 第 9–11 天：監控與營運閉環

- DELUX：告警實際送達、dead-man switch、漏單／錯單偵測、回滾演練、操作文件與 GitHub 備份。
- AI STUDY LAB：依漏斗數據修正一個最大流失點；若無 LINE 加入或免費體驗，停止加內容，先改入口與主張。
- 旅遊社群：只保留能帶來詢問／訂車的內容角度。

### 第 12–14 天：驗收與現金決策

- DELUX：完整證據包送 Yang 決定是否申請 Production；未 PASS 不部署、不銷售。
- AI STUDY LAB：以第一位付費學員或明確付費意向為成功標準；只有流量沒有付款，不宣告商業成立。
- SKY：Restore Drill PASS 才討論小規模試營運；未 PASS 繼續 HOLD。
- 第 14 天重新排序，只允許一個主攻系統進入下一階段。

## 止損表

| 項目 | 繼續條件 | 止損觸發 | 止損動作 |
|---|---|---|---|
| DELUX shadow | 2 天內取得合成 KV／SHADOW_DIFF 證據 | 無證據、測試與 E2E 不一致、主流程受影響 | 停止擴大修改，回到 Planning Gate；不要求 Yang 測試 |
| DELUX 正式流程 | B7806–B7811 與四機場矩陣重複 PASS | 任一漏單、錯單、跨 session 污染、timeout 靜默停頓 | Production LOCK；不銷售、不擴客戶 |
| DELUX Production | 完整 QA、監控、回滾、Yang 當回合授權 | 證據缺一項 | 不部署 |
| AI STUDY LAB 內容 | 漏斗有 LINE 加入／免費體驗／詢問 | 連續一輪招生無有效加入或體驗 | 停止新課程／教材，改入口、主張與受眾 |
| AI STUDY LAB 收款 | 金流、權限、退款／客服流程明確 | Lesson 05 閘門未定或付款後權限不明 | 不收費、不宣傳付費課程 |
| SKY | 備份成功且 Restore Drill PASS | 備份失敗、還原未驗證、告警未送達 | HOLD 供應商、直播與推廣 |
| 物流 | 備份／還原證據完整 | 與 SKY 共用風險未解 | 只維護，不擴功能 |
| 旅遊社群 | 帶來詢問、LINE 加入或訂車 | 只有產量、無轉換且占用 DELUX 資源 | 降頻或簡化，不新增平台 |
| AI 銷售／CRM | DELUX 穩定且有付費客戶 | 核心未穩定 | 保持凍結 |

## 多 Agent 加速方式

可以加速，但不是無限制增加 Agent。有效分工是平行處理互不耦合的工作：

- Claude：DELUX 實作與 SKY P0，單一寫入者，避免多人改同一核心。
- Muse：整合、驗收、GitHub 證據、社群與招生追蹤、止損。
- ChatGPT：事前反向風險審查與文案；必須先給可執行／不可執行／證據不足結論。
- 子代理：唯讀審查、測試矩陣、內容盤點、數據整理；不得同時改 Production 或同一檔案。
- DeepSeek：僅作去識別化 shadow／第二意見，不控制訂單狀態。

加速的關鍵不是 Agent 數量，而是**單一主攻、單一寫入者、每日證據、明確止損**。若多個 Agent 同時改 DELUX、SKY、教育平台，只會增加耦合、返工與 Yang 的審核負擔。

## 最終排序

1. DELUX／LINE 訂車：先穩定營運，保護既有現金流。
2. AI STUDY LAB：用最小漏斗驗證第一筆課程收入。
3. SKY／物流：只解備份與還原 P0。
4. 旅遊社群：維持獲客，不擴建。
5. AI 銷售／CRM、COURSE 02、數位人、甲種旅行社推進：凍結至第 14 天驗收後。
