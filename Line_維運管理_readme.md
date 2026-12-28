# 專案維運管理系統（Project Maintenance Management System）

以 Google 生態系模組化建置的專案維運工單管理系統，整合 **Google Sheets 資料庫**、**Google Apps Script 後端 API／排程／Webhook**、**GitHub Pages 獨立網頁管理介面**、**LINE Bot 官方帳號**、**Gmail 通知** 與 **Google Drive 附件儲存**。

---

## 系統架構與檔案清單

### 服務元件

| 元件 | 技術／位置 | 用途 |
| :--- | :--- | :--- |
| 資料庫 | Google Sheets | 儲存工單、封存工單、設定、收件人、維護期間與寄信紀錄 |
| 後端 API 與 Webhook | Google Apps Script（Web App） | 提供登入驗證、CRUD API、LINE Bot Webhook 與定時排程 |
| 前端管理介面 | GitHub Pages（`https://sunchen1224.github.io/MA_Mgt/`） | 提供獨立可共用網址，搭配密碼登入驗證 |
| LINE 機器人 | LINE Official Account「專案維運管理」（`@505lwsfi`） | 支援手機端建立、查詢、指派、修改、刪除工單與上傳照片 |
| 附件儲存 | Google Drive（`專案維運管理_附件` 資料夾） | 存放由 LINE 上傳的現場圖片並回寫共用連結 |
| 郵件通知 | Gmail（`GmailApp.sendEmail`） | 手動回信、到期提醒、每週追蹤彙整與維護到期提醒 |

### 程式模組

| 檔名 | 存放位置 | 功能說明 |
| :--- | :--- | :--- |
| `Code.gs` | Google Apps Script | 核心 API、密碼與 Token 驗證、工作表初始化與自動欄位遷移、手動寄信、到期提醒、LINE Bot Webhook |
| `index.html` | GitHub（`sunchen1224/MA_Mgt`） | 獨立前端管理介面（登入頁、KPI 儀表板、篩選、工單 CRUD、系統設定、手動寄信） |
| `WeeklyFollowUp.gs` | Google Apps Script | 獨立模組（前綴 `wf_`），每週五 15:00 依優先級彙整未結案工單並寄送追蹤信 |
| `WeeklyArchive.gs` | Google Apps Script | 獨立模組（前綴 `wa_`），每週五 18:00 將「已結案」工單搬移至 `Archived` 工作表 |
| `MaintenanceReminder.gs` | Google Apps Script | 獨立模組（前綴 `mr_`），每日 09:00 檢查系統維護到期日，到期前 30 天寄送一次提醒 |

---

## Google Sheets 資料表結構

共包含 **7 張工作表**（執行 `setupSheets()` 會自動建立與對齊欄位，`Archived` 則於首次封存時自動建立）：

### 1. `Tickets`（進行中工單，共 17 欄）

| 欄位 | 說明 |
| :--- | :--- |
| `ticket_id` | 工單編號（格式：`TK-YYYYMMDD-XXX`） |
| `reported_at` | 叫修時間（位於 `ticket_id` 後方 B 欄，新增時未填預設當下時間） |
| `system_name` | 系統名稱（對應 `Settings` 的 `SYSTEM_OPTIONS`） |
| `customer_name` | 客戶名稱（對應 `Settings` 的 `CUSTOMER_OPTIONS`，網頁也支援自行輸入） |
| `title` | 工單主旨 |
| `description` | 問題說明 |
| `priority` | 優先級（`高` / `中` / `低`） |
| `status` | 工單狀態（預設：`待處理` / `處理中` / `待客戶確認` / `已結案`） |
| `assignee` | 處理人員姓名（位於 `status` 後方） |
| `assigned_at` | 指派時間戳記（指派或變更處理人員時自動寫入當下時間） |
| `handling_log` | 處理紀錄 |
| `attachment_url` | 附件網址（多筆以換行分隔） |
| `due_time` | 到期時間（變更時會自動將 `reminded` 重置為 `FALSE`） |
| `notify_email` | 單一工單指定提醒 Email（優先序高於系統預設收件人） |
| `reminded` | 是否已寄送到期提醒（`TRUE` / `FALSE`） |
| `created_at` | 建立時間 |
| `updated_at` | 最後更新時間 |

