# AGENT-SYNC — 跨 AI 自動同步機制

最後更新：2026-12-21 11:56（Asia/Taipei）
版本：v1.4（摘要優先：開工只讀摘要、按需深入、完工增量更新，降低 token 消耗）
維護者：Muse（系統管理者，負責登記、協調、追蹤、驗證）
Owner：Yang
共用資料源：GitHub `codexyang/ai-agent-docs`（本檔同步至該 repo，ChatGPT／Claude／Muse 讀同一份）

## 目前狀態摘要（開工只讀這一段）

> **讀取協議（Token 控制）**：開工只讀本摘要；詳細紀錄在後，按任務需要才深入（CORE-RULES、HARD LOCK、事故、測試紀錄）；完工只增量更新本摘要與事件紀錄一列，不重寫整份歷史。

| 項目 | 狀態 | 進度／阻塞 | 下一步 |
|---|---|---|---|
| SKY 備份監控 Stage A | CONFIRMED | Healthchecks 兩檢查接線完成，2 封 DOWN 告警 2026-12-21 11:16 送達驗證 | 03:00 排程起 FAIL 會告警 |
| INC-2026-001 備份靜默失敗 | OPEN | 監控接上 ≠ 備份修好；Production Stability FAIL／HIGH | P0-② 修復＋Restore Drill＋Owner 確認才關閉 |
| P0-② 備份修復 | BLOCKED | 待 Owner 審 Claude 物流 env 搬移指令稿 | 審核通過才執行；Mall 連線字串 Yang 本機操作 |
| AI STUDY LAB 延伸教材一 | CONFIRMED | 全部 20 課上線（非只有第 7 課），渲染修復 v141，真實瀏覽器播放 PASS | 後續延伸教材二、三依序增加 |
| 文件治理 | CONFIRMED | AGENT-SYNC 唯一同步入口，舊同步／狀態／版本號 HANDOFF 已刪，HARD LOCK 已上 GitHub | CORE-RULES 8 份逐 repo 更新衝突段 |

**硬鎖（不可違反）**：SKY Production HARD LOCK（main 為唯一基準，未經 Owner 核准不 push／deploy／改 DB／env／刪除）；未驗證 PASS 不得轉正式 PASS；secret 永不入本檔／GitHub；Owner 核准與 AI 建議分開記錄。

---

## 為什麼需要這份文件

- ChatGPT / Claude / Muse 各自的 App 對話彼此看不到，API 呼叫也是獨立對話、無記憶。
- 同步不能靠任何一個 AI 的記憶，也不能靠 Yang 每次當傳話保母。
- 同步靠**共同文件**：所有 agent 開工先讀、完工更新，狀態以文件為準，不以對話記憶為準。

## 同步規則（所有 agent 適用）

1. **開工先讀**：每個 agent（ChatGPT、Claude、Muse 及其他）開始任何系統工作前，先讀本檔最新狀態，再讀對應系統的登記／HANDOFF 文件。
2. **完工更新**：完成任何動作後，更新本檔「目前狀態」與「事件紀錄」，註明日期、執行者、證據（連結、commit、驗證結果）。未驗證不得寫 PASS；未完成寫 OPEN／PENDING 並註明卡點。
3. **同步 GitHub**：更新後同步到 GitHub（codexyang），不含 secrets、Ping URL、token、密碼、大型 binary、會員／訂單個資。
4. **Muse 維護登記**：Muse 負責維護本檔與系統登記（MASTER-SYSTEM-REGISTRY）、Cheat Sheet／Blueprint、事件登記；其他 agent 的回報由 Muse 核對證據後登記，不直接照單全收。
5. **ChatGPT / Claude 讀取方式**：
   - 有 GitHub／檔案存取者：直接讀取本檔連結／路徑。
   - 無檔案存取者（App 對話）：由 Yang 貼上本檔「目前狀態」段落，或貼上本檔連結請其讀取；貼上一次即可，不需逐次傳話。
6. **衝突處理**：文件與對話記憶衝突時，以文件＋最新證據為準；發現文件過期，更新文件並註明更正，不默默沿用舊狀態。
7. **安全**：本檔永不記錄 Ping URL、magic link、密碼、token、連線字串等 secret；secret 只存在 Owner 本機環境檔（如 heartbeat.env，權限 600、gitignored）。

## 治理要求（ChatGPT 提出，2026-12-21 11:25）

