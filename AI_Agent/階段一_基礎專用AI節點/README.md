# 🟢 階段一：基礎專用 AI 節點（含整合 Qdrant RAG 實戰版）

歡迎進入 **AI 應用學習第一階段**！

在本階段中，我們將學習 n8n 內建的 **六大專用 AI 基礎節點**。這些節點屬於「確定性的單向處理鏈（Chains）」，反應速度最快、消耗額度最少、結果精準可控。

為了讓基礎節點無痛接軌真實企業知識庫，前 6 個範例皆同時提供 **「基礎版（單純節點體驗）」** 與 **「整合 Qdrant RAG 版（連接 OpenRouter 免費模型 ＋ Google `gemini-embedding-001`）」**，並直接共用 [**🔷 向量資料庫與 RAG 專區**](../向量資料庫與RAG/README.md) 的 4 個 Qdrant 集合！

> 🤖 **本階段推薦免費憑證配置**：
> - **聊天語言模型**：[**OpenRouter 多模型聚合平台**](../../openrouter/README.md)（免費端點 `meta-llama/llama-3.3-70b-instruct:free`）
> - **向量嵌入模型**：[**Google Gemini 憑證設定**](../../雲端資料庫整合/Gemini與Gmail憑證/README.md)（免費 `models/gemini-embedding-001`，3072 維）
> - **向量資料庫**：[**Qdrant Cloud 設定指南**](../向量資料庫與RAG/Qdrant設定/README.md)（或 [Qdrant Docker 地端自架](../向量資料庫與RAG/Qdrant_Docker設定/README.md)）

---

## 🧭 階段一 範例導覽

![階段一：六大專用 AI 節點 ➔ 整合 Qdrant RAG 對應全圖](./images/stage1_overview.svg)

---

### 1. Basic LLM Chain（基礎提示詞與文字生成）
- **基礎版**：[**Basic LLM Chain 基礎說明**](./Basic_LLM_Chain/README.md)（[`Basic_LLM_Chain.json`](./Basic_LLM_Chain/Basic_LLM_Chain.json)）— 單次提示詞互動、英文留言翻譯與建議回覆。
- **整合 Qdrant RAG 版**：[**Basic LLM Chain ＋ 員工手冊檢索**](./Basic_LLM_Chain/RAG整合版.md)（[`Basic_LLM_Chain_RAG.json`](./Basic_LLM_Chain/Basic_LLM_Chain_RAG.json)）— 共用 **`handbook`** 集合，手動拆解檢索與合併段落原理。

---

### 2. Information Extractor（非結構化文字轉結構化 JSON）
- **基礎版**：[**Information Extractor 基礎說明**](./Information_Extractor/README.md)（[`Information_Extractor.json`](./Information_Extractor/Information_Extractor.json)）— 口語訂單轉強型別 JSON。
- **整合 Qdrant RAG 版**：[**Information Extractor ＋ 素食過濾推薦**](./Information_Extractor/RAG整合版.md)（[`Information_Extractor_RAG.json`](./Information_Extractor/Information_Extractor_RAG.json)）— 共用 **`menu`** 集合，抽取條件後觸發 `metadata.素食` 附加資料過濾並計算總價。

---

### 3. Sentiment Analysis（文字情緒分析與三路語意分流）
- **基礎版**：[**Sentiment Analysis 基礎說明**](./Sentiment_Analysis/README.md)（[`Sentiment_Analysis.json`](./Sentiment_Analysis/Sentiment_Analysis.json)）— 原生正／中／負三路輸出分流。
- **整合 Qdrant RAG 版**：[**Sentiment Analysis ＋ 保固客訴處理**](./Sentiment_Analysis/RAG整合版.md)（[`Sentiment_Analysis_RAG.json`](./Sentiment_Analysis/Sentiment_Analysis_RAG.json)）— 共用 **`repair-faq`** 集合，負面客訴自動查保固與進水條款產出安撫草稿與告警。

---

