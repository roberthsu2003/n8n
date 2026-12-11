📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [02 向量資料庫實作](../README.md) › **範例 1／6 · 信用卡知識庫問答**<br>
⬅️ **上一步**：[Qdrant 前置設定](../README.md#qdrant-setup)

---

# Qdrant 範例 1：信用卡知識庫問答（資料長期保存版）

基礎範例 6 的知識庫放在 n8n 記憶體，重新啟動就會清空。本範例使用同一份信用卡權益手冊，改把文件片段與向量寫入 **向量資料庫（Qdrant）** 的 `credit-card` 集合（Collection）：只要寫入一次，n8n 重啟後仍可從聊天視窗查詢條文。

### 🎯 本範例功能

- ✅ **表單上傳手冊**：上傳 `信用卡權益說明.txt`，自動切分、生成嵌入向量並寫入 Qdrant
- ✅ **資料長期保存**：資料存在 Qdrant，n8n 重啟後不用重建
- ✅ **聊天視窗問答**：檢索器（Vector Store Retriever）取出相關片段交給問答鏈
- ✅ **防幻覺驗證**：手冊沒寫的問題，確認 AI 不會編造

---

## ⚙️ 使用前準備

1. **建立 Qdrant 連線**：完成 [Qdrant Cloud 設定](../Qdrant設定/README.md)（或 [Qdrant Docker 設定](../Qdrant_Docker設定/README.md)）與 [n8n 連線與憑證設定](../Qdrant設定/03_n8n連線與憑證設定.md)。
2. **建立集合**：在 Qdrant 建立 `credit-card`，向量維度（`size`）設為 `3072`，距離公式（`distance`）選 `Cosine`。
3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Question_and_Answer_Chain_RAG.json`](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/Question_and_Answer_Chain_RAG.json)。
4. **選擇憑證**：
   - 兩個 Qdrant 節點 ➔ 同一組 **Qdrant** 憑證
   - 兩個嵌入模型（Embedding Model）節點 ➔ **Google Gemini**
   - 聊天模型節點 ➔ **OpenRouter**

---

## 🚀 工作流程架構

寫入端與查詢端透過同一個 `credit-card` 集合串接：

![Qdrant 範例 1：寫入和查詢流程共用 credit-card 集合](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/images/Question_and_Answer_Chain_RAG.svg)

### 操作步驟

#### 1. **寫入知識庫**（Form Trigger ➔ Qdrant：Insert）

1. 打開「上傳信用卡權益說明」節點，按 **Test step** 開啟表單，上傳 [`信用卡權益說明.txt`](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/信用卡權益說明.txt)。
2. 工作流程會切分文件、生成嵌入向量並寫入 `credit-card`。
3. 到 Qdrant 的 **Collections** ➔ `credit-card` ➔ **Points**，確認看得到資料。

> ⚠️ 集合裡已經有同一版手冊時，可以直接跳到下一步。重複上傳會新增一份相同的片段。

#### 2. **測試問答**（Chat Trigger ➔ Question and Answer Chain）

回到畫布按 **Open chat** 逐題測試。檢索器會從 `credit-card` 取出相關片段，交給問答鏈回答。

> 💡 問答鏈的答案放在 `response` 欄位，但聊天視窗只會讀取 `output` 欄位。因此流程最後接了一個「整理聊天回覆」（Edit Fields）節點，把 `response` 轉存成 `output`，聊天視窗才會顯示文字答案。

---

## 🧪 測試題庫

| 可輸入的問題 | 核對內容 |
| :--- | :--- |
| `尊榮現金回饋卡次年刷多少可免年費？` | 次年刷滿 **12 萬元**（手冊第 1.1 節） |
| `這張信用卡有比特幣回饋嗎？` | 手冊未載明，確認答案沒有編造回饋條件 |

> 💡 試著重新啟動 n8n 後再問一次：只要 Qdrant 連得上，答案一樣查得到。這就是和記憶體向量庫最大的差別。

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/Question_and_Answer_Chain_RAG.json)
- [📄 信用卡權益說明（知識文件）](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/信用卡權益說明.txt)
- [🔷 Qdrant Cloud 設定](../Qdrant設定/README.md)／[🐳 Qdrant Docker 設定](../Qdrant_Docker設定/README.md)
- [🔐 n8n 連線與憑證設定](../Qdrant設定/03_n8n連線與憑證設定.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [Qdrant 前置設定](../README.md#qdrant-setup) | [🏠 向量資料庫實作總覽](../README.md) | [範例 2 外籍同仁手冊翻譯問答](../02_外籍同仁手冊翻譯問答/README.md) ➔ |
