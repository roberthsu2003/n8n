📍 **學習進度**：[🏠 AI 總目錄](../README.md) ➔ [🟢 階段一：基礎專用 AI 節點](../階段一_基礎專用AI節點/README.md) ➔ **🔷 向量資料庫與 RAG** ➔ [🟡 階段二：AI Agent 核心與工具調用](../階段二_AI_Agent核心與工具調用/README.md)

---

# 🔷 向量資料庫與檢索增強生成（RAG）實戰專區

歡迎來到 **向量資料庫與檢索增強生成（RAG）專區**！在學完 [🟢 階段一：基礎專用 AI 節點](../階段一_基礎專用AI節點/README.md) 的單向處理鏈後，下一步就是讓工作流擁有**可長期保存、可跨範例共用的私有知識庫**，不再受限於重啟就會清空的記憶體向量庫。

本專區使用 **Qdrant Cloud**（免綁信用卡，亦附 **Qdrant Docker 地端自架**指南），搭配免費的 Google **`models/gemini-embedding-001`** 嵌入模型（`3072` 維）與 **OpenRouter 免費聊天模型**，串聯起階段一 6 大專用節點的整合應用與 3 個進階 **AI 代理（AI Agent）** 實戰範例。

> 💡 **AI 協作時代學習法**：在完成基礎節點設定並透過 **模型上下文協定（MCP）** 連線 AI 助理後，您可以直接複製下方各範例折疊區塊（`<details>`）內的 **「AI 賦能延伸實作」** 提詞，交由 AI 助理替您在畫布上自動擴充進階邏輯。

![共用 4 個 Qdrant 知識庫：串聯基礎節點與 AI 代理實戰](./images/rag_qdrant_roadmap.svg)

---

## 🔑 一、前置設定與憑證準備

本章使用的服務皆提供免費方案，**不需要綁定信用卡**：

1. 🔷 **[Qdrant Cloud 註冊與連線設定](./Qdrant設定/README.md)**（必讀：包含核心觀念、圖形介面操作、n8n 憑證與繁體中文嵌入模型推薦）
2. 🐳 **[Qdrant Docker 地端安裝與 n8n 連線指南](./Qdrant_Docker設定/README.md)**（選讀：想把資料留在自己電腦且永不休眠時參考，與雲端版只需切換憑證即可互通）
3. 🌐 **[OpenRouter 多模型聚合平台設定](../../openrouter/README.md)**（階段一 RAG 版預設使用免費端點 `meta-llama/llama-3.3-70b-instruct:free`）
4. 🤖 **[Google Gemini 與 Gmail 憑證設定](../../雲端資料庫整合/Gemini與Gmail憑證/README.md)**（用於 `models/gemini-embedding-001` 向量化與範例 07 的 Gmail 收發草稿）
5. 🐘 **[Supabase 設定與 n8n 連線指南](../../雲端資料庫整合/Supabase設定/README.md)**（僅範例 07 儲存客服工單時需要）

---

## 🗂️ 二、4 個共用 Qdrant 集合（Collection）規格與對應總表

本專案採用「**建置一次知識庫，多範例共用查詢**」的教學設計。只要在 Qdrant 建立以下 4 個集合（全部設定 `size: 3072`、`distance: "Cosine"`），即可同時操作 **階段一前 6 個整合 RAG 版** 與 **進階 AI 代理實戰範例**：

