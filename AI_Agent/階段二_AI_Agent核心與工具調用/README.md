📍 **學習進度**：[AI 教學總覽](../README.md) ➔ [階段一 基礎專用 AI 節點](../階段一_基礎專用AI節點/README.md) ➔ **階段二 AI 代理**

# 階段二　AI 代理（AI Agent）與知識庫應用

先學代理如何記住對話、選擇工具。要讓代理依據自己的文件回答時，再用 Qdrant 建立知識庫。

![階段二順序。先練習代理與工具，再用 Qdrant 建庫，最後共用同一批集合練習其他節點](./images/stage2_overview.svg)

## 一、AI 代理核心練習

依序練習多輪對話、單一工具和多工具選擇。這三個範例無須 Qdrant。

| 範例 | 主題 | 學習重點 | 教學與工作流 |
| :---: | :--- | :--- | :--- |
| **1** | **智慧客服聊天機器人** | 聊天觸發（Chat Trigger）、系統提示詞與對話記憶（Memory） | [📖 教學](./智能客服聊天機器人/README.md) ｜ [📦 JSON](./智能客服聊天機器人/智能客服聊天機器人.json) |
| **2** | **臺北市 YouBike 2.0 即時查詢** | 掛載單一請求工具（HTTP Request Tool），練習撰寫工具描述 | [📖 教學](./台北市youbike站點資訊查詢/README.md) ｜ [📦 JSON](./台北市youbike站點資訊查詢/台北市youbike站點資訊查詢.json) |
| **3** | **即時天氣與新聞助理** | 多工具並存自主決策、`$fromAI()` 動態參數注入與 RSS 讀取 | [📖 教學](./天氣和新聞查詢_使用Ollama/README.md) ｜ [📦 JSON](./天氣和新聞查詢_使用Ollama/天氣和新聞查詢_使用Ollama.json) |

---

## 二、Qdrant 知識庫實作

先從 [Qdrant 設定與集合對照表](../向量資料庫與RAG/README.md) 選擇雲端或地端。選下面一個題目，建立對應集合，再用範本的寫入端放入文件、查詢端測試回答。要練習同一集合的其他用途，可接著做第三節。

| 實戰範例 | 情境與集合 | 核心技術 | 教學與工作流 |
| :---: | :--- | :--- | :--- |
| **05** | **公司員工手冊問答機器人**（`handbook`） | Markdown 標題切塊、`models/gemini-embedding-001`、AI Agent 多輪追問與章節溯源 | [📖 教學](../向量資料庫與RAG/05_公司員工手冊問答機器人/README.md) ｜ [📦 JSON](../向量資料庫與RAG/05_公司員工手冊問答機器人/公司員工手冊問答機器人.json) |
| **06** | **餐廳菜單智慧推薦**（`menu`） | CSV 每列轉向量、`metadata.素食` 附加資料索引、雙檢索工具與預算計算 | [📖 教學](../向量資料庫與RAG/06_餐廳菜單智慧推薦/README.md) ｜ [📦 JSON](../向量資料庫與RAG/06_餐廳菜單智慧推薦/餐廳菜單智慧推薦.json) |
| **07** | **維修中心客服信自動回覆**（`repair-faq` ＋ Supabase） | Gmail 自動讀信、結構化輸出解析器、人機審核草稿與 Supabase 工單閉環 | [📖 教學](../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md) ｜ [📦 JSON](../向量資料庫與RAG/07_維修中心客服信自動回覆/維修中心客服信自動回覆.json) |

---

## 三、共用知識庫延伸練習

先將文件寫入對應集合，再選擇想練習的節點。`handbook`、`menu`、`repair-faq` 可用上一節的實戰範本建庫。若選信用卡主題摘要，請先完成 [信用卡知識庫實作](../向量資料庫與RAG/Qdrant設定/03_n8n連線與憑證設定.md#信用卡知識庫實作)。

| 對應節點 | 整合應用情境 | 共用 Qdrant 集合 | 教學與工作流 |
| :---: | :--- | :---: | :--- |
| **1. Basic LLM Chain** | 員工手冊檢索 ➔ 合併段落 ➔ 雙語解答 | `handbook` | [📖 教學](../階段一_基礎專用AI節點/Basic_LLM_Chain/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Basic_LLM_Chain/Basic_LLM_Chain_RAG.json) |
| **2. Information Extractor** | 抽取飲食條件 JSON ➔ `metadata.素食` 過濾檢索 ➔ 算總價 | `menu` | [📖 教學](../階段一_基礎專用AI節點/Information_Extractor/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Information_Extractor/Information_Extractor_RAG.json) |
| **3. Sentiment Analysis** | 負面客訴／中立問價 ➔ 查保固與進水條款擬安撫草稿與告警 | `repair-faq` | [📖 教學](../階段一_基礎專用AI節點/Sentiment_Analysis/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Sentiment_Analysis/Sentiment_Analysis_RAG.json) |
| **4. Text Classifier** | 維修意圖四路分類 ➔ 專員強化查詢詞並共用查 FAQ | `repair-faq` | [📖 教學](../階段一_基礎專用AI節點/Text_Classifier/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Text_Classifier/Text_Classifier_RAG.json) |
| **5. Summarization Chain** | 檢索主題 8 段條文 ➔ 分塊濃縮成一頁式懶人包 | `credit-card` | [📖 教學](../階段一_基礎專用AI節點/Summarization_Chain/RAG整合版.md) ｜ [📦 JSON](../階段一_基礎專用AI節點/Summarization_Chain/Summarization_Chain_RAG.json) |

---

[⬅️ 階段一 基礎專用 AI 節點](../階段一_基礎專用AI節點/README.md) ｜ [🏠 AI 教學總覽](../README.md) ｜ [Qdrant 進階實作](../向量資料庫與RAG/README.md)
