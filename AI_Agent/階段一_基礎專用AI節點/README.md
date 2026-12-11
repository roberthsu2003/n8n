📍 **學習進度**：[🏠 AI 總目錄](../README.md) ➔ **🟢 階段一：基礎專用 AI 節點** ➔ [🔷 先學 Qdrant 設定](../向量資料庫與RAG/Qdrant設定/README.md) ➔ [🟡 階段二：整合應用](../階段二_AI_Agent核心與工具調用/README.md)

---

# 🟢 階段一：基礎專用 AI 節點

歡迎進入 **AI 應用學習第一階段**！  
本階段的學習順序為：**先學會前 5 個基礎專用節點（純基礎版） ➔ 進入向量資料庫（Qdrant）設定 ➔ 再學習第 6 個問答鏈節點與 LINE 客服應用**。

![階段一課堂教學順序：1～5 基礎節點 ➔ 先學 Qdrant ➔ 第 6 節點與 LINE 應用](./images/stage1_overview.svg)

---

## 一、先學習：前 5 個基礎專用 AI 節點（純基礎版）

這五個節點屬於「確定性的單向處理鏈」，不需設定任何外部資料庫，最適合建立提示詞與節點資料流基礎：

| 範例 | 節點名稱 | 學習重點 | 教學文件與樣版 |
| :---: | :--- | :--- | :--- |
| **1** | **Basic LLM Chain** | 基礎提示詞、動態表達式 `{{ $json.text }}`、多語言翻譯 | [📖 教學](./Basic_LLM_Chain/README.md) ｜ [📦 JSON](./Basic_LLM_Chain/Basic_LLM_Chain.json) |
| **2** | **Information Extractor** | 非結構化文字轉強型別 JSON（取代正規表達式） | [📖 教學](./Information_Extractor/README.md) ｜ [📦 JSON](./Information_Extractor/Information_Extractor.json) |
| **3** | **Sentiment Analysis** | 正／中／負原生三路語意分流、免外接 IF 節點 | [📖 教學](./Sentiment_Analysis/README.md) ｜ [📦 JSON](./Sentiment_Analysis/Sentiment_Analysis.json) |
| **4** | **Text Classifier** | 依據分類清單動態生成多路輸出端口、業務自動派工 | [📖 教學](./Text_Classifier/README.md) ｜ [📦 JSON](./Text_Classifier/Text_Classifier.json) |
| **5** | **Summarization Chain** | 克服長度上限、自動分塊（Chunk 1000 ＋ 重疊 200）濃縮摘要 | [📖 教學](./Summarization_Chain/README.md) ｜ [📦 JSON](./Summarization_Chain/Summarization_Chain.json) |

---

## 二、銜接必學：學習第 6 個節點前，先認識 Qdrant 向量資料庫

在進入第 6 個 **問答鏈（Question &amp; Answer Chain）** 之前，請先完成 **向量資料庫（Qdrant）** 觀念與免費帳號設定，並準備好 **OpenRouter** 與 **Google Gemini** 免費憑證：

- 🔷 [**前往學習：Qdrant Cloud 註冊與連線設定（含核心觀念）**](../向量資料庫與RAG/Qdrant設定/README.md)
- 🐳 [**選讀：Qdrant Docker 地端安裝指南**](../向量資料庫與RAG/Qdrant_Docker設定/README.md)
- 🌐 [**前置憑證：OpenRouter 免費模型**](../../openrouter/README.md) ｜ 🤖 [**Google Gemini 嵌入模型（3072 維）**](../../雲端資料庫整合/Gemini與Gmail憑證/README.md)

---

## 三、再學習：第 6 個節點（Question &amp; Answer Chain）與 LINE 應用

學完 Qdrant 後，即可運用台灣聯合銀行 [**《信用卡權益說明.txt》**](./Question_and_Answer_Chain/信用卡權益說明.txt) 完成企業規章問答與手機端 LINE 客服機器人：

| 範例 | 節點／應用主題 | 學習重點 | 教學文件與樣版 |
| :---: | :--- | :--- | :--- |
| **6** | **Question &amp; Answer Chain**（基礎記憶體版） | 使用《信用卡權益說明.txt》、Write／Retrieve 雙節點架構、防幻覺測試 | [📖 教學](./Question_and_Answer_Chain/README.md) ｜ [📦 JSON](./Question_and_Answer_Chain/Question_and_Answer_Chain.json) |
| **6-RAG** | **Question &amp; Answer Chain**（Qdrant 持久化版） | 升級寫入 Qdrant `credit-card` 集合、表單建庫 ＋ Chat Trigger 永久查詢 | [📖 教學](./Question_and_Answer_Chain/RAG整合版.md) ｜ [📦 JSON](./Question_and_Answer_Chain/Question_and_Answer_Chain_RAG.json) |
| **7** | **應用 1：LINE 智能客服整合** | LINE Messaging API、無 Markdown 排版提示詞與 Code 清洗器 | [📖 教學](./Question_and_Answer_Chain_應用1/README.md) ｜ [📦 JSON](./Question_and_Answer_Chain_應用1/line_bot回應_2.json) |
| **8** | **應用 2：Google Drive + LINE 高可用客服** | Google Drive 雲端同步規章 ＋ Respond to Webhook 雙軌防重送 | [📖 教學](./Question_and_Answer_Chain_應用2/README.md) ｜ [📦 JSON](./Question_and_Answer_Chain_應用2/回應line_bot4.json) |

---

> 💡 **下一步去哪裡？** 完成階段一與 Qdrant 後，請進入 [**🟡 階段二：AI Agent 與 Qdrant RAG 整合應用**](../階段二_AI_Agent核心與工具調用/README.md)，學習如何把前面學過的 5 個基礎節點全面整合 Qdrant，並加上 AI 代理工具調用打造完整實戰專案！

[🏠 返回 AI 總目錄](../README.md) ｜ [🔷 Qdrant 設定指南](../向量資料庫與RAG/Qdrant設定/README.md) ｜ [➡️ 前往階段二：整合應用](../階段二_AI_Agent核心與工具調用/README.md)
