# 雲端資料庫整合（Supabase / PostgreSQL）

本章使用免費且免綁信用卡的 **Supabase（PostgreSQL）**（支援雲端免費版與 Docker 地端自架），帶您完成四個生活化實作範例。每個範例皆附自動產生的繁體中文測試資料表與 `setup.sql` 腳本，匯入即可動手練習。

---

## 🔑 前置準備

1. [🐘 Supabase 設定與 n8n 連線指南（雲端免費版／Docker 地端自架）](./Supabase設定/README.md)
2. [🤖 Gemini 與 Gmail 憑證設定](./Gemini與Gmail憑證/README.md)（用於寄信通知與 AI 資料助理）

---

## 📚 實戰範例

### 1. [社團活動報名系統](./01_社團活動報名系統/README.md)

學生用表單報名社團活動，系統即時檢查剩餘名額與是否重複報名，有名額才寫入資料庫並寄出確認信。全程使用 Supabase 節點，**不用寫 SQL**。

**學習重點**：
- 使用 Supabase 節點 Create／Get Many／Delete 操作資料表
- 設定查詢條件過濾（Filters）與資料庫檢視表（View）即時計算剩餘名額
- n8n 表單的多種結果頁（成功、額滿、重複）

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

```text
請幫我擴充目前的「01 社團活動報名系統」工作流程，加入候補名單功能：
1. 我會先在 Supabase 建立資料表「社團候補」（欄位：編號, 活動編號, 姓名, 電子郵件, 候補時間），名稱都是中文。
2. 修改報名流程：「還有名額？」IF 節點的 False 分支，不要直接顯示名額已滿，改為：
   - 使用 Supabase 節點（Create）把報名者寫入「社團候補」。
   - 使用 Supabase 節點（Get Many）查詢該活動目前有幾位候補，算出他是第幾順位。
   - Form Ending 顯示「名額已滿，您已列入候補第 N 位，有空位時會寄信通知您」。
3. 修改取消報名流程：「有刪除到資料？」為 True 時：
   - 用 Supabase 節點查詢該活動「社團候補」中 候補時間 最早的一筆（Limit 1）。
   - 如果有候補者，用 Gmail 寄信通知他「目前有空位，請在 24 小時內重新報名」。
4. 請幫我在畫布上建立所需節點、設定 Filters 與表達式，並完成連線！
```
</details>

---

### 2. [早餐店每日營收日報](./02_早餐店每日營收日報/README.md)

每天早上自動統計早餐店昨天的營收、熱銷前五名與各時段營收，整理成 HTML 日報寄給老闆。測試資料用 SQL 自動產生 30 天、約 1,700 筆擬真訂單。

**學習重點**：
- Postgres 節點執行查詢（Execute Query）與參數化查詢 `$1` 防護
- `JOIN` 多表關聯、`GROUP BY` 分組統計、`COUNT(*) FILTER` 條件計數
- Code 節點整合查詢結果並組合 HTML 郵件報表

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

```text
請幫我升級「02 早餐店每日營收日報」工作流程：
1. 新增一個 Postgres 節點「最近 7 天每日營收」（Execute Once），SQL 查詢 早餐訂單 資料表最近 7 天每天的訂單數與營收（欄位：下單時間、訂單金額）（以報表日期為基準）。
2. 在「組合 HTML 日報」之前，新增 Basic LLM Chain 節點並連接聊天語言模型。
3. Prompt 內容：提供「營收總覽」「熱銷前五名」「各時段營收」「最近 7 天每日營收」四份資料（用 JSON.stringify 帶入），
   請 AI 以早餐店顧問的角度，用繁體中文寫出 3 點、每點 40 字以內的營運建議（例如備料、人力安排、促銷）。
4. 修改 Code 節點，把 AI 建議放在日報最下方「💡 今日營運建議」區塊。
5. 請幫我建立節點、設定表達式並完成連線！
```
</details>

---

### 3. [圖書館逾期還書提醒](./03_圖書館逾期還書提醒/README.md)

每天早上找出逾期未還的讀者，一人一封信列出所有逾期的書與罰款，依逾期天數自動調整語氣，寄出後回寫提醒日期，同一天不會重複寄。

**學習重點**：
- PostgreSQL 日期運算 `CURRENT_DATE - 應還日期` 與 `IS NULL` 空值判斷
- `json_agg` 把多列合併成 JSON 陣列
- 寄信後 `UPDATE` 回寫狀態，避免重複通知

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

```text
請幫我擴充「03 圖書館逾期還書提醒」工作流程：
1. 從「設定」節點拉出第二條分支「到期前提醒」：
   - Postgres 節點查詢 借閱紀錄 中 歸還日期 IS NULL 且 應還日期 = CURRENT_DATE + 2 的借閱，JOIN 圖書館讀者 與 館藏書籍（資料表與欄位都是中文）。
   - 用 Gmail 寄出「您借閱的《書名》將於 2 天後到期」的提醒信（收件人用設定節點的 測試信箱）。
2. 在原本「更新提醒紀錄」之後，新增彙整通知：
   - 使用 Aggregate 節點（或 Code 節點）把今天所有被提醒、且 最多逾期天數 >= 30 的讀者整理成一份清單。
   - 若清單不是空的，用 Gmail 寄一封「嚴重逾期讀者清單」給館員，以 HTML 表格列出姓名、電話、逾期書名與天數。
3. 請幫我建立節點、撰寫 SQL 並完成連線！
```
</details>

---

### 4. [網拍小賣家 AI 資料助理](./04_網拍小賣家AI資料助理/README.md)

不會 SQL 也能查資料庫！用聊天的方式問「上個月哪個商品賣最好？」「哪些快沒庫存？」，AI 自己寫 SQL 查 Supabase 並用表格回答。搭配唯讀帳號，就算寫錯也改不到資料。

**學習重點**：
- **AI 代理（AI Agent）** 搭配 Postgres Tool 自動產生 SQL 與 `$fromAI()` 動態參數
- 在系統提示詞中描述資料表結構與商業規則
- 建立唯讀資料庫角色與檢視表（View），在資料庫層級保護資料

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

```text
請幫我升級「04 網拍小賣家 AI 資料助理」工作流程：
1. 新增一個 HTTP Request Tool 節點，命名為 make_chart，連接到 AI Agent 的 Tool：
   - 呼叫 https://quickchart.io/chart，以 GET 方式帶入參數 c（Chart.js 設定 JSON）。
   - c 的值使用 $fromAI('chart_config', 'Chart.js 的設定 JSON 字串，包含 type、data.labels、data.datasets', 'string')。
   - 工具描述：「把數據畫成圖表，回傳圖片網址」。
2. 在 AI Agent 的 System Message 最後加上規則：「使用者要求看趨勢、比較或比例時，先查詢資料，再呼叫 make_chart 產生圖表，並在回答中附上圖片網址。」
3. 測試問題：「畫出最近 6 個月每月營收的長條圖」。
請幫我建立節點、設定參數並完成連線！
```
</details>
