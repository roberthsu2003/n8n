# 🤖 n8n AI 應用與智慧代理（AI Agent）教學總覽

歡迎來到 **n8n AI 應用教學專區**！  
本專區依照真實課堂進度設計為 **三個階段**：先學會前 5 個基礎 AI 節點，接著認識 **向量資料庫（Qdrant）** 並完成問答鏈（Question &amp; Answer Chain），最後在階段二整合 Qdrant 與 **AI 代理（AI Agent）** 落地實戰。

![n8n AI 課程三步驟教學路線圖](./images/ai_learning_roadmap.svg)

---

## 🔑 課前準備（免費憑證）

- **聊天語言模型**：[**OpenRouter 多模型聚合平台**](../openrouter/README.md)（提供免費額度，預設使用 `meta-llama/llama-3.3-70b-instruct:free`）
- **向量嵌入模型（第二步起使用）**：[**Google Gemini 憑證設定**](../雲端資料庫整合/Gemini與Gmail憑證/README.md)（免費 `models/gemini-embedding-001`，3072 維）

---

## 🧭 三步驟學習導覽（依序點擊進入）

### 第一步：[階段一（上）：基礎專用 AI 前 5 個節點](./階段一_基礎專用AI節點/README.md)
先掌握提示詞互動、結構化抽取、情緒分流、意圖分類與長文摘要（純基礎版，無須外部資料庫）：
1. **Basic LLM Chain**：基礎提示詞與多語言翻譯
2. **Information Extractor**：非結構化文字轉強型別 JSON
3. **Sentiment Analysis**：文字情緒分析與原生三路分流
4. **Text Classifier**：文字意圖分類與動態多路路由
5. **Summarization Chain**：長文本分塊智慧摘要

### 第二步：Qdrant 向量資料庫 ➔ 問答鏈（Question &amp; Answer Chain）
先完成 Qdrant 向量資料庫設定，再學習使用《信用卡權益說明.txt》的問答鏈與 LINE 智慧客服：

#### 🔷 [直接學習：Qdrant 向量資料庫與 RAG 專區](./向量資料庫與RAG/README.md)
- 👉 [**先學 Qdrant 向量資料庫設定**](./向量資料庫與RAG/Qdrant設定/README.md)
- 👉 [**再學習 Question &amp; Answer Chain（RAG 規章知識庫問答）**](./階段一_基礎專用AI節點/Question_and_Answer_Chain/README.md)

### 第三步：[階段二：Qdrant 與 AI 代理整合應用](./階段二_AI_Agent核心與工具調用/README.md)
結合已學過的基礎語言模型與 Qdrant，進行前 5 節點整合 RAG 應用、AI Agent 工具調用，以及員工手冊／菜單／維修客服三大實戰。

---

<details>
<summary>📌 <strong>補充參考：專用基礎節點 vs AI 代理差異對照 ＆ 關聯式資料庫專區</strong></summary>

| 比較項目 | 🟢 專用基礎 AI 節點 / Chains | 🟡 AI 代理（AI Agent） |
| :--- | :--- | :--- |
| **決策邏輯** | 確定性單向流程（輸入 ➔ 處理 ➔ 輸出） | 自主推理循環（思考 ➔ 選工具 ➔ 執行 ➔ 總結） |
| **適用情境** | 翻譯、JSON 抽取、情緒分流、意圖派工、摘要、規章問答 | 連續對話記憶、外部 API 查詢、多工具動態決策 |

- 🗄️ **關聯式資料庫（Supabase / PostgreSQL）**：若需要學習報名表單、SQL 報表與 AI 查表，請前往 [**雲端資料庫整合專區**](../雲端資料庫整合/README.md)。

</details>