1. **時間戳與版本**：每次更新本檔，必須更新檔首「最後更新」時間戳（Asia/Taipei）與版本號；事件紀錄逐筆註明日期。
2. **狀態標示**：每項狀態明確標示 `CONFIRMED`（已驗證確認）／`IN PROGRESS`（進行中）／`BLOCKED`（阻塞，註明卡點）／`OPEN`（未結案）之一，不得含糊。
3. **Owner 核准與 AI 建議分開**：Owner（Yang）已核准事項與 AI 建議／提案分開記錄；AI 建議未經 Owner 核准，不得寫成已決定或已執行。
4. **未驗證 PASS 不得轉正式 PASS**：報告中的 PASS 未經獨立驗證（正式環境實測、告警實際送達、平台讀回等證據），不得登記為正式 PASS；離線測試 PASS、API 成功、HTTP 200 均不等於使用者結果 PASS。
5. **HARD LOCK 優先**：Production HARD LOCK 規則不得被本同步文件或任何一般同步文件覆蓋；衝突時以 HARD LOCK 與 Owner 指示為準。
6. **同一份狀態**：所有 AI（ChatGPT、Claude、Muse 及其他）讀取同一份最新狀態（本檔 GitHub 版），避免各說各話、出現不同結論。
7. **讀取方式限制（明示）**：共用資料源同步＝GitHub 文件更新後各 AI 可讀取；ChatGPT 不在背景持續監看 GitHub，於任務時透過 GitHub 連接器讀取最新資料；GitHub 更新不會自動寫入任何 AI 的 App 對話記憶。

## ChatGPT 跨聊天室共享上下文協議（2026-12-21）

本人有多個持續進行的專案，重要狀態與治理規則存放於 GitHub。

當使用者提及既有專案、要求延續先前工作、詢問專案狀態或執行相關任務時：

1. 不得只依賴目前聊天室的記憶。
2. 必須優先嘗試讀取該專案指定的最新共享文件。
3. SKY Shopping / AI Agent 治理的唯一跨 AI 同步文件：https://github.com/codexyang/ai-agent-docs/blob/main/AGENT-SYNC.md
4. 若有 GitHub 工具，應實際讀取文件；不得只依賴網址或舊摘要。
5. 若無法讀取，明確說明同步失敗，不得假稱已取得最新狀態。
6. 開工前確認專案狀態、核心規則、限制、待辦與 Owner 授權。
7. 完工後依授權更新共享文件，並驗證更新結果。
8. 不得重複建立已存在的規則文件或同步文件。
9. Production、資料庫、部署及其他高風險操作仍必須遵守 Owner 核准制度。

目標：降低跨聊天室資訊遺失，避免要求使用者重複提供已存在的資料。

## 目前狀態（2026-12-21）

### SKY Shopping 備份監控 — Stage A 已接上 [CONFIRMED]

- Healthchecks.io 帳號已建立（sunnyhills148@gmail.com，magic link 登入，無密碼欄位）。
- 兩個檢查已建立：`SKY Mall Backup`、`SKY Logistics Backup`，Period 1 day、Grace 3 hours，Email 通知開啟。
- Ping URL 已由 Yang 本人填入 Mac 本機 `/Users/yangkean/sky-backup-automation/heartbeat.env`（權限 600、gitignored、未外洩）。
- Claude 接線 `run_daily_backup.sh` 完成：Layer 1 本機告警（macOS 通知＋聲音）＋ Layer 2 雲端心跳（Healthchecks）。
- 真實送達測試通過：Mall／Logistics 送 `/fail` 均 HTTP 200，2 封 DOWN 告警信 2026-12-21 11:16 送達 sunnyhills148 信箱，check 隨即還原為綠（up）。
- 結論：**監控告警通道已接上並驗證送達**；自 2026-12-21 晚間 03:00 排程起，備份若仍 FAIL，監控會正確告警，靜默失敗終結。

### INC-2026-001 [OPEN]

- 事件：SKY Shopping Mall／Logistics 備份靜默失敗數月（Mall 自 2026-07-23、Logistics 自 2026-06-24 起 FAIL），無告警。
- 監控接上 ≠ 備份修好。INC-2026-001 維持 **OPEN**，Production Stability 維持 FAIL／HIGH，直到備份修復＋Restore Drill 證據＋Owner 確認。
- HARD LOCK 全守：未改 LaunchAgent、未跑真實備份／Restore、未碰 Production／DB／Vercel／env、未 push／deploy。

### P0-② 備份修復 — 待 Owner 審核 [BLOCKED]

- 內容：Mall 連線字串更新（Yang 本人在本機 env 操作）＋物流 env 搬移（env 檔權限／TCC 問題）。
- Claude 先備「物流 env 搬移指令稿」給 Yang 審（不需密碼、不碰 Production），**審核通過才執行**。
- 之後：手動備份 → 完整性驗證 → 隔離 DR-Test Restore Drill（含 Storage／Auth／Edge／RLS）→ 證據 → Owner 確認，才可關閉 INC-2026-001。