### 2. `Archived`（已封存工單，共 18 欄）

欄位與 `Tickets` 完全相同，並在最右側多出一欄 `archived_at` 記錄封存時間。無需手動建立，`WeeklyArchive.gs` 首次執行時會自動建立（若已存在，`setupSheets()` 也會自動同步補齊 `reported_at`、`assignee`、`assigned_at`）。

### 3. `Settings`（系統全域設定，共 3 欄：`key` / `value` / `note`）

| `key` | 說明 | 備註 |
| :--- | :--- | :--- |
| `SYSTEM_OPTIONS` | 系統名稱清單（例如：`證交所,故宮,臺酒`） | 支援全形／半形逗號 `,` `，`、頓號 `、`、分號 `;` `；` 與換行分隔 |
| `CUSTOMER_OPTIONS` | 客戶名稱清單（與系統名稱獨立維護） | 支援全形／半形分隔符號，並自動去除空白與重複項目 |
| `STATUS_OPTIONS` | 工單狀態清單（預設：`待處理,處理中,待客戶確認,已結案`） | 支援全形／半形分隔符號 |
| `DEFAULT_REMINDER_EMAIL` | 預設提醒收件人 | 當工單與系統皆未設定收件人時使用 |
| `REMINDER_LEAD_MINUTES` | 到期前幾分鐘觸發提醒 | 例如 `60` 或 `1440`（前 1 天） |
| `WEEKLY_CC_EMAIL` | 每週追蹤信副本收件人 | 支援全形／半形逗號或分號分隔 |

### 4. `SystemRecipients`（各系統預設收件人，共 3 欄）

| 欄位 | 說明 |
| :--- | :--- |
| `system_name` | 系統名稱（由 `SYSTEM_OPTIONS` 自動同步新增） |
| `recipient_emails` | 該系統預設收件人清單（支援全形／半形分隔） |
| `note` | 備註 |

### 5. `SystemMaintenance`（各系統維護起迄日，共 4 欄）

| 欄位 | 說明 |
| :--- | :--- |
| `system_name` | 系統名稱（由 `SYSTEM_OPTIONS` 自動同步新增） |
| `maint_start` | 維護開始日（`YYYY-MM-DD`） |
| `maint_end` | 維護結束日（`YYYY-MM-DD`） |
| `reminded_end_date` | 已寄送過提醒的到期日（若將 `maint_end` 改為新日期，會自動清空並重新啟用提醒） |

### 6. `Admins` 與 `EmailLogs`

* `Admins`：`line_user_id`、`name`、`email`、`role`、`active`
* `EmailLogs`：`sent_at`、`ticket_id`、`to_email`、`cc_email`、`subject`、`mail_type`、`operator_email`

---

## 從零建置與部署流程

### 步驟 1：建立 Google Sheets 與 Apps Script

1. 新增一份 Google 試算表，命名為「專案維運管理系統」。
2. 點選上方選單 **擴充功能 → Apps Script**。
3. 將 `Code.gs` 完整貼上並儲存，再依序新增 `WeeklyFollowUp.gs`、`WeeklyArchive.gs`、`MaintenanceReminder.gs` 三個指令碼檔案。

### 步驟 2：設定指令碼屬性（Script Properties）

在 Apps Script 左側 **專案設定（齒輪）→ 指令碼屬性 → 新增指令碼屬性**：

| 屬性名稱 | 說明 |
| :--- | :--- |
| `LINE_CHANNEL_ACCESS_TOKEN` | 至 LINE Developers Console 取得之 Long-lived Channel Access Token |
| `WEB_APP_PASSWORD` | 獨立網頁管理介面的登入密碼（請勿寫死在 `index.html` 中） |

### 步驟 3：執行初始化 `setupSheets()`

1. 在 Apps Script 上方函式選單選擇 `setupSheets`。
2. 點擊 **執行** 並完成 Google 帳號授權。
3. 執行後會自動建立或對齊所有工作表與欄位（不會覆蓋既有的 `SYSTEM_OPTIONS` 等設定值）。

