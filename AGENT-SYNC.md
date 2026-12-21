# AGENT-SYNC — 跨 AI 自動同步機制

最後更新：2026-12-21（Asia/Taipei）
維護者：Muse（系統管理者，負責登記、協調、追蹤、驗證）
Owner：Yang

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

## 目前狀態（2026-12-21）

### SKY Shopping 備份監控 — Stage A 已接上

- Healthchecks.io 帳號已建立（sunnyhills148@gmail.com，magic link 登入，無密碼欄位）。
- 兩個檢查已建立：`SKY Mall Backup`、`SKY Logistics Backup`，Period 1 day、Grace 3 hours，Email 通知開啟。
- Ping URL 已由 Yang 本人填入 Mac 本機 `/Users/yangkean/sky-backup-automation/heartbeat.env`（權限 600、gitignored、未外洩）。
- Claude 接線 `run_daily_backup.sh` 完成：Layer 1 本機告警（macOS 通知＋聲音）＋ Layer 2 雲端心跳（Healthchecks）。
- 真實送達測試通過：Mall／Logistics 送 `/fail` 均 HTTP 200，2 封 DOWN 告警信 2026-12-21 11:16 送達 sunnyhills148 信箱，check 隨即還原為綠（up）。
- 結論：**監控告警通道已接上並驗證送達**；自 2026-12-21 晚間 03:00 排程起，備份若仍 FAIL，監控會正確告警，靜默失敗終結。

### INC-2026-001 — OPEN

- 事件：SKY Shopping Mall／Logistics 備份靜默失敗數月（Mall 自 2026-07-23、Logistics 自 2026-06-24 起 FAIL），無告警。
- 監控接上 ≠ 備份修好。INC-2026-001 維持 **OPEN**，Production Stability 維持 FAIL／HIGH，直到備份修復＋Restore Drill 證據＋Owner 確認。
- HARD LOCK 全守：未改 LaunchAgent、未跑真實備份／Restore、未碰 Production／DB／Vercel／env、未 push／deploy。

### P0-② 備份修復 — 待審

- 內容：Mall 連線字串更新（Yang 本人在本機 env 操作）＋物流 env 搬移（env 檔權限／TCC 問題）。
- Claude 先備「物流 env 搬移指令稿」給 Yang 審（不需密碼、不碰 Production），**審核通過才執行**。
- 之後：手動備份 → 完整性驗證 → 隔離 DR-Test Restore Drill（含 Storage／Auth／Edge／RLS）→ 證據 → Owner 確認，才可關閉 INC-2026-001。

## 事件紀錄

| 日期 | 執行者 | 事件 | 證據／狀態 |
|---|---|---|---|
| 2026-12-20 | Claude／Muse | 發現備份靜默失敗，登記 INC-2026-001 | Mall／Logistics FAIL 數月，無告警；OPEN |
| 2026-12-20 | Claude | 雙層監控設計（本機告警＋雲端心跳） | 設計文件完成，未接線 |
| 2026-12-20～21 | Muse／Yang | Healthchecks 登入信未到，改註冊入口寄送 | 2026-12-21 10:40 註冊信送達，帳號建立 |
| 2026-12-21 | Yang | 建立 Mall／Logistics 兩個檢查，填 heartbeat.env | Period 1 day、Grace 3 hours；env 600 |
| 2026-12-21 | Claude | 接線 run_daily_backup.sh＋送達測試 | HTTP 200；2 封 DOWN 告警 11:16 送達；Stage A 已接上 |
| 2026-12-21 | Muse | 建立本同步機制文件 | 本檔；待同步 GitHub |

## 相關文件

- 系統登記：`~/workspace/system-registry/MASTER-SYSTEM-REGISTRY.md`
- 全系統 Cheat Sheet／Blueprint：`~/workspace/system-registry/all-systems-cheat-sheet-blueprint-2026-12-20.md`
- SKY HARD LOCK：`~/workspace/system-registry/sky-shopping-hard-lock.md`
- 事件／變更登記：`~/workspace/system-registry/incident-change-extraction-prompt-and-register.md`
