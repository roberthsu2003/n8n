[🏠 回 n8n 教學講義](../README.md) · **n8n AI 教學**

# n8n AI 教學

先用提示詞（Prompt）處理一則客戶留言，再練習讓模型查閱信用卡手冊。到了向量資料庫實作，你會讓 AI 代理（AI Agent）把查詢文件當成工具，用在員工問答、菜單推薦與維修客服。

## 🚀 第一次練習

1. 打開 n8n。第一次使用畫布，可以先做 [n8n 初體驗](../初階範例/初體驗/README.md)。
2. 在 n8n 建立 [OpenRouter 憑證](../openrouter/README.md)。做到記憶體知識庫問答時，再建立 [Google Gemini 憑證](../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。
3. 進入 [基礎範例 1｜翻譯留言與擬回覆](./階段一_基礎專用AI節點/Basic_LLM_Chain/README.md)，匯入工作流程。在 `OpenAI Chat Model` 節點選取自己的憑證，執行後到 `Basic LLM Chain` 查看翻譯和回覆草稿。

## 🧭 學習地圖

![先練習文字處理，再用 n8n 記憶體做信用卡問答。Qdrant 路線也從信用卡手冊開始，接著練習員工問答、菜單推薦和維修客服。](./images/ai_learning_roadmap.svg)

| 章節 | 你會練習什麼 | 環境需求 |
| :--- | :--- | :--- |
| [01 基礎 AI 節點](./階段一_基礎專用AI節點/README.md) | 翻譯、欄位抽取、情緒分流、意圖分類、摘要與記憶體知識庫問答 | n8n、OpenRouter。問答範例另需 Google Gemini。 |
| [02 向量資料庫與檢索增強生成（RAG）](./向量資料庫與RAG/README.md) | 將手冊寫入 Qdrant，再練習文件檢索、工具呼叫（Tool Calling）與條件篩選 | n8n、Qdrant Cloud 或 Docker、Google Gemini。個別範例的額外憑證列在章節頁。 |

> 已做過文字處理與問答？可以直接從 [Qdrant 前置設定](./向量資料庫與RAG/README.md#qdrant-setup) 開始，再用同一份信用卡手冊練習寫入與查詢。

---

[🏠 回 n8n 教學講義](../README.md) · [進入 01 基礎 AI 節點 ➔](./階段一_基礎專用AI節點/README.md)