| 集合（Collection）名稱 | 資料來源檔案 | 階段一：基礎專用 AI 節點（RAG 版） | 進階實戰：AI 代理（AI Agent） |
| :---: | :--- | :--- | :--- |
| **`handbook`** | [`星橋數位員工手冊.md`](./05_公司員工手冊問答機器人/星橋數位員工手冊.md) | [範例 1：Basic LLM Chain（RAG 版）](../階段一_基礎專用AI節點/Basic_LLM_Chain/RAG整合版.md) | [範例 05：公司員工手冊問答機器人](./05_公司員工手冊問答機器人/README.md) |
| **`menu`**<br/>*(須建 `metadata.素食` 索引)* | [`巷弄食堂菜單.csv`](./06_餐廳菜單智慧推薦/巷弄食堂菜單.csv) | [範例 2：Information Extractor（RAG 版）](../階段一_基礎專用AI節點/Information_Extractor/RAG整合版.md) | [範例 06：餐廳菜單智慧推薦](./06_餐廳菜單智慧推薦/README.md) |
| **`repair-faq`** | [`快修通維修服務FAQ.md`](./07_維修中心客服信自動回覆/快修通維修服務FAQ.md) | [範例 3：Sentiment Analysis（RAG 版）](../階段一_基礎專用AI節點/Sentiment_Analysis/RAG整合版.md)<br/>[範例 4：Text Classifier（RAG 版）](../階段一_基礎專用AI節點/Text_Classifier/RAG整合版.md) | [範例 07：維修中心客服信自動回覆](./07_維修中心客服信自動回覆/README.md) |
| **`credit-card`** | [`信用卡權益說明.txt`](../階段一_基礎專用AI節點/Question_and_Answer_Chain/信用卡權益說明.txt) | [範例 5：Summarization Chain（RAG 版）](../階段一_基礎專用AI節點/Summarization_Chain/RAG整合版.md)<br/>[範例 6：Question &amp; Answer Chain（RAG 版）](../階段一_基礎專用AI節點/Question_and_Answer_Chain/RAG整合版.md) | 可延伸升級 [範例 7](../階段一_基礎專用AI節點/Question_and_Answer_Chain_應用1/README.md) 與 [範例 8](../階段一_基礎專用AI節點/Question_and_Answer_Chain_應用2/README.md) 的 LINE 客服 |

---

## 🚀 三、Qdrant ＋ AI 代理（AI Agent）實戰範例

> ⚠️ **先修提醒**：實作以下 3 個整合 **AI 代理（AI Agent）**、**對話記憶（Memory）** 與 **結構化輸出解析器（Structured Output Parser）** 的進階範例前，建議先具備 [🟢 階段一](../階段一_基礎專用AI節點/README.md) 與 [🟡 階段二](../階段二_AI_Agent核心與工具調用/README.md) 的基本操作概念。

### 1. [範例 05：公司員工手冊問答機器人](./05_公司員工手冊問答機器人/README.md)

把員工手冊放進 Qdrant Cloud，新人用自己的話問「年假有幾天？」「出差住宿可以報多少？」，AI 從手冊找到相關段落後回答，並註明依據的章節。

**學習重點**：
- **檢索增強生成（RAG）** 的運作原理
- 文件切塊（`Chunk Size`、`Chunk Overlap`、Markdown 標題切分）
- 免費 `models/gemini-embedding-001` 與 Qdrant 集合維度對齊（`3072`、`Cosine`）
- 用不同 **集合（Collection）** 區隔知識庫，並在控制面板檢視與清空資料點
- Qdrant 檢索工具搭配 **AI 代理（AI Agent）**，工具節點須使用英文命名

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：人資只要更新 Google Drive 裡的手冊，知識庫就自動重建，不用再手動上傳。

**可直接複製給 AI 的提詞**：
```text
請幫我修改「05 公司員工手冊問答機器人」的流程 A（建立知識庫）：
1. 新增 Google Drive Trigger 節點，監控「HR 文件」資料夾，事件為 File Updated 與 File Created。
2. 串接 Google Drive 節點（Download file），下載觸發的檔案；若是 Google 文件，轉換為純文字（text/plain）格式下載。
3. 在寫入之前，先用 HTTP Request 節點（使用 Qdrant API 憑證）對 {你的 Qdrant URL}/collections/handbook/points/delete 送出 POST（Body: {"filter": {}}）清空舊資料，再透過 Merge 節點保留下載的檔案後接到原本的「寫入 Qdrant」節點（Collection: handbook），沿用原本的 Data Loader、Text Splitter 與 Gemini Embeddings（models/gemini-embedding-001）。
4. 寫入完成後，用 Gmail 寄一封通知給 HR：「員工手冊知識庫已更新：檔名、更新時間、寫入段落數」。
5. 保留原本的表單上傳流程作為備用。請幫我建立節點並完成連線！
```
</details>

---

### 2. [範例 06：餐廳菜單智慧推薦](./06_餐廳菜單智慧推薦/README.md)

40 道菜的菜單 CSV 一鍵上架到 Qdrant Cloud，每道菜帶有價格、辣度、素食、過敏原標籤。客人說「不吃辣、吃素、預算 250」，AI 就能精準推薦並算好總價。

