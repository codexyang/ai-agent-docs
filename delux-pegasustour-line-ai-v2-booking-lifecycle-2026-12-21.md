# DELUX／Pegasustour LINE AI V2.0 — V1.5 基礎擴充與訂單生命週期

登記日期：2026-12-21 14:01（Asia/Taipei）
來源：Yang 貼上 ChatGPT 對話（2026-12-21 14:00），Muse 整理登記
狀態：OPEN（設計／方向已登記；實作與驗收未驗證，不得寫 PASS）
同步：AGENT-SYNC v1.8 摘要與事件紀錄

## Owner（Yang）指示（已確認方向）

1. 我們自己有訂車系統；客人訂單要接到自家訂車系統，完成確認，再發送 Email 到信箱留存，日後可追查；再進入預約系統寫入，可以隨時提醒查看。
2. V2.0 不是另外再開發，是把 V1.5 的基礎再往前拓展，變成更高級的系統。
3. 不要另外再花時間，以現有的為基礎再加強功能。

## 版本定義（ChatGPT 整理，依 Owner 指示）

- **V1.5 = 已驗證安全基準（VERIFIED／LOCKED BASELINE）**：保留所有已驗證能力，不推倒、不重寫成熟功能；v1.5 Tag 保留作為 Rollback 點。
- **V2.0 = V1.5 原地向上擴充**：在 V1.5 底座上增加更高階能力，做到一定成熟度後版本號升為 V2.0；不是第二套程式，禁止為升級而重寫已經 PASS 的功能。
- 工程方式：不做大重構；每次只增加一個能力，立即測試；原有 V1.5 Regression 必須保持 PASS；失敗退回 v1.5 基準，不讓新增功能弄壞已能工作的客服。
- 持續以 LINE 真實測試 V1.5；發現問題直接修進升級線，並把問題變成固定 Regression Case。

貼文主張的基準識別（**未經 Muse 獨立驗證**，開工前須查證）：

- Commit：`7eacfe7`
- Cloudflare：`03f885b9-1028-4ca6-9ee8-f7b26e8866a0`
- 貼文主張已真實驗證 PASS：「一般 AI 客服 → 轉人工 → Axxx → AI Pause → 人工完成 → AI Resume」。

> 版本命名待查證：既有紀錄另有 DELUX 2.2／V2.3 治理要求、V2.5 雙引擎文案、GitHub HANDOFF v2.10.1（2026-09-11）等說法。本文件 V1.5／V2.0 指 Pegasustour LINE AI 這條升級線；與 DELUX 商品版號的對應關係未確認，不得混用或假定相同，須以現行 Worker／repo／log 查證後再登記。

## 訂單生命週期（V2.0 核心主流程，設計）

```text
客戶 LINE 詢問／訂車
→ AI 收集訂車資料
→ Booking Core 檢查完整性
→ 客戶確認「資料正確」
→ 建立
→ 送進 Pegasustour 自家訂車系統
→ 人工／系統確認可承接
→ 正式確認訂單
→ 產生真正 Order ID
→ Email 寄送訂單確認＋留存
→ 寫入預約／行程管理系統
→ 建立日期／時間提醒
→ 後台可搜尋、查看、追蹤
→ 接送完成
→ 訂單 CLOSED
```

模組命名（ChatGPT 建議）：**Booking Fulfillment Pipeline**
`LINE → Booking → Backend Confirmation → Email → Reservation → Reminder → Audit`

定位：Pegasustour AI Customer Service + Booking Operations System；LINE AI 不停在「客服聊天」，要進入訂車營運流程，成為會工作的 AI 員工／AI Agent。自家系統同時是高級版商品的母體／Enterprise Demo：銷售給其他產業時，把「訂車系統」換成客戶自己的預約、CRM、訂單、ERP，核心 Engine 不重做。

## 硬規則：客戶確認 ≠ 訂車完成

- 客戶在 LINE 說「確認」，只代表「我確認 AI 整理的日期、時間、上下車地點、人數等資料正確」，不代表訂車完成。
- 此時系統只能回「資料已確認，正在為您建立預約」，**不得**回「訂車成功」。
- 只有 Booking Backend 真正建立訂單並回傳成功後，LINE AI 才能說「預約已成立／已確認」，並提供真正的訂單編號。
- AI 永遠禁止自己生成訂單編號（如 T001）、價格，或假裝訂單已成立。
- 與既有 Conflict Detection 規則一致：衝突未解，不確認、不報價、不下單。

