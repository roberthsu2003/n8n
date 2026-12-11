📍 **學習進度**：[🏠 AI 總目錄](../README.md) ➔ **🟢 階段一：基礎專用 AI 節點** ➔ [🔷 先學 Qdrant](../向量資料庫與RAG/Qdrant設定/README.md) ➔ [🟡 階段二：整合應用](../階段二_AI_Agent核心與工具調用/README.md)

---

# 🟢 階段一：基礎專用 AI 節點

歡迎進入 **AI 應用學習第一階段**！  
這六個節點屬於「確定性的單向處理鏈」，建議先依序學習 **前 5 個節點（純基礎版，無須外部資料庫）**，接著完成 **向量資料庫（Qdrant）** 設定，最後再實作 **範例 6：Question &amp; Answer Chain**。

![階段一課堂教學順序：1～5 基礎節點 ➔ 先學 Qdrant ➔ 第 6 節點與 LINE 應用](./images/stage1_overview.svg)

---

### 1. [範例 1：Basic LLM Chain（基礎提示詞與文字生成）](./Basic_LLM_Chain/README.md)
*最純粹的 AI 入門！透過提示詞與大型語言模型互動，完成英文留言翻譯與建議回覆。*
- **學習重點**：`Basic LLM Chain` 節點設定、動態表達式 `{{ $json.text }}`、多語言翻譯。
- **附帶樣版**：[`Basic_LLM_Chain.json`](./Basic_LLM_Chain/Basic_LLM_Chain.json)

---

### 2. [範例 2：Information Extractor（非結構化文字轉結構化 JSON）](./Information_Extractor/README.md)
*告別複雜正規表達式！從雜亂留言或郵件中，以強型別 JSON 結構規格精準抽取欄位。*
- **學習重點**：JSON 結構規格（JSON Schema）定義、商品陣列物件抽取、資料型別轉換。
- **附帶樣版**：[`Information_Extractor.json`](./Information_Extractor/Information_Extractor.json)

---

### 3. [範例 3：Sentiment Analysis（文字情緒分析與三路語意分流）](./Sentiment_Analysis/README.md)
*即時掌握顧客情緒！原生自帶正面、中立、負面三路輸出端口，達成秒級客訴預警。*
- **學習重點**：AI 語意路由器概念、原生三路端口分流（免外接 IF 節點）、信心評分指標。
- **附帶樣版**：[`Sentiment_Analysis.json`](./Sentiment_Analysis/Sentiment_Analysis.json)

---

### 4. [範例 4：Text Classifier（文字意圖分類與動態多路路由）](./Text_Classifier/README.md)
*自動化流程的智慧總機！依據定義的分類項目動態生成輸出端口，實現跨部門自動派工。*
- **學習重點**：動態多端口路由機制、分類描述寫作技巧、多標籤與容錯分支。
- **附帶樣版**：[`Text_Classifier.json`](./Text_Classifier/Text_Classifier.json)

---

### 5. [範例 5：Summarization Chain（長文本智慧摘要濃縮）](./Summarization_Chain/README.md)
*長篇大論救星！自動將長文切片（1,000 字）並保留重疊緩衝（200 字），產出條理分明的精準摘要。*
- **學習重點**：克服文字長度上限、分塊（Chunking）與重疊（Overlap）原理、結構化決策摘要。
- **附帶樣版**：[`Summarization_Chain.json`](./Summarization_Chain/Summarization_Chain.json)

---

> ⚠️ **學習範例 6 前必看：請先完成 Qdrant 設定！**  
> 在開始 **範例 6（Question &amp; Answer Chain）** 之前，請務必先完成 **向量資料庫（Qdrant）** 註冊、建立 `credit-card` 集合與 n8n 憑證設定，再回來進行實作：  
> 👉 [**前往設定：Qdrant 向量資料庫與 n8n 連線指南**](../向量資料庫與RAG/Qdrant設定/README.md)

### 6. [範例 6：Question &amp; Answer Chain（RAG 規章知識庫問答）](./Question_and_Answer_Chain/README.md)
*標準 **檢索增強生成（RAG）** 知識庫問答！使用台灣聯合銀行《信用卡權益說明.txt》，讓 AI 嚴格依據規章條文回覆卡友提問，徹底消除模型幻覺。*
- **學習重點**：Write／Retrieve 雙向量庫架構、檢索適配器（Vector Store Retriever）、`models/gemini-embedding-001`（3072 維）向量化與防幻覺驗證。
- **雙版本入口**：
  - 🧠 [基礎記憶體版教學](./Question_and_Answer_Chain/README.md)（[`Question_and_Answer_Chain.json`](./Question_and_Answer_Chain/Question_and_Answer_Chain.json)）
  - 🔷 [**Qdrant 持久化版教學（須先設定 Qdrant）**](./Question_and_Answer_Chain/RAG整合版.md)（[`Question_and_Answer_Chain_RAG.json`](./Question_and_Answer_Chain/Question_and_Answer_Chain_RAG.json)）
- **知識文件**：[`信用卡權益說明.txt`](./Question_and_Answer_Chain/信用卡權益說明.txt)

---

[🏠 返回 AI 總目錄](../README.md) ｜ [🔷 先學 Qdrant 向量資料庫](../向量資料庫與RAG/Qdrant設定/README.md) ｜ [➡️ 前往階段二：整合應用](../階段二_AI_Agent核心與工具調用/README.md)
