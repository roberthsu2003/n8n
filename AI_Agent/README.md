# n8n AI 應用與 AI 代理（AI Agent）教學總覽

第一次學習可從階段一的 [範例 1 基礎提示詞](./階段一_基礎專用AI節點/Basic_LLM_Chain/README.md) 開始。先準備 [OpenRouter 憑證](../openrouter/README.md)，做到信用卡問答時再準備 [Google Gemini 憑證](../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。

![學習路線。先做六個基礎範例，再學 AI 代理，最後接上 Qdrant 實作持久化知識庫](./images/ai_learning_roadmap.svg)

## 學習順序

| 教學入口 | 學完會做什麼 | 資料庫需求 |
| :--- | :--- | :--- |
| [階段一　基礎專用 AI 節點](./階段一_基礎專用AI節點/README.md) | 練習提示詞、抽取、情緒分流、分類、摘要，最後用 [範例 6](./階段一_基礎專用AI節點/Question_and_Answer_Chain/README.md) 做信用卡問答。 | 範例 6 使用 n8n 記憶體，重啟後可重新執行建庫。 |
| [階段二　AI 代理（AI Agent）](./階段二_AI_Agent核心與工具調用/README.md) | 從對話記憶開始，再用 YouBike、天氣和新聞練習工具呼叫。 | 核心練習無須 Qdrant。 |
| [進階實作　向量資料庫與檢索增強生成（RAG）](./向量資料庫與RAG/README.md) | 用 Qdrant 建立可長期保存的知識庫，再接上員工手冊、菜單推薦或維修客服信。 | 依範例設定 [Qdrant Cloud](./向量資料庫與RAG/Qdrant設定/README.md) 或 [Qdrant Docker](./向量資料庫與RAG/Qdrant_Docker設定/README.md)。 |

做完信用卡問答後，也可以選做 [LINE 智慧客服](./階段一_基礎專用AI節點/Question_and_Answer_Chain_應用1/README.md)，再練習 [Google Drive 規章同步](./階段一_基礎專用AI節點/Question_and_Answer_Chain_應用2/README.md)。

若要練習報名表單、報表或以資料庫記錄客服工單，可參考 [雲端資料庫整合](../雲端資料庫整合/README.md)。
