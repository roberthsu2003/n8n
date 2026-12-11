# 雲端資料庫整合（Supabase / PostgreSQL）

歡迎來到 **n8n 雲端關聯式資料庫（Supabase / PostgreSQL）整合教學**！工作流執行完資料就消失了，想要「記住」報名名單、訂單、借閱紀錄，並進行統計報表與 SQL 查詢，就需要關聯式資料庫。本章使用 **Supabase（PostgreSQL）**（支援 **雲端免費版** 與 **Docker 地端自架**）完成四個生活化實作範例。

> 📦 **向量資料庫（Qdrant）與檢索增強生成（RAG）章節已搬移至 `AI_Agent` 專區！**  
> 為了讓 **基礎 AI 節點 ➔ Qdrant 向量知識庫 ➔ AI Agent 工具調用** 的學習路徑更加連貫，原「Qdrant 設定」、「Qdrant Docker 地端安裝」、「共用知識庫文件」以及「範例 05～07」已完整搬移至：  
> 👉 [**🔷 AI_Agent / 向量資料庫與 RAG 專區**](../AI_Agent/向量資料庫與RAG/README.md)

每個範例都是一個生活化的情境，並附上**自動產生的測試資料**（SQL 腳本），不需要自己準備任何資料，匯入就能動手做。

**資料表與欄位都用繁體中文命名**（例如 `SELECT 品名, 單價 FROM 早餐品項`），SQL、Supabase 畫面和 n8n 節點輸出都看得懂，不用再對照英文欄位。

> 💡 **AI 協作時代學習法**：在學習完基礎節點操作並透過 **模型上下文協定（MCP）** 連線 AI（Gemini、ChatGPT 或 Claude）後，您可以直接複製每個範例下方的 **「AI 賦能延伸實作」** 折疊區塊（`<details>`）內的提詞，交由 AI 助理替您在畫布上全自動建構與擴充進階邏輯！

## 🔑 前置準備

本章使用的服務都有免費方案，**不需要綁信用卡**：

1. [🐘 Supabase 設定與 n8n 連線指南（雲端免費版／Docker 地端自架）](./Supabase設定/README.md)（範例 01～04）
2. [🤖 Gemini 與 Gmail 憑證設定](./Gemini與Gmail憑證/README.md)（寄信通知與 AI 資料助理）
3. [🔷 前往向量資料庫與 RAG 專區（Qdrant Cloud／Docker 與範例 05～07）](../AI_Agent/向量資料庫與RAG/README.md)（需要建立知識庫與語意檢索時前往）

## 📚 範例導覽

本教學提供四個完整的關聯式資料庫實作範例，從免寫 SQL 的資料表操作、SQL 統計報表、排程提醒，到讓 AI Agent 自己寫 SQL 查資料庫：

| 範例 | 情境 | 資料庫 | 核心技術 |
| :---: | :--- | :--- | :--- |
| 01 | 社團活動報名系統 | 🐘 Supabase | Supabase 節點 CRUD、檢視表（View）、表單 |
| 02 | 早餐店每日營收日報 | 🐘 Supabase | SQL JOIN／GROUP BY、參數化查詢、HTML 郵件 |
| 03 | 圖書館逾期還書提醒 | 🐘 Supabase | 日期運算、`json_agg`、狀態回寫防重複 |
| 04 | 網拍小賣家 AI 資料助理 | 🐘 Supabase | AI Agent + Postgres Tool、唯讀帳號 |

> 🔗 **想找原本的範例 05～07（Qdrant 向量資料庫實戰）？**  
> - [範例 05：公司員工手冊問答機器人](../AI_Agent/向量資料庫與RAG/05_公司員工手冊問答機器人/README.md)  
> - [範例 06：餐廳菜單智慧推薦](../AI_Agent/向量資料庫與RAG/06_餐廳菜單智慧推薦/README.md)  
> - [範例 07：維修中心客服信自動回覆（Qdrant ＋ Supabase 雙資料庫整合）](../AI_Agent/向量資料庫與RAG/07_維修中心客服信自動回覆/README.md)

---

## Supabase（PostgreSQL）實戰範例

### 1. [範例：社團活動報名系統](./01_社團活動報名系統/README.md)

學生用表單報名社團活動，系統即時檢查剩餘名額與是否重複報名，有名額才寫入資料庫並寄出確認信。全程使用 Supabase 節點，**不用寫 SQL**。

**學習重點**：
- 使用 Supabase 節點 Create／Get Many／Delete 操作資料表
- 用 Filters 設定查詢條件（Equals、多條件 AND）
- 用資料庫 View 即時計算剩餘名額
- Always Output Data 處理「查無資料」的情況
- n8n Form 的多種結果頁（成功、額滿、重複）

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附 Prompt 提詞）</strong></summary>

