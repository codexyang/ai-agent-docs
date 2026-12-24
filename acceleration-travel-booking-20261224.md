# 飛馬旅遊網與訂車系統加速審查（2026-12-24）

## 結論
7 天內不要重做旅遊網，也不要等 DELUX 完整收尾才接單。最小路徑是把既有網站當「可信展示＋結構化詢價入口」，把網站訂單通知補到可營運，LINE 只做人工確認與備援；DELUX shadow/狀態機平行驗證，不阻塞接單。先賣已能履約的機場接送、包車與客製行程詢價，不承諾未具甲種旅行社資格的揪團/套裝旅遊。

## 現況與證據
- 旅遊網與訂車同 repo `codexyang/pegasustour-v1-5`、同網域 `https://pegasustour-v1-5.vercel.app/`，旅遊頁 `/travel`、訂車頁 `/booking`；registry 資料為 2026-12-19 唯讀盤點，頁面當時可達，含「100 個國內旅遊套裝」與 AI 推薦宣稱，現行內容新鮮度、產品資料來源、詢價流程仍 UNKNOWN，須上線前逐頁核對，不可沿用未驗證宣稱。
- 網站訂單已能建單並寄 email+Excel 至營運信箱（測試單 PG20261222173732，2026-12-23 查證），但工作群 LINE 通知未送達；Vercel 變數存在，不可重設 Gmail 變數。阻塞是 notifyLine 錯誤證據與 LINE_TARGET_ID 目標類型未查清；Claude「舊 OA 不相容」說法未證實。
- LINE Production `6e81a3fd` 已上線自動建單與重複單回覆，但送機/fresh-order Card1 未修，Production LOCK。Staging B7806–B7811 連續 FAIL；shadow 已部署 Staging `06760fa8...`，live SHADOW_DIFF/KV 尚無證據。不得把 LINE AI 當唯一接單入口宣傳。
- 通知分工既定：Vercel LINE_TARGET_ID→工作群；Worker HUMAN_NOTIFY_LINE_TO→Yang 個人。WorkDo 僅手機 App、無 connector，派車仍靠 Gmail/人工確認；自動進 WorkDo 不是 7 天目標。
- 內容資產已存在：每日六平台貼文、footer 導向 LINE @pegasustour、小旅 @263oqygs、WhatsApp 與預約網站。問題不是缺內容，而是網站承接、通知可靠性與轉換量測未閉環。

## 7 天最小路徑
### Day 1：凍結範圍與真相盤點
- 只保留三個可賣入口：四機場接送、包車/企業接送、客製行程詢價。旅遊頁過期活動、未核實「100 套裝」、價格/飯店/日期宣稱先下架或改詢價，不新增功能。
- 盤點首頁、/travel、/booking、聯絡/LINE 連結、手機版、表單欄位與錯誤訊息；截圖存證。確認正式網域/SEO 現況（title、description、canonical、sitemap、robots、OG）只做缺口清單。

### Day 2：補網站通知閉環（唯一 P0 工程）
- 只查 PG20261222173732 對應 notifyLine log、LINE API HTTP status/body（去識別化）、target 類型；不改 Gmail 變數、不猜 target。
- 修復後在 Preview/Staging 用合成單驗證：建單、訂單庫 read-back、email+Excel、工作群 LINE、客人確認訊息、重送不重複建單。測試單標記勿派車並取消。
- 若 LINE 工作群 48 小時內無法證明送達，備援上線：網站表單成功後同時 email 營運信箱＋Yang 個人通知＋後台待處理清單；頁面明示「送出後由專人 LINE 確認」，不宣稱即時自動成立。

### Day 3：轉換頁最小修正
- 首頁第一屏只講桃園、松山、台中、高雄四機場接送、包車、客製行程；CTA 固定三個：LINE 預約 @pegasustour、網站填單、WhatsApp。旅遊詢價導小旅 @263oqygs，不混帳號。
- 表單只收必要欄位：服務類型、日期時間、起訖點、航班、人數、行李件數與28吋以上件數、姓名、電話/LINE、備註。送出後顯示案件編號與下一步；驗證錯誤可修正，不清空已填資料。
- 信任內容只放可證實項目：車型照片、服務範圍、流程、取消/改期規則（Yang 核准版）、常見問題；不編評價、價格、飯店或保證。

### Day 4：內容/SEO 最小集
- 準備 6 篇可索引頁面：桃園、松山、台中、高雄機場接送、台灣包車一日遊詢價、海外華人來台客製行程。每篇一關鍵字、真實資訊、CTA、footer 連結；不批量產生薄內容。
- 每日社群貼文帶 UTM 到對應頁面；Threads 最多5連結。內容沿用既有 pillars，但每篇落到接送/包車/詢價。
- 量測頁面瀏覽、LINE/WhatsApp 點擊、表單開始/送出、案件編號、人工確認、成交/未成交原因。沒有量測不擴大投放。

### Day 5：營運 SOP 與人工備援
- 狀態固定：NEW→CONTACTED→QUOTED→CONFIRMED→DISPATCHED→DONE/CANCELLED。網站/LINE/人工來源進同一清單；確認前不派車，衝突未解不報價/不建正式單。
- 每日兩次巡檢 NEW 案件，逾時未聯絡告警；Yang 駕駛時只看摘要。WorkDo 人工派車，不做整合。
- 客人備忘在人工確認後發送，欄位與訂單一致；司機/車牌未定寫「派車後通知」。

### Day 6：受控上線驗收
- 合成矩陣：接機、送機、包車、旅遊詢價、缺欄位、重複送出、手機版、LINE/WhatsApp 連結、通知失敗備援。每案保存時間、案件編號、截圖/log、取消證據。
- 門檻：表單成功、通知送達、無重複建單、無舊資料污染、錯誤可恢復。任一 P0 失敗，只上展示與 LINE 詢價，不宣傳網站自動接單。

### Day 7：小流量擴大接單
- 先用既有 FB/Threads/IG 與 footer 推廣，不買廣告；觀察48–72小時詢價量、回覆時間、成交率、通知失敗率。
- 達標才擴 SEO 與企業包車頁；未達標先修承接，不加新系統。

## 與 DELUX 的邊界
- DELUX 繼續 shadow 與確定性狀態機；網站表單是結構化入口，不依賴 AI 萃取。共用欄位契約：service/date/time/pickup/destination/airport/terminal_raw/terminal_code/passengers/luggage_total/luggage_28plus/flight/name/phone/remarks/source/status。
- 網站案件先人工確認，不觸發 DELUX Card1/Card2；DELUX 驗收通過後才接回同一訂單核心。
- 不重做訂單庫、不換框架、不做 CRM/AI銷售、不整合 WorkDo、不做付款。先證明有詢價、能通知、能確認、能派車。

## 阻塞與決策
- P0：網站工作群 LINE 通知證據；旅遊頁內容真實性；正式網域/SEO 現況；取消/改期與報價規則需 Yang 核准。
- 未具甲種旅行社資格前，不合法揪團、不把客製詢價包裝成已成立套裝旅遊；價格/飯店/日期不得未核准鎖定。
- Production 變更仍需 Yang 明確授權與部署前再確認；本報告未發布、未改 Production。

## 成功定義
不是網站改版完成，而是客人能手機完成詢價/填單，營運端即時收到通知，人工能在同一清單確認、報價、派車，每步有案件編號與證據；DELUX 未穩定也不漏單。