### 步驟 4：部署 Apps Script Web App

1. 點擊右上角 **部署 → 新增部署作業**。
2. 類型選擇 **網頁應用程式**：
   * 執行身分：**我**
   * 誰可以存取：**所有人**
3. 點擊 **部署**，複製產生的網頁應用程式網址，確認結尾**必須是 `/exec`**。
4. 未來每次修改 `.gs` 程式碼後，務必使用 **部署 → 管理部署作業 → 編輯（鉛筆）→ 版本選「新版本」→ 部署**，才不會變更網址且確保新版上線。

### 步驟 5：部署 GitHub Pages 前端介面

1. 確認 `index.html` 中的 `API_URL` 已填入步驟 4 結尾為 `/exec` 的網址。
2. 前往 GitHub 專案 `sunchen1224/MA_Mgt`，切到 **`<> Code`** 頁籤（請勿停留在 `Actions` 頁籤）。
3. 上傳或編輯 `index.html` 並 **Commit changes**。
4. 前往 **Settings → Pages** 啟用從 `main` 分支部署，完成後即可透過 `https://sunchen1224.github.io/MA_Mgt/` 存取。

### 步驟 6：串接 LINE Bot Webhook

1. 至 LINE Developers Console → 專案維運管理（`@505lwsfi`）→ **Messaging API**。
2. 將 **Webhook URL** 設為步驟 4 的 `/exec` 網址，並開啟 **Use webhook**。
3. 關閉自動回覆訊息（Auto-reply messages），避免與 Bot 回覆衝突。
4. 在 LINE 中輸入 `＃說明`，若收到指令清單即代表串接成功。

---

## 排程觸發器設定

| 排程函式 | 建議頻率／時間（`Asia/Taipei`） | 建立方式 | 功能 |
| :--- | :--- | :--- | :--- |
| `checkDueReminders` | 每 30 分鐘或每小時 | 於 Apps Script「觸發條件」手動新增 | 寄送即將到期或已逾期的工單提醒信 |
| `sendWeeklyPriorityDigest` | 每週五 15:00 | 執行一次 `setupWeeklyFridayTrigger()` | 依優先級彙整未結案工單並通知各系統收件人 |
| `archiveClosedTickets` | 每週五 18:00 | 執行一次 `setupWeeklyArchiveTrigger()` | 自動將 `已結案` 工單移至 `Archived` 工作表 |
| `checkMaintenanceExpirations` | 每日 09:00 | 執行一次 `setupDailyMaintenanceTrigger()` | 維護到期前 30 天（1 個月）寄送一次續約提醒 |

---

## 日常操作與設定說明

### Web 管理介面

* **登入驗證**：輸入 `WEB_APP_PASSWORD` 登入後，後端會簽發隨機 Token 並存放於 `CacheService`（效期 6 小時）。
* **KPI 儀表板**：點擊「全部工單、待處理、處理中、待客戶確認、已結案、已逾期」任一卡片即可即時篩選對應工單。
* **系統與客戶篩選**：
  * 頂部系統標籤會同步顯示維護剩餘天數（綠色正常／黃色 30 天內／紅色已到期）。
  * 可透過 **「＋ 新增系統」** 與 **「＋ 新增客戶」** 直接擴充清單；新增系統時會自動同步至 `SystemRecipients` 與 `SystemMaintenance`。
* **工單 CRUD**：
  * 新增工單時，`叫修時間` 預設帶入當下時間；`客戶名稱` 可下拉選擇或自行輸入。
  * 編輯處理人員（`Assignee`）時，若未手動指定 `指派時間`，後端會自動寫入當下時間戳記。
  * 列表與搜尋框皆支援檢視／搜尋處理人員與叫修時間。
* **系統設定彈窗**：可一次編輯 `CUSTOMER_OPTIONS` 客戶清單、各系統預設收件人 Email（支援全形／半形分隔）以及各系統維護起迄日。
* **手動寄信**：在任一工單點擊「寄信」，會自動預帶工單收件人（依序為 `notify_email` → `SystemRecipients` → 留空手動填寫）與工單內容，並可動態輸入外部收件人與副本 CC。寄出後會記錄至 `EmailLogs`。

