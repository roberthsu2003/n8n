📍 **學習進度**：[🏠 AI 總目錄](../README.md) ➔ [🟢 階段一：基礎專用 AI 節點](../階段一_基礎專用AI節點/README.md) ➔ [🔷 Qdrant 設定](../向量資料庫與RAG/Qdrant設定/README.md) ➔ **🟡 階段二：整合應用**

---

# 🟡 階段二：AI 代理（AI Agent）與 Qdrant RAG 整合應用

歡迎進入 **AI 應用學習第二階段**！  
在此階段之前，您已經掌握了 **基礎專用 AI 節點**、**大型語言模型（LLM）** 與 **向量資料庫（Qdrant）**。現在我們將把這些技術串聯起來，涵蓋 **「前 5 個專用節點整合 Qdrant 實戰」**、**「AI 代理（AI Agent）記憶與外部工具調用」**，以及 **「三大企業級知識庫整合專案」**。

![階段二：Qdrant 與 AI 代理（AI Agent）整合應用總覽](./images/stage2_overview.svg)

---

## 一、前 5 節點升級：整合 Qdrant RAG 應用（OpenRouter ＋ Gemini 嵌入）

將階段一學過的前 5 個專用節點，直接串接共用的 4 個 Qdrant 知識庫（`handbook`、`menu`、`repair-faq`、`credit-card`），拆解檢索與生成結合的完整設計：

| 對應節點 | 整合應用情境 | 共用 Qdrant 集合 | 教學與工作流 |
| :---: | :--- | :---: | :--- |
| **1. Basic LLM Chain** | 員工手冊檢索 ➔ 合併段落 ➔ 雙語解答 | `handbook` | [📖 教學](../階段一_基礎專用AI節點/Basic_LLM_Chain/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Basic_LLM_Chain/Basic_LLM_Chain_RAG.json) |
| **2. Information Extractor** | 抽取飲食條件 JSON ➔ `metadata.素食` 過濾檢索 ➔ 算總價 | `menu` | [📖 教學](../階段一_基礎專用AI節點/Information_Extractor/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Information_Extractor/Information_Extractor_RAG.json) |
| **3. Sentiment Analysis** | 負面客訴／中立問價 ➔ 查保固與進水條款擬安撫草稿與告警 | `repair-faq` | [📖 教學](../階段一_基礎專用AI節點/Sentiment_Analysis/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Sentiment_Analysis/Sentiment_Analysis_RAG.json) |
| **4. Text Classifier** | 維修意圖四路分類 ➔ 專員強化查詢詞並共用查 FAQ | `repair-faq` | [📖 教學](../階段一_基礎專用AI節點/Text_Classifier/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Text_Classifier/Text_Classifier_RAG.json) |
| **5. Summarization Chain** | 檢索主題 8 段條文 ➔ 分塊濃縮成一頁式懶人包 | `credit-card` | [📖 教學](../階段一_基礎專用AI節點/Summarization_Chain/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Summarization_Chain/Summarization_Chain_RAG.json) |

---

## 二、AI 代理（AI Agent）核心與外部 API 工具

當任務需要「自主判斷要呼叫哪個工具」與「多輪連續對話記憶」時，就由 **AI 代理（AI Agent）** 登場：

| 範例 | 主題 | 學習重點 | 教學與工作流 |
| :---: | :--- | :--- | :--- |
| **1** | **智能客服聊天機器人** | Chat Trigger 對話入口、系統提示詞規範與 Window Buffer Memory 對話記憶 | [📖 教學](./智能客服聊天機器人/README.md) ｜ [📦 JSON](./智能客服聊天機器人/智能客服聊天機器人.json) |
| **2** | **臺北市 YouBike 2.0 即時查詢** | 掛載單一 HTTP Request Tool、工具描述對 AI 決策的影響 | [📖 教學](./台北市youbike站點資訊查詢/README.md) ｜ [📦 JSON](./台北市youbike站點資訊查詢/台北市youbike站點資訊查詢.json) |
| **3** | **即時天氣與新聞助理** | 多工具並存自主決策、`$fromAI()` 動態參數注入與 RSS 讀取 | [📖 教學](./天氣和新聞查詢_使用Ollama/README.md) ｜ [📦 JSON](./天氣和新聞查詢_使用Ollama/天氣和新聞查詢_使用Ollama.json) |

---

## 三、AI 代理（AI Agent）＋ Qdrant 企業知識庫實戰（含建庫表單）

這三個完整實戰同時提供 **「流程 A：表單上傳建立 Qdrant 集合」** 與 **「流程 B：AI Agent 掛載檢索工具問答」**，建立好的集合即可直接共用給上方第一節的 5 個整合應用：

| 實戰範例 | 情境與集合 | 核心技術 | 教學與工作流 |
| :---: | :--- | :--- | :--- |
| **05** | **公司員工手冊問答機器人**（`handbook`） | Markdown 標題切塊、`models/gemini-embedding-001`、AI Agent 多輪追問與章節溯源 | [📖 教學](../向量資料庫與RAG/05_公司員工手冊問答機器人/README.md) ｜ [📦 JSON](../向量資料庫與RAG/05_公司員工手冊問答機器人/公司員工手冊問答機器人.json) |
| **06** | **餐廳菜單智慧推薦**（`menu`） | CSV 每列轉向量、`metadata.素食` 附加資料索引、雙檢索工具與預算計算 | [📖 教學](../向量資料庫與RAG/06_餐廳菜單智慧推薦/README.md) ｜ [📦 JSON](../向量資料庫與RAG/06_餐廳菜單智慧推薦/餐廳菜單智慧推薦.json) |
| **07** | **維修中心客服信自動回覆**（`repair-faq` ＋ Supabase） | Gmail 自動讀信、結構化輸出解析器、人機審核草稿與 Supabase 工單閉環 | [📖 教學](../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md) ｜ [📦 JSON](../向量資料庫與RAG/07_維修中心客服信自動回覆/維修中心客服信自動回覆.json) |

---

[⬅️ 返回階段一：基礎專用 AI 節點](../階段一_基礎專用AI節點/README.md) ｜ [🔷 向量資料庫與 RAG 專區](../向量資料庫與RAG/README.md) ｜ [🏠 返回 AI 總目錄](../README.md)
