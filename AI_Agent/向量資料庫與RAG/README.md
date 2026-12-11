📍 **學習進度**：[AI 教學總覽](../README.md) ➔ **Qdrant 獨立實作**

# Qdrant 獨立實作

完成 Qdrant 與 Gemini 憑證設定後，從 **範例 1** 開始。每個範例都有自己的資料檔、寫入流程、查詢流程與集合（Collection），可以分開實作。

![Qdrant 獨立實作。範例 1 員工手冊、範例 2 餐廳菜單、範例 3 維修客服信，各自讀寫自己的集合](./images/rag_qdrant_roadmap.svg)

<a name="qdrant-setup"></a>

## 前置設定

- **Qdrant 擇一**。完成 [Qdrant Cloud 連線設定](./Qdrant設定/README.md) 或 [Qdrant Docker 地端連線設定](./Qdrant_Docker設定/README.md)。
- **模型憑證**。設定 [Google Gemini 憑證](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)，供嵌入模型（Embedding Model）和聊天模型使用。
- **範例 3 另需**。[Gmail 憑證](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-gmail-憑證) 用於讀信與建立草稿，[Supabase 連線](../../雲端資料庫整合/Supabase設定/README.md) 用於記錄工單。

<a name="qdrant-collections"></a>

## 範例 1～3

每次建立該範例需要的集合即可。三個集合都使用 3072 維向量和餘弦相似度（Cosine）。

| 教學 | 資料與集合 | 實作重點 |
| :--- | :--- | :--- |
| [範例 1　公司員工手冊問答機器人](./05_公司員工手冊問答機器人/README.md) | [員工手冊](./05_公司員工手冊問答機器人/星橋數位員工手冊.md) → `handbook` | 上傳文字、分段、寫入向量，再從聊天視窗查詢條文。 |
| [範例 2　餐廳菜單智慧推薦](./06_餐廳菜單智慧推薦/README.md) | [菜單表格](./06_餐廳菜單智慧推薦/巷弄食堂菜單.csv) → `menu` | 每道菜各寫成一筆資料，建立 `metadata.素食` 索引，再按飲食條件檢索。 |
| [範例 3　維修中心客服信自動回覆](./07_維修中心客服信自動回覆/README.md) | [維修常見問答](./07_維修中心客服信自動回覆/快修通維修服務FAQ.md) → `repair-faq` | 查維修條文、建立 Gmail 回覆草稿，並寫入 Supabase 工單。 |

<a name="qdrant-extensions"></a>

## 選做延伸

已建好的集合可用於其他節點練習。這些教學依功能命名，範例 1～3 可獨立完成。

| 集合 | 選做練習 |
| :--- | :--- |
| `handbook` | [員工手冊檢索與雙語回答](../階段一_基礎專用AI節點/Basic_LLM_Chain/RAG整合版.md) |
| `menu` | [飲食條件抽取與素食過濾](../階段一_基礎專用AI節點/Information_Extractor/RAG整合版.md) |
| `repair-faq` | [情緒分流與保固條文檢索](../階段一_基礎專用AI節點/Sentiment_Analysis/RAG整合版.md)、[意圖分類與客服草稿](../階段一_基礎專用AI節點/Text_Classifier/RAG整合版.md) |
| `credit-card` | [信用卡集合連線驗證](./Qdrant設定/03_n8n連線與憑證設定.md#信用卡知識庫實作)、[信用卡主題摘要](../階段一_基礎專用AI節點/Summarization_Chain/RAG整合版.md) |

也可使用 [共用知識庫文件](./共用知識庫文件/) 測試其他文字素材。

[🏠 回 AI 教學總覽](../README.md) ｜ [➡️ 從範例 1 開始](./05_公司員工手冊問答機器人/README.md)
