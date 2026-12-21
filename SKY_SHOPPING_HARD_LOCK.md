# SKY Shopping — Production Stability & Deployment Governance HARD LOCK

保存日期：2026-12-20（Yang 提供，Asia/Taipei）
狀態：HARD LOCK，後續所有 AI Agent、Claude Code、Muse 及開發工作均必須遵守。
本次僅保存規則，未修改 Production、未 push、未 deploy、未刪除任何資源、未修改資料庫或環境變數。

## 一、最高治理原則

SKY Shopping Production 是正式營運商城。

穩定性、資料完整性、營運不中斷，優先於任何新功能開發。

未來不得因：
- 舊 Preview Deployment 失效
- Git Branch 整理
- Repository 清理
- Enterprise V2 開發
- 多商家功能整合
- Logistics 整合
- Vercel 設定調整
- Database Schema 更新

造成 Production 網站、商品、購物車、結帳、訂單、管理後台或 API 異常。

本規則為 HARD LOCK，後續所有 AI Agent、Claude Code、Muse 及開發工作均必須遵守。

## 二、Production 唯一基準

Production：
https://sky-shopping-v1.vercel.app

GitHub Repository：
https://github.com/codexyang/sky-shopping-v1

Production Branch：
main

規則：

1. Production 是唯一功能、UI、Route、API、Schema、Storage 基準。
2. 不得以舊 Dev、舊 Staging、舊 Preview 或歷史 Branch 覆蓋 Production。
3. 所有新功能必須以 Production Baseline 為起點。
4. Enterprise V2 僅允許經審核的 additive changes。
5. 禁止未經批准的 replace、rewrite、remove。
6. 每次開發前必須產出 Production Baseline Diff Report。

## 三、Production 部署保護

永久禁止 AI Agent 自行：

- Push Production Branch
- Deploy Production
- 修改 Production Environment Variables
- 修改 Vercel Production Settings
- 修改 Production Database
- 執行 Production db push / migrate
- 刪除 Production Deployment
- 刪除 Git Tags
- 刪除 Production Branch
- 執行可能造成資料遺失的 SQL

以上操作必須先提出完整變更計畫，等待 Owner 明確批准。

禁止將「已完成程式碼」等同「可以部署」。

## 四、Deployment Stability

建立正式部署管理機制：

1. Production 必須保留最近已知穩定的 Deployment。
2. 建立 Stable Deployment Registry。
3. 每次 Production Release 記錄：
   - Git Commit SHA
   - Deployment ID
   - Deployment URL
   - Release Timestamp
   - Database Schema Version
   - Environment Variables Version Reference（不得記錄 Secrets）
   - Test Results
4. Production Deployment 必須具備明確回復流程。
5. 禁止把單次 Hash Preview URL 當作永久測試入口。
6. Preview Deployment 失效不得影響 Production。
7. 建立穩定的 Staging Alias，並確認其生命週期與存取權限。
8. 禁止自動清理仍被正式回復流程依賴的 Deployment。

## 五、Staging / Production Parity

Staging 必須與 Production 保持：

- Route Parity
- UI Parity
- Component Parity
- API Parity
- Prisma Model Parity
- Database Table / Column / Index / FK Parity
- Storage Bucket Structure Parity

資料筆數可以不同。

任何新功能進入 Staging 前，必須先完成 Production Baseline Diff Report。

## 六、Release Gate

每次 Release 必須依序執行：

Production Baseline
↓
Diff Report
↓
Development Tests
↓
Staging Integration Tests
↓
Regression Tests
↓
Security / Merchant Isolation Tests
↓
Backup & Restore Readiness
↓
Owner Approval
↓
Production Deployment
↓
Post-Deployment Health Check

任何 Gate FAIL：

立即停止 Release。

不得跳過測試，不得以 AI 自我判斷取代 Owner Approval。

## 七、Production Health Monitoring

建立監控計畫，至少包含：

- Homepage HTTP Health
- Product API Health
- Cart Health
- Checkout Health
- Order API Health
- Admin API Health
- Database Connectivity
- Vercel Deployment Status
- Error Rate
- Database Backup Status

發現 Production 異常時：

1. 立即停止新部署。
2. 保留錯誤證據。
3. 確認是否影響客戶與訂單。
4. 依照既定 Recovery Plan 處理。
5. 不得直接重建商城或資料庫。

## 八、Backup & Disaster Recovery

Production 必須具備：

- Database Backup
- Storage Backup
- Git Repository Backup
- Environment Configuration Backup（不含明文 Secrets）
- Stable Deployment Recovery Reference
- Restore Drill

必須驗證：

1. Production Database 可以 Restore。
2. Storage 檔案可以 Restore。
3. Restore 後 Schema 一致。
4. Restore 後關鍵 API 正常。
5. 回復到最近可用的穩定狀態。

不得只以「Backup 存在」宣稱 Disaster Recovery PASS。

必須以實際 Restore Drill 證據為準。

## 九、事故防範

任何涉及以下操作：

- Branch Delete
- Repository Cleanup
- Deployment Delete
- Vercel Project Change
- Database Schema Change
- Production Promotion

必須先執行：

Read-only Inventory
→ Dependency Analysis
→ Diff Report
→ Risk Assessment
→ Owner Approval

禁止直接執行。

## 十、目前立即執行任務

本階段僅允許唯讀盤點及文件更新。

請：

1. 檢查現有 Production Stability 保護機制。
2. 檢查 Vercel Deployment 保留與回復機制。
3. 檢查 Production Branch 保護。
4. 檢查 Git Tags 與 Stable Commit。
5. 檢查 Database Backup 與 Restore Drill 狀態。
6. 檢查是否有自動清理 Deployment 的設定。
7. 檢查目前 Staging 是否有穩定 Alias。
8. 建立 Production Stability Gap Report。
9. 更新 MASTER_MAP、PROJECT_STATUS、SAOS、CHANGELOG。
10. 提出必要的修正計畫。

禁止：
- 修改 Production
- Push
- Deploy
- Delete
- db push
- migrate
- 修改任何 Environment Variables
- 修改任何正式系統設定

本次只讀盤點。

最後輸出：

- Production Stability Status
- Deployment Protection Status
- Backup / Restore Status
- Staging Alias Status
- Stability Gap Report
- Risk Level
- Recommended Actions
- PASS / FAIL

完成後等待 Owner 批准。

---

## 相關背景（2026-12-20 凌晨診斷，唯讀）

- 舊 Preview https://sky-shopping-v1-5ihk34f40-pegasustour-s-projects.vercel.app 回 404 DEPLOYMENT_NOT_FOUND，該單次 hash deployment 已不存在，無法復活；不得以此認定程式碼遺失。
- Production https://sky-shopping-v1.vercel.app HTTP 200，但 Yang 截圖顯示首頁「載入發生錯誤／系統暫時無法回應」，初步判斷為 PostgreSQL 資料庫連線失效導致商品查詢拋錯（靜態頁正常）；確切錯誤碼需 Vercel runtime logs，Muse Vercel connector 未連接，尚未證實。
- Claude 唯讀報告：程式碼完整零遺失，origin/main 為 Production 基準，Enterprise V2 對 Production 為純增量（additive-only）。
- SKY Shopping 後續由 Claude 執行；不得使用已退訂的 Codex（Yang 2026-12-20 03:03 指示）。
