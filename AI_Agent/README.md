# 🤖 n8n AI 應用與智慧代理（AI Agent）全方位教學

歡迎來到 **n8n AI 應用與智慧代理（AI Agent）學習專區**！

為了讓學習路徑更加清晰、循序漸進，我們將整個 AI 學習旅程規劃為 **四大連貫模組**：從最純粹穩定的「基礎專用 AI 節點（含整合 Qdrant RAG 版）」，銜接至「向量資料庫與 RAG 專區」，再邁入具備自主思考的「AI Agent 工具調用」，最後落地至「企業級多代理團隊與全渠道中樞」。

> 💡 **AI 協作時代學習法**：在學習完基礎節點操作並透過 **模型上下文協定（MCP）** 連線 AI（Gemini、ChatGPT 或 Claude）後，您可以直接複製每個範例內的 **「AI 賦能延伸實作」** 提詞，交由 AI 助理替您在畫布上全自動建構與擴充進階邏輯！
>
> 🗄️ **關聯式資料庫（Supabase / PostgreSQL）專題**：若您需要學習活動報名、營收日報、逾期催繳或讓 AI 自己寫 SQL 查表，請前往 👉 [**🐘 雲端資料庫整合（Supabase）**](../雲端資料庫整合/README.md)。

![AI 代理（AI Agent）與向量知識庫學習路線圖](./images/ai_learning_roadmap.svg)

---

## 🤖 核心模型主軸與註冊指引

在開始進行 AI 工作流建構前，請先完成以下推薦平台的模型 API 註冊與憑證串接（支援免費額度、標準 OpenAI 相容介面、且符合資安合規）：

- 🌐 **聊天模型首選（OpenRouter 免費額度）**：[**OpenRouter 多模型聚合平台 (資安合規)**](../openrouter/README.md)（階段一 RAG 版預設使用 `meta-llama/llama-3.3-70b-instruct:free`）
- 🟢 **企業推論備選**：[**NVIDIA NIM 微服務模型串接**](../nvidia_nim/README.md)
- 🔤 **向量嵌入模型（免費 3072 維）**：[**Google Gemini 憑證設定**](../雲端資料庫整合/Gemini與Gmail憑證/README.md)（用於 `models/gemini-embedding-001`）

---

## 🧭 專用節點 vs AI Agent 快速決策指南

在 n8n 中，請根據任務特性選擇最適合的架構：

| 比較項目 | 🟢 專用基礎 AI 節點 / Chains | 🟡🔴 AI Agent 智慧代理 |
| :--- | :--- | :--- |
| **代表節點** | `Basic LLM Chain`, `Information Extractor`, `Text Classifier`, `Sentiment Analysis`, `Summarization Chain`, `Question & Answer Chain` | `AI Agent` (Tools Agent) |
| **決策邏輯** | **確定性單向流程**（輸入 ➔ 處理 ➔ 輸出） | **自主推理循環**（思考 ➔ 決定工具 ➔ 執行 ➔ 總結） |
| **工具調用** | 無（可由主流程先查 Qdrant 再交給節點，或使用 Retriever） | 具備（自主決定呼叫 Qdrant 知識庫、API、計算機或子工作流） |
| **速度與成本** | ⚡ 最快、呼叫次數固定、結果穩定可控 | 🧠 具備多輪推理與記憶能力，會視情況多次呼叫工具 |
| **適用情境** | 翻譯、抽取 JSON 後過濾檢索、情緒分流查條款、意圖派工、主題摘要、規章問答 | 互動客服機器人、動態多工具調度、多代理團隊協同 |

---

## 📚 四大模組學習導覽（點擊進入各專案）

### [🟢 階段一：基礎專用 AI 節點（含整合 Qdrant RAG 版）](./階段一_基礎專用AI節點/README.md)

*適合初學者的第一站！前 6 個範例同時附有「基礎版」與「整合 Qdrant RAG 版（共用 4 個 Qdrant 知識庫）」。*

