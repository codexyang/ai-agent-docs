# AI STUDY LAB — JUST DO IT 工作準則、ai-study-lab-release 盤點與市場日報停用登記

登記日期：2026-12-21（Asia/Taipei）
來源：Yang 貼上 ChatGPT／Codex 對話訊息（Command+A 全選複製）
登記：Muse（系統管理者）
狀態：**OPEN**（準則與盤點登記；教材補齊未執行、未驗證，不寫 PASS）

> 本檔分開記錄 Owner 指示、ChatGPT 回覆與執行指令原文要點；未經 Muse 獨立查證者標明未查證。本登記不授權部署、Production 變更或啟用 Codex。

## 一、Owner 工作準則（Yang 指示）

> 「少說多做，JUST DO IT .....這是工作準則」

ChatGPT 確認回覆要點：

- 後續工作準則固定為：**少說、多做、JUST DO IT**。
- 能直接生產就生產，能直接驗證就驗證，能直接完成就完成。
- 只有遇到權限、憑證或必要資料確實缺失，才回報阻塞點。

與既有治理的關係（Muse 登記註記）：

- 本準則與既有「證據優先、未驗證不寫 PASS、Production 變更需 Owner 核准、HARD LOCK」並行，不取代之；少說多做不等於跳過驗收或未經核准部署。
- 完成回報仍須附證據（連結、commit、驗證結果），只是不以規劃／說明代替生產。

## 二、唯讀盤點結果（ChatGPT／Codex 回報，未經 Muse 獨立查證）

| 項目 | 回報內容 |
|---|---|
| 本機專案完整路徑 | `C:\Users\USER\Documents\Codex\ai-study-lab-release` |
| GitHub repository | 未設定；本機 Git config 沒有任何 remote，無法確認對應 GitHub repository |
| Branch | Detached HEAD（目前不在任何 branch） |
| HEAD commit | `5bc44c4f20476d57b062252aec88b0f521e7b8ad` |
| Cloudflare Worker name | `ai-beginner-course-beta` |
| 對應網址 | https://ai-beginner-course-beta.ai-study-lab.workers.dev/ |
| 本次動作 | 僅唯讀檢查，沒有修改或部署 |

執行目標鎖定（原文）：

- 路徑：`C:\Users\USER\Documents\Codex\ai-study-lab-release`
- HEAD：`5bc44c4f20476d57b062252aec88b0f521e7b8ad`
- Worker：`ai-beginner-course-beta`
- 下一步直接在這個專案生產完整教材，不再產純文字課稿。

風險註記（Muse）：

- Detached HEAD＋無 remote＝該本機副本不在任何 branch、未同步 GitHub，遺失／覆寫風險高；與既有認知一致：課程站原始碼不在 `codexyang/ai-study-lab`（該 repo 為教材內容備份），原始碼在 Yang 本機／其他 agent 環境。
- 路徑為 Windows 本機路徑，與 Yang 現用 Mac 不同機器；該副本與現行 Production（Worker 已多次更新至 v142，20 課主影片、延伸教材一、二上線）的版本關係未查證，不得以此 HEAD 直接部署覆蓋現行 Production。
- Codex 已退訂／停用（既有紀錄）；原文「請 Codex 執行」為歷史指令登記，未經 Yang 重新核准不得啟用 Codex 執行。

## 三、教材補齊執行指令（原文要點，未執行）

對象：第一套《AI 零基礎入門》缺少的實際學生教材與素材。

開工前：

1. 進入 `C:\Users\USER\Documents\Codex\ai-study-lab-release`。
2. 先讀取現有 Course Player、20 課教材、routes、components、assets、Executable Validation、progress／access-control 結構，建立 existing-content inventory。
3. **已有內容禁止重做。**

補齊範圍（不得只新增 Markdown／課綱／文字稿）：

- 視覺教材
- Demo
- 互動實作
- 成果範例
- Quiz／Challenge
- Executable Validation
- PASS／FAIL
- 下載資源
- Progress Tracking

品質與版本紀律：

- 每完成一課立即執行 lint、typecheck、build、lesson route test 與 validation test。
- 失敗先找 Root Cause，只做最小修改，禁止大幅重構。
- 目前 Detached HEAD，**不得直接部署 Production**；先完成 STAGING-ready build 與驗證。

完工回報格式（只回報以下）：

- 實際完成課數／20
- 新增素材數
- 互動 Demo 數
- Validation PASS 數
- FAIL／Blocked
- changed files
- test evidence

> 「JUST DO IT。不要再提出課程規劃，直接生產。」

與現行狀態的對照（Muse 註記）：

- 現行已上線：20 課主影片（雙版本）、延伸教材一全部 20 課、Lesson 19 延伸教材二，均真實瀏覽器驗證；Yang 2026-12-21 決定延伸教材二做完後其他教材延伸暫停。
- 本指令要求的互動 Demo／Quiz／Executable Validation／Progress Tracking 等，屬另一層學生教材補齊，尚未執行；啟動前須 Owner 確認範圍、執行者（非 Codex 或重新核准）、以哪一份原始碼為基準（避免覆蓋現行 Production），並先做 existing-content inventory 避免重做已上線內容。

## 四、AI 教育市場日報停用（ChatGPT 回報）

- 當日「最新 AI 教育市場調查」無法可靠執行：該執行環境即時網路搜尋功能被停用，無法查核 2026-09-09 的最新課程、競品、價格、產品更新與來源日期。
- 為避免每天產生未驗證或過時情報，已先停用「AI 教育市場日報」。
- 等可用即時搜尋後再恢復，才符合「最新資訊＋來源＋日期＋不可猜測」標準。

註記：此為該環境當時的停用紀錄；是否恢復、由哪個 agent 執行，待 Owner 決定，不得以未查證情報冒充最新市場調查。

## 五、狀態與下一步

- 狀態：**OPEN**。準則已登記；盤點數字（路徑／HEAD／Detached HEAD／無 remote）未經 Muse 獨立查證；教材補齊未啟動；市場日報停用中。
- 下一步（待 Owner 核准）：確認 ai-study-lab-release 副本與現行 Production 的版本關係與原始碼基準 → existing-content inventory → 逐課補齊互動教材（STAGING-ready 先行）→ 依上列格式回報證據。
- 本登記不授權：Production 部署、Worker／DB／env 變更、啟用 Codex、恢復市場日報。