### AI STUDY LAB 延伸教材一 — 全部 20 課上線 [CONFIRMED]

- 範圍：**全部 20 課**（不是只有第 7 課），每課「延伸教材一｜節點動畫快速導讀」30–33 秒，含 LINE @822skkdw 回饋按鈕。
- 渲染修復完成：根因 React hydration 依 RSC payload 還原佔位、移除注入區塊；Worker ai-beginner-course-beta v140→141 加常駐修復 script（MutationObserver），未覆蓋主影片／字幕／教材區。
- 真實瀏覽器驗證 PASS：Lesson 1／15／20 入口可見、實際播放有旁白、回饋按鈕可見；20 課 HTML／影片 Range／主影片字幕回歸通過。GitHub commit 46d9b3a9。
- Lesson 15–20 主影片正式站實播與字幕 PASS；第一套《AI 零基礎入門》20 課全數上線。

### 文件治理清理 — 完成 [CONFIRMED]

- AGENT-SYNC 為唯一跨 AI 同步入口；舊 AI_AGENT_SYNC.md、CURRENT_STATUS.md、AI_AGENT_MASTER.md、sync-check.sh 已刪除，README 指向 AGENT-SYNC。
- 拼字版 CORD-RULES.md、底線版 CORE_RULES.md、兩份過期 PROJECT_STATUS、五份版本號／dated HANDOFF 已刪除（歷史在 git log）；保留每 repo 現行 HANDOFF.md。
- 長期規則：舊檔確認無必要直接刪除不只標記；既有文件優先、避免重複、最小增量修改；CORE-RULES 共 8 份跨 7 repo 待逐 repo 更新衝突段（ai-agent-docs 版引用已刪檔、dev branch 與 HARD LOCK main 衝突）。
- HARD LOCK 已上 GitHub：ai-agent-docs/SKY_SHOPPING_HARD_LOCK.md，commit 6d23159，secret 掃描乾淨，讀回與本機逐字相同。

## 事件紀錄

| 日期 | 執行者 | 事件 | 證據／狀態 |
|---|---|---|---|
| 2026-12-20 | Claude／Muse | 發現備份靜默失敗，登記 INC-2026-001 | Mall／Logistics FAIL 數月，無告警；OPEN |
| 2026-12-20 | Claude | 雙層監控設計（本機告警＋雲端心跳） | 設計文件完成，未接線 |
| 2026-12-20～21 | Muse／Yang | Healthchecks 登入信未到，改註冊入口寄送 | 2026-12-21 10:40 註冊信送達，帳號建立 |
| 2026-12-21 | Yang | 建立 Mall／Logistics 兩個檢查，填 heartbeat.env | Period 1 day、Grace 3 hours；env 600 |
| 2026-12-21 | Claude | 接線 run_daily_backup.sh＋送達測試 | HTTP 200；2 封 DOWN 告警 11:16 送達；Stage A 已接上 |
| 2026-12-21 | Muse | 建立本同步機制文件 | 本檔；待同步 GitHub |
| 2026-12-21 11:25 | ChatGPT 提出／Muse 登記 | 加入治理要求（時間戳版本、狀態標示、Owner 核准分開、未驗證 PASS、HARD LOCK 優先、同一份狀態） | 本檔 v1.1；同步 GitHub ai-agent-docs |
| 2026-12-21 11:37 | Muse | 延伸教材一渲染修復 v141 | 真實瀏覽器 Lesson 1/15/20 播放 PASS；commit 46d9b3a9 |
| 2026-12-21 11:43 | Muse | 文件清理完成、HARD LOCK 上 GitHub | 刪舊同步/狀態/版本號 HANDOFF；HARD LOCK commit 6d23159 |
| 2026-12-21 11:45 | Muse | AGENT-SYNC 更新 v1.2 | 本檔；同步 GitHub ai-agent-docs |
| 2026-12-21 11:53 | ChatGPT 提出／Muse 登記 | 加入跨聊天室共享上下文協議九條，AGENT-SYNC 更新 v1.3 | 本檔；同步 GitHub ai-agent-docs |
| 2026-12-21 11:56 | Muse | AGENT-SYNC 改摘要優先 v1.4（開工只讀摘要、按需深入、完工增量更新） | 本檔；同步 GitHub ai-agent-docs |

## 相關文件

- 系統登記：`~/workspace/system-registry/MASTER-SYSTEM-REGISTRY.md`
- 全系統 Cheat Sheet／Blueprint：`~/workspace/system-registry/all-systems-cheat-sheet-blueprint-2026-12-20.md`
- SKY HARD LOCK：`~/workspace/system-registry/sky-shopping-hard-lock.md`
- 事件／變更登記：`~/workspace/system-registry/incident-change-extraction-prompt-and-register.md`