## 訂單證據鏈（設計）

- 同一筆真實 Order ID（範例格式 `PG20260920-001`，僅為貼文範例）貫穿：LINE Conversation、Booking System、Email Confirmation、Reservation Calendar、Customer Record、Dispatch／Driver（未來）、Audit Log。
- 日後可用姓名／電話／Email／Order ID／日期查回完整紀錄，不靠翻 LINE 聊天。
- Booking DB 是訂單的 Single Source of Truth；Email 是留存證據與通知渠道，不是訂單主檔。

## 預約、提醒與後台（設計）

- 提醒是營運工作流，不只是寫進行事曆：
- `BOOKED` → 前 24 小時提醒檢查訂單 → 前 12 小時檢查司機／車輛／航班資料 → 前 3 小時 Operational Reminder → 服務完成 `COMPLETED`；異常 → `HUMAN ACTION REQUIRED`。
- 後台應可直接看到：今日訂單、明日訂單、待確認、已確認、待派車、進行中、已完成、取消、異常。

## V2.0 擴充清單（在 V1.5 底座上增加）

保留：現有 AI 客服、Booking Core、人工接管 Axxx、AI Pause／Resume、Reply Guard。

增加：

- 訂車資料完整性強化、客戶確認資料
- 接自家訂車系統、Backend 建立真正訂單、真實 Order ID
- Email 確認＋留存、寫入預約系統、行程提醒
- 訂單搜尋／追蹤、Audit Log
- State Isolation 強化、Reply Guard／Failover、人工接管強化
- 後續：派車／司機／CRM

## 商品分級（ChatGPT 提案，未經 Owner 核准定案）

| 能力 | 入門版 | 進階版 | 高級版 |
|---|---|---|---|
| AI FAQ | ✓ | ✓ | ✓ |
| 人工接管 | ✓ | ✓ | ✓ |
| 客戶資料收集 | 基本 | ✓ | ✓ |
| 預約資料收集 | — | ✓ | ✓ |
| 串客戶 Booking System | — | 選配 | ✓ |
| Backend 真實建立訂單 | — | —／選配 | ✓ |
| Email 訂單確認 | — | ✓ | ✓ |
| 預約／行程寫入 | — | ✓ | ✓ |
| 自動提醒 | — | ✓ | ✓ |
| CRM／會員 | — | — | ✓ |
| 派車／司機 | — | — | ✓ |
| API／ERP | — | — | ✓ |
| Audit Trail | 基本 | ✓ | 完整 |

Pegasustour 自己直接使用高級版架構。

## 驗收證據要求（登記原則）

以下未取得證據前，一律 OPEN／未驗證，不得登記 PASS：

1. 現行基準查證：Worker 版本、repo commit、v1.5 Tag／Rollback 點實際存在且可退回。
2. 真實 LINE E2E：收集資料 → 客戶確認資料 → Backend 建立訂單 → 真實 Order ID 回傳 → LINE 回覆成立，順序不可顛倒。
3. Email 實際送達且內容與訂單一致；預約系統寫入可 read-back；提醒實際觸發送達。
4. 後台以 Order ID／姓名／電話／日期查回同一筆紀錄；Audit Log 完整。
5. 失敗路徑：Backend 失敗／衝突未解時，AI 不得宣稱成立、不得自編編號或價格，須轉人工或明確告知未完成。
6. V1.5 Regression 全數保持 PASS（客服、轉人工 Axxx、Pause／Resume、Reply Guard）。

## 與既有工作線關係

- AGENT-SYNC 工作線 2（AI 客服 DELUX）：本文件補上版本定義與訂單主流程；「尚未商轉、驗收項目未完成」的既有判定不因此改變。
- AGENT-SYNC 工作線 6（訂房／預約／線上預訂整合）：訂車訂單生命週期以本文件為準；訂房（飯店）整合仍未建立，價格／飯店不得未經 Yang 鎖定。
- Production／部署變更仍須 Owner 核准；本登記不授權任何部署、DB 或 env 變更。