**學習重點**：
- 把表格資料（CSV）的每一列轉成一筆向量
- 透過 **預設資料載入器（Default Data Loader）** 自訂文字內容與 **中繼資料（Metadata）**（存入 Qdrant `payload.metadata`）
- **附加資料索引（Payload Index）** 與 **搜尋過濾條件（Search Filter JSON）**：先精確篩選、再語意搜尋
- 一個 **AI 代理（AI Agent）** 搭配多個檢索工具
- 在 **系統提示詞（System Prompt）** 中處理飲食限制與預算計算

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：新增「不吃辣」專用工具，並把客人最後決定的點餐內容記錄到 Supabase。

**可直接複製給 AI 的提詞**：
```text
請幫我擴充「06 餐廳菜單智慧推薦」工作流程：
1. 我會先在 Qdrant Console 對 menu 集合建立 metadata.辣度 的 keyword Payload Index。
2. 複製「search_vegetarian_menu」節點，命名為 search_mild_menu：
   - Options ➔ Search Filter JSON 改為過濾 metadata.辣度 等於 "0"（{"must": [{"key": "metadata.辣度", "match": {"value": "0"}}]}）。
   - 工具描述：「只搜尋完全不辣的菜色，客人說不吃辣、怕辣、帶小孩時使用」。
   - 連接同一個 Gemini Embeddings 與 AI Agent。
3. 新增一個 Postgres Tool 節點，命名為 save_order，讓 AI 在客人說「就點這些」時呼叫：
   - 執行 INSERT INTO 點餐紀錄 (點了哪些菜, 總金額, 備註) VALUES ($1, $2, $3)，參數由 $fromAI 提供。
   - 我會先在 Supabase 建立「點餐紀錄」資料表（編號, 點了哪些菜 text, 總金額 int, 備註 text, 建立時間），名稱都是中文。
4. 更新 AI Agent 的 System Message，說明兩個新工具的使用時機。
請幫我建立節點、設定參數並完成連線！
```
</details>

---

### 3. [範例 07：維修中心客服信自動回覆](./07_維修中心客服信自動回覆/README.md)

結合 **向量資料庫（Qdrant）** 與 **關聯式資料庫（Supabase）** 的雙資料庫總結範例。Gmail 收到客服信後，AI 查 Qdrant Cloud 的維修常見問答寫好回覆並存成草稿，同時在 Supabase 建立客服工單。Qdrant 負責「找答案」，Supabase 負責「記錄與統計」。

**學習重點**：
- Gmail 觸發讀信、建立草稿與標記已讀
- **結構化輸出解析器（Structured Output Parser）** 讓 AI 回傳固定格式 JSON
- 讓 AI 同時做分類、判斷緊急程度與撰寫回覆
- **人機協作審核（Human-in-the-loop）**：只建草稿、由真人審核
- PostgreSQL 更新插入（Upsert）避免重複工單
- 向量資料庫與關聯式資料庫的分工

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：依分類自動加上 Gmail 標籤，緊急件即時通知店長，並每天寄出待處理工單清單。

**可直接複製給 AI 的提詞**：
```text
請幫我擴充「07 維修中心客服信自動回覆」工作流程：
1. 在「標記為已讀」之後新增 Gmail 節點（Message ➔ Add Label），依 $('AI 客服').item.json.output.問題分類 加上對應標籤（例如「維修/費用」「維修/保固」），標籤我會先在 Gmail 建立好。
2. 新增 IF 節點判斷 緊急程度 是否為「緊急」，若是則用 Gmail 寄一封通知給店長，主旨「🚨 緊急維修件：{{問題摘要}}」，內容包含客人 Email 與原信內容。
3. 另外建立一條排程分支（每天 18:00）：
   - Postgres 查詢 維修工單 中今天建立、處理狀態 為「需人工處理」或「草稿待審」的工單。
   - 用 HTML 表格整理後，以 Gmail 寄給客服主管。
請幫我建立所需節點、設定表達式並完成連線！
```
</details>

---

## 📁 四、延伸練習資料

- **[共用知識庫文件](./共用知識庫文件/)**：提供額外的中文文件（健保就醫指南、冷氣機維護手冊、租屋契約範本等）、短篇與長篇 PDF，以及英文手冊，可直接上傳測試不同的切塊策略。

---

| ⬅️ 上一階段 | 🏠 回總覽 | 下一階段 ➔ |
| :--- | :---: | ---: |
| [🟢 階段一：基礎專用 AI 節點](../階段一_基礎專用AI節點/README.md) | [🏠 AI 總目錄](../README.md) | [🟡 階段二：AI Agent 核心與工具調用](../階段二_AI_Agent核心與工具調用/README.md) |
