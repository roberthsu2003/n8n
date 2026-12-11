📍 **學習進度**：[AI 教學總覽](../README.md) ➔ **階段一 基礎專用 AI 節點** ➔ [階段二 AI 代理](../階段二_AI_Agent核心與工具調用/README.md)

---

# 🟢 階段一：基礎專用 AI 節點

依序完成範例 1～6，從基礎提示詞走到信用卡知識庫問答。六個範例都能在 n8n 直接練習，無須事先設定 Qdrant。範例 6 使用 **記憶體向量庫（Simple Vector Store）**，重啟 n8n 後可重新執行工作流程重建。

開始前先準備 [OpenRouter 憑證](../../openrouter/README.md)。範例 6 另需 [Google Gemini 憑證](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證) 來生成嵌入向量（Embeddings）。

![階段一學習順序。範例 1～5 基礎處理，接著做範例 6 記憶體問答，完成後可選做 LINE 應用](./images/stage1_overview.svg)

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

### 6. [範例 6：Question &amp; Answer Chain（記憶體知識庫問答）](./Question_and_Answer_Chain/README.md)

用信用卡權益手冊練習 **檢索增強生成（RAG）**。先將文件寫入 n8n 記憶體，再找出相關段落交給問答鏈。

- [下載工作流程](./Question_and_Answer_Chain/Question_and_Answer_Chain.json)
- [下載信用卡權益說明](./Question_and_Answer_Chain/信用卡權益說明.txt)

## 選做練習

| 教學 | 練習內容 |
| :--- | :--- |
| [LINE 智慧客服](./Question_and_Answer_Chain_應用1/README.md) | 將記憶體知識庫問答接到 LINE。 |
| [Google Drive 規章同步與 LINE 客服](./Question_and_Answer_Chain_應用2/README.md) | 用 Google Drive 更新規章，再載入 n8n 記憶體。建議先完成 LINE 智慧客服。 |

---

[🏠 返回 AI 教學總覽](../README.md) ｜ [➡️ 前往階段二 AI 代理](../階段二_AI_Agent核心與工具調用/README.md)
