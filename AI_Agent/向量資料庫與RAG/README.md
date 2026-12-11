📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../README.md) › **02 向量資料庫實作**<br>
⬅️ **上一步**：[01 基礎 AI 節點](../階段一_基礎專用AI節點/README.md)

---

<a name="qdrant"></a>

# 🔷 02 向量資料庫實作：用 Qdrant 打造檢索增強生成（RAG）

**檢索增強生成（RAG）** 就像開書作答：先把手冊切成段落，用 **嵌入模型（Embedding Model）** 轉成向量並存入 Qdrant 的 **集合（Collection）**；收到問題時，流程先找出相關段落，再交給 **聊天模型（Chat Model）** 整理答案。本章四個範例各有自己的集合與測試資料，從信用卡問答一路做到自動回覆客服信。

> **兩個信用卡範例怎麼選？** [基礎篇的問答](../階段一_基礎專用AI節點/Question_and_Answer_Chain/README.md) 使用記憶體向量庫（Simple Vector Store），n8n 重啟後要重建。本章的 [Qdrant 版問答](./01_信用卡知識庫問答/README.md) 使用同一份手冊，寫入一次後就能長期查詢 `credit-card` 的條文。

---

<a name="qdrant-setup"></a>

## 🔑 前置準備

1. **選擇資料庫環境**：[🔷 Qdrant Cloud 設定](./Qdrant設定/README.md)（瀏覽器操作、免安裝），或 [🐳 Qdrant Docker 地端設定](./Qdrant_Docker設定/README.md)（資料留在本機）
2. **建立 n8n 憑證**：[🔐 Qdrant 連線憑證](./Qdrant設定/03_n8n連線與憑證設定.md) 與 [🤖 Google Gemini 憑證](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)
3. **個別範例的額外憑證**：範例 1 的聊天模型使用 [OpenRouter](../../openrouter/README.md)；範例 4 另需 [Gmail](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-gmail-憑證) 與 [Supabase](../../雲端資料庫整合/Supabase設定/README.md)

![資料寫入與提問分成兩條流程，透過同一個 Qdrant 集合串接。](./images/rag_qdrant_roadmap.svg)

<details>
<summary>📋 <strong>建立集合時要填哪些參數？</strong></summary>

- 本章範本使用 `models/gemini-embedding-001`，集合的向量維度（`size`）設為 `3072`，距離公式（`distance`）選 `Cosine`。
- 菜單範例的 `menu` 另需為 `metadata.素食` 建立 `keyword` 索引，供素食查詢使用。
- 詳細畫面與排錯可見 [集合規格速查表](./Qdrant設定/README.md#-本章實作集合collection規格速查表) 和 [n8n 連線與憑證設定](./Qdrant設定/03_n8n連線與憑證設定.md)。

</details>

---

<a name="qdrant-collections"></a>

## 📚 四個實作範例

### 1. [信用卡知識庫問答（資料長期保存版）](./01_信用卡知識庫問答/README.md)

集合：`credit-card`。用表單上傳信用卡手冊，從聊天視窗查詢免年費門檻並核對原文。建議第一次練習從這裡開始。

**學習重點**：
- 用 Qdrant 取代記憶體向量庫，n8n 重啟後資料仍在
- 寫入端與查詢端共用同一個集合與嵌入模型

---

### 2. [HR 員工手冊問答機器人](./05_公司員工手冊問答機器人/README.md)

集合：`handbook`。讓 **AI 代理（AI Agent）** 使用檢索工具回答員工問題，並列出依據的手冊章節。

**學習重點**：
- 把 Qdrant 當成 AI 代理的工具（Tool Calling）
- 用 Markdown 標題切塊，讓每段盡量是完整小節

---

### 3. [依飲食條件推薦餐廳菜色](./06_餐廳菜單智慧推薦/README.md)

集合：`menu`。CSV 每道菜存成一筆向量，依素食條件篩選候選菜色，再根據預算推薦。

**學習重點**：
- 中繼資料（Metadata）與附加資料過濾（Payload Filter）
- 語意搜尋與精確過濾的分工

---

### 4. [客服信自動回覆與工單紀錄](./07_維修中心客服信自動回覆/README.md)

集合：`repair-faq`。根據維修常見問答建立 Gmail 草稿，同步在 Supabase 留下工單。

**學習重點**：
- Qdrant 與 Supabase 各司其職：語意檢索 vs 紀錄統計
- 結構化輸出解析器與人機協作（Human-in-the-loop）審核

---

## 🚀 快速開始

- 👉 **還沒有 Qdrant**：[進入 Qdrant Cloud 設定 ➔](./Qdrant設定/README.md)
- 👉 **已設定好連線**：[開始範例 1：信用卡知識庫問答 ➔](./01_信用卡知識庫問答/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [01 基礎 AI 節點](../階段一_基礎專用AI節點/README.md) | [🏠 AI Agent 與 LLM 模型整合](../README.md) | [Qdrant Cloud 設定總覽](./Qdrant設定/README.md) ➔<br>或 [Qdrant Docker 地端設定](./Qdrant_Docker設定/README.md) ➔ |