### 4. Text Classifier（文字意圖分類與動態多路路由）
- **基礎版**：[**Text Classifier 基礎說明**](./Text_Classifier/README.md)（[`Text_Classifier.json`](./Text_Classifier/Text_Classifier.json)）— 動態生成多端口業務派工路由。
- **整合 Qdrant RAG 版**：[**Text Classifier ＋ 專員查 FAQ 回覆**](./Text_Classifier/RAG整合版.md)（[`Text_Classifier_RAG.json`](./Text_Classifier/Text_Classifier_RAG.json)）— 共用 **`repair-faq`** 集合，依保固／報價／寄修專員角色強化查詢詞並彙流檢索回覆。

---

### 5. Summarization Chain（長文本智慧摘要濃縮）
- **基礎版**：[**Summarization Chain 基礎說明**](./Summarization_Chain/README.md)（[`Summarization_Chain.json`](./Summarization_Chain/Summarization_Chain.json)）— 長文切片（Chunking 1000 ＋ Overlap 200）濃縮。
- **整合 Qdrant RAG 版**：[**Summarization Chain ＋ 主題懶人包**](./Summarization_Chain/RAG整合版.md)（[`Summarization_Chain_RAG.json`](./Summarization_Chain/Summarization_Chain_RAG.json)）— 共用 **`credit-card`** 集合（可切換 `handbook`），檢索特定主題 8 段條文並濃縮成一頁式懶人包。

---

### 6. Question &amp; Answer Chain（RAG 規章知識庫問答）
- **基礎版（記憶體向量庫）**：[**Question &amp; Answer Chain 基礎說明**](./Question_and_Answer_Chain/README.md)（[`Question_and_Answer_Chain.json`](./Question_and_Answer_Chain/Question_and_Answer_Chain.json)、[`信用卡權益說明.txt`](./Question_and_Answer_Chain/信用卡權益說明.txt)）— 改用台灣聯合銀行《信用卡權益說明.txt》，搭配 OpenRouter 免費模型 ＋ 3072 維 Gemini 嵌入模型。
- **整合 Qdrant RAG 版（持久化）**：[**Question &amp; Answer Chain ＋ Qdrant 持久化版**](./Question_and_Answer_Chain/RAG整合版.md)（[`Question_and_Answer_Chain_RAG.json`](./Question_and_Answer_Chain/Question_and_Answer_Chain_RAG.json)）— 寫入 **`credit-card`** 集合，重啟不清空，支援聊天視窗連續提問。

---

### 7. [範例 7：Question &amp; Answer Chain 應用 1（LINE 智能客服整合）](./Question_and_Answer_Chain_應用1/README.md)
*落地真實通訊平台！整合 LINE Messaging API Webhook，透過提示詞約束與 Code 節點清除 Markdown，打造排版優美的手機端信用卡權益諮詢機器人。*
- **學習重點**：LINE Webhook 串接、手機端繁中排版提示詞、Code 節點正規表達式清洗、LINE Reply API 呼叫。
- **附帶樣版**：[`line_bot回應_2.json`](./Question_and_Answer_Chain_應用1/line_bot回應_2.json)、[`信用卡權益說明.txt`](./Question_and_Answer_Chain_應用1/信用卡權益說明.txt)

---

### 8. [範例 8：Question &amp; Answer Chain 應用 2（Google Drive 動態同步 + LINE 高可用客服）](./Question_and_Answer_Chain_應用2/README.md)
*企業級雲端維護與高可用架構！規章從 Google Drive 動態搜尋、下載、提取純文字並自動向量化；並以 Respond to Webhook 雙軌架構秒級響應，消滅 LINE 重複發送問題。*
- **學習重點**：Google Drive 檔案搜尋與下載、Extract from File 文字解析、Respond to Webhook 非同步雙軌防重送設計。
- **附帶樣版**：[`回應line_bot4.json`](./Question_and_Answer_Chain_應用2/回應line_bot4.json)、[`信用卡權益說明.txt`](./Question_and_Answer_Chain_應用2/信用卡權益說明.txt)

---

[⬅️ 返回 AI 總目錄](../README.md) ｜ [🔷 前往向量資料庫與 RAG 專區](../向量資料庫與RAG/README.md) ｜ [➡️ 前往階段二：AI Agent 核心與工具調用](../階段二_AI_Agent核心與工具調用/README.md)
