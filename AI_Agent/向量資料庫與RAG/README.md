[🏠 AI 教學總覽](../README.md) · [01 基礎 AI 節點](../階段一_基礎專用AI節點/README.md) · **02 向量資料庫實作**

<a name="qdrant"></a>

# 向量資料庫（Qdrant）與檢索增強生成（RAG）

檢索增強生成（RAG）就像開書作答。先把手冊切成段落，使用嵌入模型（Embedding Model）轉成向量，並存入 Qdrant 的集合（Collection）。收到問題時，流程先找出相關段落，再交給聊天模型（Chat Model）整理答案。

> **兩個信用卡範例怎麼選？** [基礎篇的問答](../階段一_基礎專用AI節點/Question_and_Answer_Chain/README.md)使用記憶體向量庫（Simple Vector Store），n8n 重啟後要重建。本章的 [Qdrant 版問答](./01_信用卡知識庫問答/README.md)使用同一份手冊，能從聊天視窗查詢已寫入 `credit-card` 的條文。

<a name="qdrant-setup"></a>

## 🔑 前置設定

1. 選擇資料庫環境。用瀏覽器操作可從 [Qdrant Cloud 設定](./Qdrant設定/README.md)開始；已有 Docker 可選 [Qdrant 地端設定](./Qdrant_Docker設定/README.md)。
2. 在 n8n 設定 [Qdrant 連線憑證](./Qdrant設定/03_n8n連線與憑證設定.md)與 [Google Gemini 憑證](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。
3. 準備所選範例的額外憑證。範例 1 的聊天模型使用 [OpenRouter](../../openrouter/README.md)，範例 4 另需 [Gmail](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-gmail-憑證)與 [Supabase](../../雲端資料庫整合/Supabase設定/README.md)。

![資料寫入與提問分成兩條流程，透過同一個 Qdrant 集合串接。](./images/rag_qdrant_roadmap.svg)

<a name="qdrant-collections"></a>

## 📚 四個實作範例

第一次練習建議從信用卡問答開始。每個範例都有自己的集合（Collection）和測試資料，熟悉寫入與查詢後，可以依想做的應用選讀。

| 範例 | 集合（Collection） | 實作成果 |
| :--- | :--- | :--- |
| [1　信用卡知識庫問答](./01_信用卡知識庫問答/README.md) | `credit-card` | 上傳手冊，從聊天視窗查詢免年費門檻並核對原文。 |
| [2　公司員工手冊問答](./05_公司員工手冊問答機器人/README.md) | `handbook` | 讓 AI 代理（AI Agent）使用檢索工具回答員工問題，並列出手冊章節。 |
| [3　餐廳菜單智慧推薦](./06_餐廳菜單智慧推薦/README.md) | `menu` | 依素食條件篩選候選菜色，再根據預算推薦。 |
| [4　維修中心客服信](./07_維修中心客服信自動回覆/README.md) | `repair-faq` | 根據維修常見問答建立 Gmail 草稿，同步在 Supabase 留下工單。 |

<details>
<summary>建立集合時要填哪些參數？</summary>

- 本章範本使用 `models/gemini-embedding-001`，集合的向量維度（`size`）設為 `3072`，距離公式（`distance`）選 `Cosine`。
- 菜單範例的 `menu` 另需為 `metadata.素食` 建立 `keyword` 索引，供素食查詢使用。
- 詳細畫面與排錯可見 [集合規格速查表](./Qdrant設定/README.md#-本章實作集合collection規格速查表)和 [n8n 連線與憑證設定](./Qdrant設定/03_n8n連線與憑證設定.md)。

</details>

---

[⬅️ 回 01 基礎 AI 節點](../階段一_基礎專用AI節點/README.md) · [🏠 回 AI 教學總覽](../README.md) · [開始範例 1 ➔](./01_信用卡知識庫問答/README.md)