- **包含範例**：
  1. **Basic LLM Chain**：[基礎版](./階段一_基礎專用AI節點/Basic_LLM_Chain/README.md) ｜ [整合 Qdrant 版（`handbook`）](./階段一_基礎專用AI節點/Basic_LLM_Chain/RAG整合版.md)
  2. **Information Extractor**：[基礎版](./階段一_基礎專用AI節點/Information_Extractor/README.md) ｜ [整合 Qdrant 版（`menu` 素食過濾）](./階段一_基礎專用AI節點/Information_Extractor/RAG整合版.md)
  3. **Sentiment Analysis**：[基礎版](./階段一_基礎專用AI節點/Sentiment_Analysis/README.md) ｜ [整合 Qdrant 版（`repair-faq` 客訴安撫）](./階段一_基礎專用AI節點/Sentiment_Analysis/RAG整合版.md)
  4. **Text Classifier**：[基礎版](./階段一_基礎專用AI節點/Text_Classifier/README.md) ｜ [整合 Qdrant 版（`repair-faq` 專員派工）](./階段一_基礎專用AI節點/Text_Classifier/RAG整合版.md)
  5. **Summarization Chain**：[基礎版](./階段一_基礎專用AI節點/Summarization_Chain/README.md) ｜ [整合 Qdrant 版（`credit-card` 懶人包）](./階段一_基礎專用AI節點/Summarization_Chain/RAG整合版.md)
  6. **Question &amp; Answer Chain（改用《信用卡權益說明.txt》）**：[基礎記憶體版](./階段一_基礎專用AI節點/Question_and_Answer_Chain/README.md) ｜ [Qdrant 持久化版（`credit-card`）](./階段一_基礎專用AI節點/Question_and_Answer_Chain/RAG整合版.md)
  7. [**Question &amp; Answer Chain 應用 1（LINE 智能客服）**](./階段一_基礎專用AI節點/Question_and_Answer_Chain_應用1/README.md)：整合 LINE Messaging API，打造手機端信用卡權益諮詢機器人
  8. [**Question &amp; Answer Chain 應用 2（Google Drive + LINE 高可用客服）**](./階段一_基礎專用AI節點/Question_and_Answer_Chain_應用2/README.md)：Google Drive 規章動態同步與 Respond to Webhook 防超時雙軌架構

👉 **[進入階段一完整教學 ➔](./階段一_基礎專用AI節點/README.md)**

---

### [🔷 向量資料庫與檢索增強生成（RAG）專區（Qdrant Cloud &amp; Docker）](./向量資料庫與RAG/README.md)

*讓知識庫永久保存並跨範例共用！涵蓋 Qdrant 核心觀念、雲端註冊與 Docker 地端安裝、繁體中文嵌入模型推薦，以及三大實戰案例。*

- **設定與基礎觀念**：
  - [**Qdrant Cloud 註冊與連線設定（含核心觀念與 4 章教學）**](./向量資料庫與RAG/Qdrant設定/README.md)
  - [**Qdrant Docker 地端安裝與 n8n 連線指南（選讀）**](./向量資料庫與RAG/Qdrant_Docker設定/README.md)
- **AI 代理＋Qdrant 實戰範例**：
  1. [**範例 05：公司員工手冊問答機器人**](./向量資料庫與RAG/05_公司員工手冊問答機器人/README.md)（`handbook` 集合、語意搜尋與章節溯源）
  2. [**範例 06：餐廳菜單智慧推薦**](./向量資料庫與RAG/06_餐廳菜單智慧推薦/README.md)（`menu` 集合、CSV 向量化與素食過濾）
  3. [**範例 07：維修中心客服信自動回覆**](./向量資料庫與RAG/07_維修中心客服信自動回覆/README.md)（`repair-faq` 集合 ＋ Supabase 工單閉環）

👉 **[進入向量資料庫與 RAG 專區 ➔](./向量資料庫與RAG/README.md)**

---

### [🟡 階段二：AI Agent 核心與工具調用](./階段二_AI_Agent核心與工具調用/README.md)

*邁入自主代理領域！學習具備「記憶模組」與「外部工具調用能力」的 AI Agent 架構。*

- **包含範例**：
  1. [**智能客服聊天機器人**](./階段二_AI_Agent核心與工具調用/智能客服聊天機器人/README.md)：Chat Trigger、System Prompt 與連續對話記憶
  2. [**臺北市 YouBike 2.0 即時查詢**](./階段二_AI_Agent核心與工具調用/台北市youbike站點資訊查詢/README.md)：單一 HTTP Request API 工具掛載與資料轉譯
  3. [**即時天氣與新聞助理**](./階段二_AI_Agent核心與工具調用/天氣和新聞查詢_使用Ollama/README.md)：多工具並存決策與 `$fromAI()` 動態參數注入

👉 **[進入階段二完整教學 ➔](./階段二_AI_Agent核心與工具調用/README.md)**

---

### [🔴 階段三：企業級進階實戰與多代理](./階段三_企業級進階實戰與多代理/README.md)

*落地真實企業場景！跨系統子流程調度、多代理團隊協同作業與全渠道客服中樞。*

- **包含範例**：
  1. [**萬能工作流助理**](./階段三_企業級進階實戰與多代理/具備工具使用能力的助理/README.md)：Call n8n Workflow Tool 調用獨立子工作流程
  2. [**Gmail 客服郵件分類歸檔**](./階段三_企業級進階實戰與多代理/郵件智能分類系統/README.md)：結構化 JSON 輸出與 Google Sheets 工單自動化閉環
  3. [**多代理人協作團隊**](./階段三_企業級進階實戰與多代理/多代理協作系統/README.md)：Supervisor 主管 Agent 調度「研究員」與「文案師」
  4. [**全渠道客戶服務自動化平台**](./階段三_企業級進階實戰與多代理/客戶服務自動化平台/README.md)：統一 Webhook、意圖分流、人機轉接與工單追蹤

👉 **[進入階段三完整教學 ➔](./階段三_企業級進階實戰與多代理/README.md)**
