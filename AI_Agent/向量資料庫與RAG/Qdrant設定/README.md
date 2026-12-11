# 🔷 Qdrant Cloud 向量資料庫與 n8n 設定指南

- 🎯 **適用範例**：本章後三個範例（**05～07**），讓 AI 能「依照意思」而非只靠關鍵字找資料
- 📚 **章節與費用**：分為 3 個核心設定章節＋1 篇繁體中文 Embedding 選型指南，**完全免費、不用綁信用卡**
- ⚠️ **先修提醒**：實作前請先完成 [🤖 AI Agent 與 LLM 模型整合](../../AI_Agent/README.md)（熟悉 Chat Model、System Prompt、Memory 與 Tool 工具調用）
- 🐳 **地端自架選項**：若希望資料留在自己電腦，或不受免費叢集 7 天未活動休眠限制，可改看 [Qdrant Docker 地端安裝與 n8n 連線指南](../Qdrant_Docker設定/README.md)（範例 05～07 只需切換憑證即可無痛互通）

---

## 🗺️ 章節導覽（3 步輕鬆上手）

| 章節 | 主題 | 核心內容 |
| :---: | :--- | :--- |
| **第一章** | [📖 向量資料庫核心觀念](./01_向量資料庫核心觀念.md) | 向量資料庫 vs 關聯式資料庫、為何需要 Embedding Model、Dense／Sparse／Hybrid（混合檢索）、Payload 與完整 RAG 提問流程 |
| **第二章** | [🔷 Qdrant 介紹與雲端操作指南](./02_Qdrant介紹與雲端操作指南.md) | 認識 Qdrant 架構、免費註冊與建立 Cluster、使用 Web 圖形介面建立 Collection、設定索引、檢視／更新／刪除資料 |
| **第三章** | [🔐 n8n 連線與憑證設定](./03_n8n連線與憑證設定.md) | 在 n8n 建立 `Qdrant API` 憑證、節點設定要點、常見問題排錯與進入實戰範例 |
| **第四章（延伸閱讀）** | [🧠 繁體中文 Embedding 模型推薦指南](./04_繁體中文Embedding模型推薦指南.md) | 繁體中文選型原則、免費雲端／本機 Ollama／商用付費模型對照、避坑清單與換模型標準流程 |

---

## 📋 本章實作 Collection 規格速查表

本章範例 05～07 統一使用 Google 免費的 **`models/gemini-embedding-001`** 模型，建立 Collection 時請務必對齊以下規格：

| 對應範例 | Collection 名稱 | 向量維度 (`size`) | 距離公式 (`distance`) | 額外設定 |
| :---: | :---: | :---: | :---: | :--- |
| [05 公司員工手冊問答機器人](../05_公司員工手冊問答機器人/README.md) | `handbook` | `3072` | `Cosine` | — |
| [06 餐廳菜單智慧推薦](../06_餐廳菜單智慧推薦/README.md) | `menu` | `3072` | `Cosine` | 須建立 `metadata.素食` 的 `keyword` Payload Index |
| [07 維修中心客服信自動回覆](../07_維修中心客服信自動回覆/README.md) | `repair-faq` | `3072` | `Cosine` | — |

---

👉 **準備好了嗎？** [進入第一章：向量資料庫核心觀念 ➔](./01_向量資料庫核心觀念.md)
