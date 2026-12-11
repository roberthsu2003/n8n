📍 **目前位置**：[🏠 n8n 教學講義](../README.md) › **AI Agent 與 LLM 模型整合**<br>
⬅️ **上一步**：[n8n 教學講義](../README.md)

---

# 🤖 AI Agent 與 LLM 模型整合

- 🎯 **學習路線**：先用提示詞（Prompt）處理一則顧客留言，再讓模型查閱信用卡手冊，最後讓 **AI 代理（AI Agent）** 把查詢文件當成工具，用在員工問答、菜單推薦與維修客服
- 🧰 **環境需求**：n8n、OpenRouter 憑證；做到知識庫問答時再加上 Google Gemini 憑證與 Qdrant
- 🆓 **費用**：課程使用的模型與資料庫都有免費方案，不用綁信用卡

![先練習文字處理，再用 n8n 記憶體做信用卡問答。Qdrant 路線也從信用卡手冊開始，接著練習員工問答、菜單推薦和維修客服。](./images/ai_learning_roadmap.svg)

---

## 🗺️ 章節導覽

| 章節 | 主題 | 核心內容 | 環境需求 |
| :---: | :--- | :--- | :--- |
| **01** | [🧩 基礎 AI 節點：從提示詞到知識庫問答](./階段一_基礎專用AI節點/README.md) | 翻譯、欄位抽取、情緒分流、意圖分類、摘要與記憶體知識庫問答 | n8n、OpenRouter；問答範例另需 Google Gemini |
| **02** | [🔷 向量資料庫實作：用 Qdrant 打造檢索增強生成（RAG）](./向量資料庫與RAG/README.md) | 將手冊寫入 Qdrant，練習文件檢索、工具呼叫（Tool Calling）與條件篩選 | n8n、Qdrant Cloud 或 Docker、Google Gemini；個別範例的額外憑證列在章節頁 |
| **選讀** | [🦙 Ollama：在本機免費執行語言模型](./Ollama安裝與設定.md) | 在本機執行語言模型，不需要 API 金鑰 | 8 GB 以上記憶體 |

---

## 🚀 快速開始

1. **打開 n8n**：第一次使用畫布，可以先做 [n8n 初體驗](../初階範例/初體驗/README.md)。
2. **建立憑證**：在 n8n 建立 [OpenRouter 憑證](../openrouter/README.md)；做到記憶體知識庫問答時，再建立 [Google Gemini 憑證](../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。
3. **匯入第一個範例**：進入 [基礎範例 1：翻譯顧客留言並擬定回覆](./階段一_基礎專用AI節點/Basic_LLM_Chain/README.md)，在 `OpenAI Chat Model` 節點選取自己的憑證，執行後到 `Basic LLM Chain` 查看翻譯和回覆草稿。

- 👉 **第一次學 AI 節點**：[進入 01 基礎 AI 節點 ➔](./階段一_基礎專用AI節點/README.md)
- 👉 **已做過文字處理與問答**：[直接從 Qdrant 前置設定開始 ➔](./向量資料庫與RAG/README.md#qdrant-setup)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [n8n 教學講義](../README.md) | [🏠 n8n 教學講義](../README.md) | [01 基礎 AI 節點](./階段一_基礎專用AI節點/README.md) ➔ |
