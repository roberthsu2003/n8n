📍 **學習進度**：[🏠 階段一總覽](../README.md) ➔ [基礎範例 1（純提示詞）](./README.md) ➔ **整合 Qdrant RAG 版** ➔ [範例 2（RAG 版）](../Information_Extractor/RAG整合版.md)

---

# 🔗 範例 1（整合 Qdrant RAG 版）：Basic LLM Chain ＋ 員工手冊檢索

在 [基礎版 Basic LLM Chain](./README.md) 中，我們直接將單筆顧客留言塞進 **提示詞（Prompt）** 進行翻譯與回覆。但在實務上，員工或顧客常問公司內部規定（例如「年假有幾天？」「加班誤餐費怎麼報？」），這些答案藏在數千字的手冊裡，無法每次整份貼進提示詞。

本範例示範如何**不依賴 AI 代理（AI Agent）**，只用最基礎的 **Basic LLM Chain** 搭配 **向量資料庫（Qdrant）** 手動拼出標準 **檢索增強生成（RAG）** 管線，幫助您徹底看懂底層的運作流程。

![範例 1（RAG 整合版）：Basic LLM Chain ＋ Qdrant 員工手冊檢索](./images/Basic_LLM_Chain_RAG.svg)

---

## 📦 一、前置資料與共用知識庫準備

本工作流直接共用 **`handbook`** 集合（與進階實戰的「公司員工手冊問答機器人」同一份資料，**建好一次即可共用**）：

1. 完成 **向量資料庫（Qdrant）** 連線設定並建立 `handbook` 集合（`size: 3072`、`distance: "Cosine"`）：👉 [**Qdrant Cloud 設定指南**](../../向量資料庫與RAG/Qdrant設定/README.md)（或 [Qdrant Docker 地端指南](../../向量資料庫與RAG/Qdrant_Docker設定/README.md)）。
2. 前往 [**範例 05：公司員工手冊問答機器人**](../../向量資料庫與RAG/05_公司員工手冊問答機器人/README.md)，執行流程 A 的上傳表單，將 [`星橋數位員工手冊.md`](../../向量資料庫與RAG/05_公司員工手冊問答機器人/星橋數位員工手冊.md) 寫入 `handbook` 集合。
3. 準備兩組免費 API 憑證：
   - **OpenRouter API 憑證**（聊天生成）：參考 [**OpenRouter 設定指南**](../../../openrouter/README.md)，預設使用免費模型 `meta-llama/llama-3.3-70b-instruct:free`。
   - **Google Gemini 憑證**（向量嵌入）：參考 [**Gemini 與 Gmail 憑證設定**](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md)，用於 `models/gemini-embedding-001`。

---

## 📥 二、下載工作流程

- 🚀 [**下載整合版工作流：Basic_LLM_Chain_RAG.json**](./Basic_LLM_Chain_RAG.json)

---

## 🧩 三、節點詳細解析（手動拆解 RAG 原理）

| 順序 | 節點名稱 | 節點類型與模式 | 核心作用 |
| :---: | :--- | :--- | :--- |
| 1 | **執行工作流 (Manual Trigger)** | `Manual Trigger` | 手動點擊執行測試 |
| 2 | **模擬員工提問** | `Edit Fields (Set)` | 設定 `employee_name` 與 `employee_question` |
| 3 | **從 Qdrant 檢索員工手冊** | `Qdrant Vector Store`（`Get Many` / `load`） | 透過 `Embeddings Google Gemini` 將問題轉為 3072 維向量，從 `handbook` 撈回最相似的 **5 個段落（`topK: 5`）** |
| 4 | **合併檢索段落** | `Code`（`Run Once for All Items`） | **關鍵防雷節點！** 將 Qdrant 回傳的 5 筆資料合併成單一字串 `retrieved_context`，讓下游只呼叫 1 次語言模型 |
| 5 | **Basic LLM Chain** | `Basic LLM Chain` | 將「員工提問 ＋ 檢索段落」注入提示詞，要求輸出繁體中文解答、引用章節與英文簡述 |
| 6 | **OpenRouter 免費模型** | `OpenAI Chat Model` | 設定 `Base URL: https://openrouter.ai/api/v1`，調用 `meta-llama/llama-3.3-70b-instruct:free`（`temperature: 0.2`） |

> 💡 **為什麼一定要加「合併檢索段落 (Code)」節點？**  
> 在 n8n 中，`Qdrant Vector Store` 在 `Get Many`（`load`）模式下回傳 5 筆相關段落時，會輸出 **5 個獨立項目（5 Items）**。如果直接連到 `Basic LLM Chain`，n8n 會針對每個項目各執行一次模型（等於重複問 AI 5 次、消耗 5 倍額度，還只看到單一段落！）。透過 Code 節點先整批合併成 1 個項目，就能一次把 5 段背景知識完整交給 AI 綜合回答。

---

## 🧪 四、測試題庫（可直接修改「模擬員工提問」驗證）

| 測試提問（`employee_question`） | 預期檢索段落與回答重點 |
| :--- | :--- |
| `我到職兩年半，年假有幾天？另外平日加班到晚上九點可以報晚餐嗎？` | 特休 **10 天**（滿 2 年未滿 3 年）；平日加班至 20:00 後可報 **誤餐費 150 元** |
| `去台中出差兩天一夜，住宿和膳雜費可以報多少？` | 住宿上限 **2,400 元/晚**、膳雜費每日 **600 元** |
| `可以用自己的 ChatGPT 整理客戶資料嗎？` | **不行**，請使用公司企業版 AI 工具（依據資訊安全章節） |
| `公司有提供員工宿舍嗎？` | 測試防幻覺：應誠實回覆手冊未提及，建議寄信至 `hr@starbridge.example` |

---

## 🤖 五、AI 賦能延伸實作（附提詞）

<details>
<summary>👉 點擊展開可直接複製給 AI 助理的提詞</summary>

> 💡 **任務目標**：將手動測試改為網頁表單提問，並自動把人資解答寄信回覆給提問同仁。

```text
請幫我擴充「Basic_LLM_Chain_RAG」工作流程：
1. 把「執行工作流」與「模擬員工提問」替換為 n8n Form Trigger 節點，收集「同仁姓名（employee_name）」、「同仁信箱（employee_email）」與「想詢問的人資問題（employee_question）」。
2. 保留「從 Qdrant 檢索員工手冊」、「合併檢索段落」與「Basic LLM Chain」節點不變。
3. 在「Basic LLM Chain」後方串接 Gmail 節點（Send a message），把 AI 生成的繁體中文解答與引用章節寄給 {{ $('Form Trigger').item.json['同仁信箱'] }}。
請幫我建立節點並完成連線！
```
</details>

---

| ⬅️ 上一頁 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [📄 範例 1 基礎版（純提示詞）](./README.md) | [🟢 階段一總覽](../README.md) | [📄 範例 2（RAG 版）：Information Extractor ＋ 菜單過濾](../Information_Extractor/RAG整合版.md) |