> 💡 **任務目標**：額滿時不再直接拒絕，改為加入候補名單；有人取消報名時，自動寄信通知第一順位候補者。

**可直接複製給 AI 的 Prompt 提詞**：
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

### 2. [範例：早餐店每日營收日報](./02_早餐店每日營收日報/README.md)

每天早上 8 點自動統計早餐店昨天的營收、熱銷前五名與各時段營收，整理成 HTML 日報寄給老闆。測試資料用 SQL 自動產生 30 天、約 1,700 筆擬真訂單。

**學習重點**：
- Postgres 節點 Execute Query
- 參數化查詢 `$1` 防止 SQL Injection
- `JOIN` 多表關聯、`GROUP BY` 分組統計、`COUNT(*) FILTER` 條件計數
- Execute Once 避免重複查詢
- Code 節點整合多個查詢結果，用 HTML 製作郵件報表

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附 Prompt 提詞）</strong></summary>

> 💡 **任務目標**：在日報中加入 Gemini 撰寫的「今日營運建議」，讓數字變成老闆看得懂的行動建議。

**可直接複製給 AI 的 Prompt 提詞**：
```text
請幫我升級「02 早餐店每日營收日報」工作流程：
1. 新增一個 Postgres 節點「最近 7 天每日營收」（Execute Once），SQL 查詢 早餐訂單 資料表最近 7 天每天的訂單數與營收（欄位：下單時間、訂單金額）（以報表日期為基準）。
2. 在「組合 HTML 日報」之前，新增 Basic LLM Chain 節點並連接 Google Gemini Chat Model（models/gemini-2.5-flash）。
3. Prompt 內容：提供「營收總覽」「熱銷前五名」「各時段營收」「最近 7 天每日營收」四份資料（用 JSON.stringify 帶入），
   請 AI 以早餐店顧問的角度，用繁體中文寫出 3 點、每點 40 字以內的營運建議（例如備料、人力安排、促銷）。
4. 修改 Code 節點，把 AI 建議放在日報最下方「💡 今日營運建議」區塊。
5. 請幫我建立節點、設定表達式並完成連線！
```
</details>

---

### 3. [範例：圖書館逾期還書提醒](./03_圖書館逾期還書提醒/README.md)

每天早上找出逾期未還的讀者，一人一封信列出所有逾期的書與罰款，依逾期天數自動調整語氣，寄出後回寫提醒日期，同一天不會重複寄。

**學習重點**：
- PostgreSQL 日期運算 `CURRENT_DATE - 應還日期`
- `IS NULL` 判斷空值
- `json_agg` 把多列合併成 JSON 陣列
- Code 節點 Run Once for Each Item
- 寄信後 `UPDATE` 回寫狀態，避免重複通知
- `$('節點').item` 取得配對的資料

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附 Prompt 提詞）</strong></summary>

> 💡 **任務目標**：加入「到期前提醒」與「館員彙整通知」，讓提醒系統更完整。

**可直接複製給 AI 的 Prompt 提詞**：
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

### 4. [範例：網拍小賣家 AI 資料助理](./04_網拍小賣家AI資料助理/README.md)

不會 SQL 也能查資料庫！用聊天的方式問「上個月哪個商品賣最好？」「哪些快沒庫存？」，AI Agent 自己寫 SQL 查 Supabase 並用表格回答。AI 使用唯讀帳號，就算寫錯也改不到資料。

**學習重點**：
- AI Agent 搭配 Postgres Tool，讓 AI 自己寫 SQL
- `$fromAI()` 讓 AI 填入工具參數
- System Prompt 中描述資料表結構與商業規則
- 認識 Supabase MCP：讓 AI 自己探索資料庫，並比較兩種做法的權限差異
- 建立唯讀資料庫角色，在資料庫層級保護資料
- 用 View 簡化資料結構，提高 AI 查詢正確率

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附 Prompt 提詞）</strong></summary>

> 💡 **任務目標**：讓 AI 資料助理能把查詢結果畫成圖表，並把助理搬到 Telegram 上隨時使用。

**可直接複製給 AI 的 Prompt 提詞**：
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

---

## 🔷 延伸前往：向量資料庫（Qdrant）與檢索增強生成（RAG）

當您掌握了關聯式資料庫（Supabase）的表單寫入、SQL 統計與 AI 資料查詢後，歡迎前往 `AI_Agent` 專區繼續學習 **Qdrant 向量資料庫** 與 **檢索增強生成（RAG）** 實戰（包含雙資料庫整合的範例 07）：

- 👉 [**🔷 向量資料庫與 RAG 專區（Qdrant Cloud／Docker 與範例 05～07）**](../AI_Agent/向量資料庫與RAG/README.md)

**🎓 完成這些範例後，您將能夠用關聯式資料庫保存與分析業務資料，並搭配向量知識庫打造會查文件、會查資料庫的 AI 助理！**
