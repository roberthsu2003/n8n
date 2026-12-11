# 🔷 Qdrant Cloud 向量資料庫與 n8n 設定指南

- 🎯 **適用範例**。進階的信用卡知識庫、專用節點整合與 AI 代理實戰會用到 Qdrant。階段一的 [範例 6 記憶體問答](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/README.md) 可直接練習。
- 📚 **章節與費用**：分為 3 個核心設定章節＋1 篇繁體中文嵌入模型選型指南，**完全免費、不用綁信用卡**
- 🐳 **地端自架選項**：若希望資料留在自己電腦，或不受免費叢集 7 天未活動休眠限制，可改看 [Qdrant Docker 地端安裝與 n8n 連線指南](../Qdrant_Docker設定/README.md)（所有範例只需切換憑證即可無痛互通）

---

## 🗺️ 章節導覽（3 步輕鬆上手）

| 章節 | 主題 | 核心內容 |
| :---: | :--- | :--- |
| **第一章** | [📖 向量資料庫核心觀念](./01_向量資料庫核心觀念.md) | 向量資料庫 vs 關聯式資料庫、為何需要 Embedding Model、Dense／Sparse／Hybrid（混合檢索）、Payload 與完整 RAG 提問流程 |
| **第二章** | [🔷 Qdrant 介紹與雲端操作指南](./02_Qdrant介紹與雲端操作指南.md) | 認識 Qdrant 架構、免費註冊與建立 Cluster、使用 Web 圖形介面建立 Collection、設定索引、檢視／更新／刪除資料 |
| **第三章** | [🔐 n8n 連線與憑證設定](./03_n8n連線與憑證設定.md) | 在 n8n 建立 `Qdrant API` 憑證、節點設定要點、常見問題排錯與進入實戰範例 |
| **第四章（延伸閱讀）** | [🧠 繁體中文 Embedding 模型推薦指南](./04_繁體中文Embedding模型推薦指南.md) | 繁體中文選型原則、免費雲端／本機 Ollama／商用付費模型對照、避坑清單與換模型標準流程 |

---

## 📋 本章實作集合（Collection）規格速查表

本專區統一使用 Google 免費的 **`models/gemini-embedding-001`** 模型，建立集合時請務必對齊以下規格：

| 集合（Collection）名稱 | 向量維度 (`size`) | 距離公式 (`distance`) | 額外設定 | 共用範例 |
| :---: | :---: | :---: | :--- | :--- |
| `handbook` | `3072` | `Cosine` | — | [範例 1（RAG 版）](../../階段一_基礎專用AI節點/Basic_LLM_Chain/RAG整合版.md) ＋ [05 員工手冊問答](../05_公司員工手冊問答機器人/README.md) |
| `menu` | `3072` | `Cosine` | 須建立 `metadata.素食` 的 `keyword` 索引 | [範例 2（RAG 版）](../../階段一_基礎專用AI節點/Information_Extractor/RAG整合版.md) ＋ [06 餐廳菜單推薦](../06_餐廳菜單智慧推薦/README.md) |
| `repair-faq` | `3072` | `Cosine` | — | [範例 3（RAG 版）](../../階段一_基礎專用AI節點/Sentiment_Analysis/RAG整合版.md) ＋ [範例 4（RAG 版）](../../階段一_基礎專用AI節點/Text_Classifier/RAG整合版.md) ＋ [07 維修客服回覆](../07_維修中心客服信自動回覆/README.md) |
| `credit-card` | `3072` | `Cosine` | — | [信用卡知識庫實作](./03_n8n連線與憑證設定.md#信用卡知識庫實作) ＋ [信用卡主題摘要](../../階段一_基礎專用AI節點/Summarization_Chain/RAG整合版.md) |

---

👉 **準備好了嗎？** [進入第一章：向量資料庫核心觀念 ➔](./01_向量資料庫核心觀念.md)
