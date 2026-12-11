📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **Qdrant 延伸 5／5 · 信用卡主題摘要**<br>
⬅️ **上一步**：[延伸 4 意圖分類＋客服草稿](../Text_Classifier/RAG整合版.md)

---

# Qdrant 延伸 5：依主題檢索並產生信用卡懶人包（Summarization Chain）

基礎範例 5 摘要的是單一篇文章。但實際工作中，一個主題（例如「旅遊保險與理賠規定」）往往散落在手冊的好幾個章節裡。

本範例採用 **主題語意檢索 ＋ 摘要鏈濃縮** 兩段式架構：先請 **向量資料庫（Qdrant）** 撈出與主題最相關的 **8 個段落**，彙整成一份主題長文，再交給 **Summarization Chain** 濃縮成一頁式繁體中文懶人包。

### 🎯 本範例功能

- ✅ **依主題檢索**：一次撈回 8 個相關片段（約 4,800 字，橫跨不同章節）
- ✅ **彙整後再摘要**：先合併成一篇長文，避免每個片段各摘要一次
- ✅ **自動分塊**：摘要鏈以 `Chunk: 1000`、`Overlap: 200` 處理超長內容
- ✅ **一鍵切換知識庫**：預設 `credit-card`，也可改查 `handbook`

---

## ⚙️ 使用前準備

1. **建立 `credit-card` 集合並寫入手冊**：完成 [Qdrant 範例 1：信用卡知識庫問答](../../向量資料庫與RAG/01_信用卡知識庫問答/README.md) 的寫入步驟。
2. **建立憑證**：[OpenRouter API](../../../openrouter/README.md)（`meta-llama/llama-3.3-70b-instruct:free`）與 [Google Gemini](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)（`models/gemini-embedding-001`）。
3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Summarization_Chain_RAG.json`](./Summarization_Chain_RAG.json)，並為各節點選好憑證。
4. **測試**：按下 **Execute Workflow**，點開「整理與發布懶人包摘要」節點查看結果。

---

## 🚀 工作流程架構

![Qdrant 延伸 5：Summarization Chain ＋ Qdrant 主題懶人包](./images/Summarization_Chain_RAG.svg)

### 節點說明

#### 1. **從 Qdrant 檢索主題段落**（Qdrant Vector Store，`topK: 8`）

把 `summary_topic` 送進 Qdrant，抓回最相關的 8 個規章片段。

#### 2. **彙整檢索長文**（Code）

把 8 筆獨立段落合併成一份完整長文 `document_content`。

#### 3. **Summarization Chain**（`Chunk: 1000`、`Overlap: 200`）

即使 8 個段落加起來超過模型一次能處理的範圍，摘要鏈也會自動分塊再合併，產出包含 **核心結論、重點條文、必看限制** 的懶人包。

> 💡 **切換知識庫練習**：把「從 Qdrant 檢索主題段落」的 `Qdrant Collection` 從 `credit-card` 改為 `handbook`，再把 `summary_topic` 改成 `"出差住宿上限、膳雜費與發票報帳規定"`，就能替星橋數位員工手冊產出出差報帳懶人包。（需先完成 [Qdrant 範例 2](../../向量資料庫與RAG/05_公司員工手冊問答機器人/README.md) 的寫入。）

---

## 🧪 測試主題

修改「設定欲摘要的主題」節點的 `summary_topic` 即可測試：

| 集合 | 摘要主題（`summary_topic`） | 預期懶人包內容 |
| :---: | :--- | :--- |
| `credit-card`（預設） | `信用卡旅遊綜合保險、旅遊不便險、購物保護與保險理賠申請流程` | 整合第 5 章 5.1～5.4：旅平險 500 萬、班機延誤每 4 小時 3,000 元、180 天內申請理賠與所需文件 |
| `credit-card` | `紅利點數累積規則、點數兌換與航空哩程換算` | 整合第 2 章：20 元／10 元積點、永久有效、長榮／華航 3 點＝1 哩、星宇 2.5 點＝1 哩 |
| `handbook`（切換集合） | `員工請假規定、特休天數、加班費倍率與誤餐費` | 整合員工手冊第 3～4 章：特休年資表、加班倍率 1.34／1.67、20:00 後誤餐費 150 元 |

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：把主題懶人包寄給團隊，當作教育訓練講義。

```text
請幫我擴充「Summarization_Chain_RAG」工作流程：
1. 在「整理與發布懶人包摘要」之後，新增 Gmail 節點（Send a message）。
2. 郵件主旨設為「📌 知識庫主題懶人包：{{ $json.summary_topic }}」。
3. 郵件內文帶入 {{ $json.topic_summary_guide }}，自動整理成易讀的純文字或 HTML 郵件發送給團隊信箱。
請幫我建立節點並完成連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Summarization_Chain_RAG.json)
- [📄 信用卡權益說明（知識文件）](../Question_and_Answer_Chain/信用卡權益說明.txt)
- [📘 基礎版：Summarization Chain](./README.md)
- [💳 Qdrant 範例 1：信用卡知識庫問答](../../向量資料庫與RAG/01_信用卡知識庫問答/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [延伸 4 意圖分類＋客服草稿](../Text_Classifier/RAG整合版.md) | [🏠 基礎 AI 節點總覽](../README.md) | [01 基礎 AI 節點](../README.md) ➔ |
