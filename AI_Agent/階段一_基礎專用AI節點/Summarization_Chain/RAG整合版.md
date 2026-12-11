📍 **學習進度**：[🏠 階段一總覽](../README.md) ➔ [基礎範例 5（長文摘要）](./README.md) ➔ **整合 Qdrant RAG 版** ➔ [範例 6（基礎版）：Q&amp;A Chain](../Question_and_Answer_Chain/README.md)

---

# 📑 範例 5（整合 Qdrant RAG 版）：Summarization Chain ＋ 主題懶人包產生器

在 [基礎版 Summarization Chain](./README.md) 中，我們針對單一篇文章進行分塊摘要。但現實工作裡，一個主題（例如「旅遊保險與理賠規定」或「公司出差報帳規範」）往往散落在長達幾十頁手冊的多個章節裡。

本範例示範「**主題語意檢索 ＋ 摘要鏈濃縮**」兩段式架構：先請 **向量資料庫（Qdrant）** 一次撈出與目標主題最相關的 **8 個段落**，彙整成一份主題長文，再交給 **Summarization Chain** 分塊濃縮為一頁式繁體中文懶人包！

![範例 5（RAG 整合版）：Summarization Chain ＋ Qdrant 主題懶人包](./images/Summarization_Chain_RAG.svg)

---

## 📦 一、前置資料與共用知識庫準備

本工作流預設查詢 **`credit-card`** 集合（亦可一鍵切換為 `handbook`）：

1. 先前往 [**範例 6（Qdrant 持久化版）**](../Question_and_Answer_Chain/RAG整合版.md) 或使用 Qdrant 控制面板建立 `credit-card` 集合（`size: 3072`、`distance: "Cosine"`），並上傳 [`信用卡權益說明.txt`](../Question_and_Answer_Chain/信用卡權益說明.txt)。
2. 設定 **OpenRouter API**（`meta-llama/llama-3.3-70b-instruct:free`）與 **Google Gemini**（`models/gemini-embedding-001`）憑證。

---

## 📥 二、下載工作流程

- 🚀 [**下載整合版工作流：Summarization_Chain_RAG.json**](./Summarization_Chain_RAG.json)

---

## 🧩 三、工作流程運作亮點

1. **從 Qdrant 檢索主題段落（`topK: 8`）**：
   - 把 `summary_topic` 送進 Qdrant，一次抓回最相關的 8 個規章切片（約 4,800 字，橫跨不同子章節）。
2. **彙整檢索長文（Code 節點）**：
   - 把 8 筆獨立段落合併成一份完整長文 `document_content`，避免對每一個切片單獨摘要。
3. **Summarization Chain（`Chunk: 1000`、`Overlap: 200`）**：
   - 即使撈回的 8 個段落總長度超過單次模型安全範圍，摘要鏈仍會自動分塊融合，最後產出包含 **核心結論、重點條文、必看限制** 的一頁式懶人包。

> 💡 **一秒切換知識庫練習**：只要把 `從 Qdrant 檢索主題段落` 節點的 `Qdrant Collection` 從 `credit-card` 改為 `handbook`，再把 `summary_topic` 改成 `"出差住宿上限、膳雜費與發票報帳規定"`，就能立刻替「星橋數位員工手冊」產出出差報帳懶人包！

---

## 🧪 四、測試主題範例（修改「設定欲摘要的主題」即可測試）

| 測試集合 | 欲摘要主題（`summary_topic`） | 預期懶人包內容 |
| :---: | :--- | :--- |
| `credit-card` *(預設)* | `信用卡旅遊綜合保險、旅遊不便險、購物保護與保險理賠申請流程` | 整合第 5 章 5.1～5.4 條款：旅平險 500 萬、班機延誤每 4 小時 3,000 元、180 天內申請理賠與所需證明文件 |
| `credit-card` | `紅利點數累積規則、點數兌換與航空哩程換算` | 整合第 2 章：20 元／10 元積點、永久有效、長榮／華航 3 點＝1 哩、星宇 2.5 點＝1 哩 |
| `handbook` *(切換集合)* | `員工請假規定、特休天數、加班費倍率與誤餐費` | 整合員工手冊第 3～4 章：特休年資表、加班倍率 1.34/1.67 與 20:00 後誤餐費 150 元 |

---

## 🤖 五、AI 賦能延伸實作（附提詞）

<details>
<summary>👉 點擊展開可直接複製給 AI 助理的提詞</summary>

> 💡 **任務目標**：將產出的主題懶人包自動儲存為 Google Docs 教育訓練講義，或透過 Gmail 寄給新進同事。

```text
請幫我擴充「Summarization_Chain_RAG」工作流程：
1. 在「整理與發布懶人包摘要」之後，新增 Gmail 節點（Send a message）。
2. 郵件主旨設為「📌 知識庫主題懶人包：{{ $json.summary_topic }}」。
3. 郵件內文帶入 {{ $json.topic_summary_guide }}，自動整理成易讀的純文字或 HTML 郵件發送給團隊信箱。
請幫我建立節點並完成連線！
```
</details>

---

| ⬅️ 上一頁 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [📄 範例 5 基礎版（長文摘要）](./README.md) | [🟢 階段一總覽](../README.md) | [📄 範例 6（基礎版）：Q&amp;A Chain（記憶體版）](../Question_and_Answer_Chain/README.md) |
