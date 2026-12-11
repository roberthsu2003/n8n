📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../README.md) › **02 向量資料庫實作**<br>
⬅️ **上一步**：[01 基礎 AI 節點](../階段一_基礎專用AI節點/README.md)

---

<a name="qdrant"></a>

# 🔷 02 向量資料庫實作：用 Qdrant 打造檢索增強生成（RAG）

**檢索增強生成（RAG）** 就像開書作答：先把手冊切成段落，用 **嵌入模型（Embedding Model）** 轉成向量並存入 Qdrant 的 **集合（Collection）**；收到問題時，流程先找出相關段落，再交給 **聊天模型（Chat Model）** 整理答案。本章六個範例各有自己的集合與測試資料：先做信用卡問答，再把基礎篇學過的翻譯、欄位抽取、情緒分流、意圖分類與摘要節點，各自接上一個知識庫。

> **兩個信用卡範例怎麼選？** [基礎篇的問答](../階段一_基礎專用AI節點/Question_and_Answer_Chain/README.md) 使用記憶體向量庫（Simple Vector Store），n8n 重啟後要重建。本章的 [Qdrant 版問答](./01_信用卡知識庫問答/README.md) 使用同一份手冊，寫入一次後就能長期查詢 `credit-card` 的條文。

---

<a name="qdrant-setup"></a>

## 🔑 前置準備

1. **選擇資料庫環境**：[🔷 Qdrant Cloud 設定](./Qdrant設定/README.md)（瀏覽器操作、免安裝），或 [🐳 Qdrant Docker 地端設定](./Qdrant_Docker設定/README.md)（資料留在本機）
2. **建立 n8n 憑證**：[🔐 Qdrant 連線憑證](./Qdrant設定/03_n8n連線與憑證設定.md) 與 [🤖 Google Gemini 憑證](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)
3. **聊天模型**：範例 1 使用 [OpenRouter](../../openrouter/README.md)；範例 2～6 的聊天模型和嵌入模型共用同一組 Google Gemini 憑證

![資料寫入與提問分成兩條流程，透過同一個 Qdrant 集合串接。](./images/rag_qdrant_roadmap.svg)

<details>
<summary>📋 <strong>建立集合時要填哪些參數？</strong></summary>

- 本章範本使用 `models/gemini-embedding-001`，集合的向量維度（`size`）設為 `3072`，距離公式（`distance`）選 `Cosine`。
- 範例 3 的 `menu` 需為 `metadata.素食`、範例 5 的 `appliance-manuals` 需為 `metadata.產品` 建立 `keyword` 索引，供過濾查詢使用。
- 詳細畫面與排錯可見 [集合規格速查表](./Qdrant設定/README.md#-本章實作集合collection規格速查表) 和 [n8n 連線與憑證設定](./Qdrant設定/03_n8n連線與憑證設定.md)。

</details>

---

<a name="qdrant-collections"></a>

## 📚 六個實作範例

| 範例 | 基礎節點 | 集合 | 情境 |
| :--- | :--- | :--- | :--- |
| [1. 信用卡知識庫問答](./01_信用卡知識庫問答/README.md) | Question and Answer Chain | `credit-card` | 上傳信用卡手冊，從聊天視窗查詢條文 |
| [2. 外籍同仁手冊翻譯問答](./02_外籍同仁手冊翻譯問答/README.md) | Basic LLM Chain（翻譯） | `handbook` | 外語提問先翻成中文檢索，再用原語言回答 |
| [3. 點餐需求欄位抽取](./03_點餐需求欄位抽取/README.md) | Information Extractor | `menu` | 從一句話抽出素食、辣度、過敏原、預算，再過濾菜單 |
| [4. 顧客留言情緒分流](./04_顧客留言情緒分流/README.md) | Sentiment Analysis | `repair-faq` | 正面致謝、中立查 FAQ、負面引用保固條款 |
| [5. 家電客服意圖分類](./05_家電客服意圖分類/README.md) | Text Classifier | `appliance-manuals` | 先判斷是哪種產品，再只查那本手冊 |
| [6. 租屋契約主題摘要](./06_租屋契約主題摘要/README.md) | Summarization Chain | `rental-guide` | 依主題撈出散落的條文，摘要成懶人包 |

**學習重點**：
- 範例 1：用 Qdrant 取代記憶體向量庫，n8n 重啟後資料仍在
- 範例 2～6：每個範例都分成「流程 A 寫入知識庫」與「流程 B 檢索並處理」，Qdrant 找回的多個段落先用 Code 節點合併成一筆，再交給基礎節點
- 範例 3、5：用中繼資料（Metadata）做附加資料過濾（Payload Filter），讓語意搜尋只在指定範圍內找

> 💡 建議先完成 [01 基礎 AI 節點](../階段一_基礎專用AI節點/README.md) 的對應範例，再做這裡的 Qdrant 版本，比較「直接處理」和「先查文件再處理」的差別。

---

## 🚀 快速開始

- 👉 **還沒有 Qdrant**：[進入 Qdrant Cloud 設定 ➔](./Qdrant設定/README.md)
- 👉 **已設定好連線**：[開始範例 1：信用卡知識庫問答 ➔](./01_信用卡知識庫問答/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [01 基礎 AI 節點](../階段一_基礎專用AI節點/README.md) | [🏠 AI Agent 與 LLM 模型整合](../README.md) | [Qdrant Cloud 設定總覽](./Qdrant設定/README.md) ➔<br>或 [Qdrant Docker 地端設定](./Qdrant_Docker設定/README.md) ➔ |