### LINE Bot 指令一覽

所有指令皆以 **`＃`** 或 **`#`** 開頭（非前綴的一般聊天訊息會自動忽略）；分隔符號支援**全形 `｜` 與半形 `|`**。

| 指令格式 | 別名 | 說明 |
| :--- | :--- | :--- |
| `＃說明` | `＃help` | 顯示所有可用指令清單 |
| `＃我的ID` | — | 查詢自己的 LINE User ID |
| `＃查詢 [關鍵字或狀態]` | — | 查詢工單（不加關鍵字時預設列出未結案工單，最多 10 筆） |
| `＃工單 <編號>` | — | 查看單一工單完整詳情（含叫修時間、處理人員與指派時間） |
| `＃新增 系統\|客戶\|主旨\|優先級\|到期\|說明` | `＃建單` | 建立新工單，並自動將該工單設為 10 分鐘內的圖片上傳目標 |
| `＃指派 <編號> <處理人員>` | `＃Assign`、`＃分配` | 指派處理人員並自動寫入 `assigned_at` 時間戳記 |
| `＃修改 <編號>\|欄位=值\|...` | `＃更新` | 修改工單欄位（支援：`叫修`、`系統`、`客戶`、`主旨`、`說明`、`優先級`、`狀態`、`處理人員`、`紀錄`、`到期`、`信箱`） |
| `＃刪除 <編號>` | `＃刪單` | 刪除指定工單 |
| `＃狀態 <編號> <新狀態>` | — | 快速變更工單狀態 |
| `＃新增系統 <名稱>` | — | 新增系統選項並同步至 `SystemRecipients` 與 `SystemMaintenance` |
| `＃新增客戶 <名稱>` | — | 新增客戶選項至 `Settings` 的 `CUSTOMER_OPTIONS` |
| `＃上傳圖片 <編號>` | `＃傳圖` | 設定 10 分鐘內傳送的照片自動存至 Google Drive 並附加至該工單 |
| `＃圖片 <編號> <網址>` | — | 手動將圖片網址附加至工單 |

---

## 常見問題與維運注意事項

1. **連線失敗或 API 無法呼叫**
   * 確認 `index.html` 中 `API_URL` 結尾必須是 `/exec`（不能漏掉 `c` 變成 `/exe`）。
   * 確認 Apps Script 部署權限為「誰可以存取：**所有人**」，且更新程式碼後有發佈「**新版本**」。
   * 前端 `fetch()` 必須維持 `Content-Type: text/plain;charset=utf-8`，避免瀏覽器觸發 CORS `OPTIONS` 預檢失敗。
2. **複製貼上 `index.html` 後按「登入」沒反應**
   * 開啟瀏覽器 `F12` → `Console` 檢查是否有 `SyntaxError`。
   * 確認 `esc()` 函式使用 `String.fromCharCode(38)` 組合 HTML 實體，避免貼上時 `&#39;` 被轉譯為 `'` 造成引號錯誤。
   * 更新本機或 GitHub 後請按 `Ctrl + Shift + R` 強制重新整理快取。
3. **資訊安全提醒**
   * 若 `LINE Channel Secret` 曾出現於截圖或外部訊息中，建議前往 LINE Developers Console → Basic settings 重新核發（Reissue）。
   * `WEB_APP_PASSWORD` 與 `LINE_CHANNEL_ACCESS_TOKEN` 僅能存放在 Apps Script 的「指令碼屬性」，切勿寫入公開的 GitHub `index.html`。
4. **更新系統選項後的同步邏輯**
   * 在 `Settings` 新增系統（或透過網頁／LINE 新增）並執行 `syncSystemTables_` / `setupSheets()` 後，會自動在 `SystemRecipients` 與 `SystemMaintenance` 補上新系統列，且不會刪除或覆蓋既有資料。
5. **維護到期提醒重置**
   * 每份系統在同一個 `maint_end` 到期日前 30 天內只會寄出一次提醒；續約後只要將 `maint_end` 改為新的到期日並儲存，系統會自動清空 `reminded_end_date`，下次到期前會再次提醒。