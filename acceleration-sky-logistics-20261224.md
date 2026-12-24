# SKY Shopping／Logistics 加速審查（唯讀）

日期：2026-12-24（Asia/Taipei）  
範圍：唯讀盤點；遵守 SKY HARD LOCK，未改 Production／env／DB，未部署。

## 結論

7 天內最有機會進入「受控營運」的是 **SKY Shopping 小流量公測續行**，不是全面正式營運、供應商導入或直播推廣。Logistics 因功能、DB、部署版本與 E2E 證據不足，先做備份實跑與唯讀盤點，不承諾 7 天上線。

受控營運定義：既有 Production 不擴大承諾；只開放已知使用者／小流量瀏覽與受控測試訂單；備份、Restore Drill、告警、Release Gate、交易 E2E、回滾證據齊全後，才由 Owner 放行下一階段。

## 現況

### SKY Shopping
- 公開 beta、尚未正式營運；Production `https://sky-shopping-v1.vercel.app`，repo `codexyang/sky-shopping-v1`，main 為唯一基準。
- 2026-12-21 Supabase Resume 後商品恢復；2026-12-24 08:48 唯讀監看正常：商品載入、`/api/visitors` 正常、無新 Vercel runtime error。網站正常不等於可正式營運。
- Release Gate 仍 FAIL：workflow 在 `prisma generate` 前跑 tsc/test，另有 `gate.test.ts` NODE_ENV readonly 錯誤；分支修復尚未證實完成。
- 已知一張 public table 未開 RLS 待修；交易、付款、訂單、Email、後台完整 E2E 與 6–8 小時 soak 未完成。
- HOLD：供應商導入、直播推廣、AI 銷售擴張。

### SKY Logistics
- Production 外部表單頁曾唯讀確認可存取；repo `codexyang/sky-logistics-system`。
- DB、API、部署版本、後台流程、測試與已知問題多為 UNKNOWN；不能憑頁面可開判定可營運。
- 物流 env 已搬出 TCC 並驗證可讀，但真實備份尚未實跑證實。

### INC-2026-001
- OPEN／HIGH。Mall 備份自 2026-07-23、Logistics 自 2026-06-24 長期靜默失敗；最近 Restore Drill 證據停在 2026-06-24。
- Healthchecks Stage A 已接上，DOWN 告警 2026-12-21 實測送達；監控完成不等於備份修好。
- Mall pooler 待 Yang 本機填入；Restore Drill 隔離目標未定（本機無 Postgres／docker）。

## 並行分工（最小人力）

| 線 | 負責 | 工作 | Owner 參與 |
|---|---|---|---|
| A 備份／DR | Claude 執行、Muse 驗收 | Mall/Logistics 備份實跑、完整性、隔離 Restore Drill、告警實測 | 只在本機填 pooler、核准隔離目標 |
| B Release Gate | Claude 分支、ChatGPT 風險審查 | 修 workflow 順序與 gate.test.ts；分支全綠、diff 審查 | 只核准合併／部署 |
| C 交易 E2E | Muse 設計與驗收、Claude 修復 | 商品、搜尋、購物車、結帳、訂單、付款、Email、後台、RLS | 只看證據包與放行 |
| D Logistics | Muse 唯讀盤點、Claude 備份 | repo/DB/API/部署/流程盤點；備份實跑與還原 | 只核准受控測試 |

禁止多 agent 同時改同一 Production 路徑；每線獨立分支／證據，Muse 統一整合。

## 7 天計畫

- Day 1：Owner 本機填 Mall pooler；選定 Restore Drill 隔離目標；Claude 開 Release Gate 分支；Logistics 唯讀盤點啟動。
- Day 2：Mall/Logistics 手動備份實跑＋checksum／表數／大小完整性；Release Gate 分支 CI 全綠。
- Day 3：隔離 Restore Drill（schema、資料筆數、商品／訂單 API、RLS、Storage/Auth/Edge 適用範圍）；失敗即止損，不進營運。
- Day 4：受控交易 E2E（測試商品／測試訂單／付款沙盒或最小額、Email、後台、取消／退款路徑）；RLS 缺口修復方案審查。
- Day 5：6–8 小時 soak、告警送達、錯誤率、訂單付款對帳、回滾演練。
- Day 6：證據包、風險清單、營運 SOP、值班／告警聯絡、GitHub 同步讀回。
- Day 7：Owner 放行小流量受控營運；未過任一 P0 門檻則維持 beta/HOLD，不硬上線。

## 證據門檻（任一 FAIL 即停）

1. 連續備份成功＋完整性驗證，Healthchecks 只在 PASS 後送心跳。
2. Restore Drill 在隔離環境成功，資料與權限可查，不只檔案存在。
3. Release Gate 分支全綠，diff 最小，Owner 核准後才合併／部署。
4. 交易 E2E 全鏈路證據：訂單、付款、Email、後台、取消／退款、對帳。
5. RLS／租戶隔離驗證；public table 缺口關閉或有 Owner 接受的風險紀錄。
6. Soak 無 P0 錯誤，告警實際送達，回滾步驟可執行。
7. 所有操作數據、版本、測試與 log 摘要去識別化上傳 GitHub 並讀回；secret／個資不上傳。

## 決策建議

先押 SKY Shopping 受控營運，Logistics 同步補證據但不搶主線。Owner 只做三件事：本機填 pooler、核准 Restore Drill 目標、Day 7 放行。其餘由 agent 並行完成並以證據回報。
