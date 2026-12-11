📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **Qdrant 延伸 1／5 · 員工手冊檢索**<br>
⬅️ **上一步**：[範例 1 基礎提示詞](./README.md)

---

# Qdrant 延伸 1：檢索員工手冊並以雙語回答（Basic LLM Chain）

基礎範例 1 直接把單筆留言放進提示詞。但員工常問的是公司規定（「年假有幾天？」「加班誤餐費怎麼報？」），答案藏在幾千字的手冊裡，不可能每次整份貼進提示詞。

本範例 **不使用 AI 代理（AI Agent）**，只用最基礎的 **Basic LLM Chain** 搭配 **向量資料庫（Qdrant）**，一步一步拼出 **檢索增強生成（RAG）** 流程，讓你看懂底層怎麼運作。

### 🎯 本範例功能

- ✅ **共用 `handbook` 集合**：和 Qdrant 範例 2 同一份員工手冊，建好一次即可共用
- ✅ **手動拆解 RAG**：檢索 ➔ 合併段落 ➔ 注入提示詞 ➔ 產生回答，每一步都看得到
- ✅ **只呼叫一次模型**：用 Code 節點把 5 個段落合併，避免重複問 AI 5 次
- ✅ **雙語回答**：輸出繁體中文解答、引用章節與英文簡述

---

## ⚙️ 使用前準備

1. **建立 Qdrant 連線**：依照 [Qdrant Cloud 設定指南](../../向量資料庫與RAG/Qdrant設定/README.md)（或 [Qdrant Docker 地端指南](../../向量資料庫與RAG/Qdrant_Docker設定/README.md)）建立 `handbook` 集合（`size: 3072`、`distance: Cosine`）。
2. **寫入員工手冊**：到 [Qdrant 範例 2：公司員工手冊問答](../../向量資料庫與RAG/05_公司員工手冊問答機器人/README.md) 執行流程 A 的上傳表單，把 [`星橋數位員工手冊.md`](../../向量資料庫與RAG/05_公司員工手冊問答機器人/星橋數位員工手冊.md) 寫入 `handbook`。
3. **建立憑證**：
   - [OpenRouter API](../../../openrouter/README.md)（聊天生成，免費模型 `meta-llama/llama-3.3-70b-instruct:free`）
   - [Google Gemini](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)（向量嵌入，`models/gemini-embedding-001`）
4. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Basic_LLM_Chain_RAG.json`](./Basic_LLM_Chain_RAG.json)，並為各節點選好憑證。
5. **測試**：按下 **Execute Workflow**，點開 `Basic LLM Chain` 查看回答與引用章節。

---

## 🚀 工作流程架構

![Qdrant 延伸 1：Basic LLM Chain ＋ Qdrant 員工手冊檢索](./images/Basic_LLM_Chain_RAG.svg)

### 節點說明

#### 1. **執行工作流**（Manual Trigger）

手動按下執行測試。

#### 2. **模擬員工提問**（Edit Fields / Set）

設定 `employee_name` 與 `employee_question`。

#### 3. **從 Qdrant 檢索員工手冊**（Qdrant Vector Store：Get Many）

透過 `Embeddings Google Gemini` 把問題轉成 3072 維向量，從 `handbook` 取回最相似的 **5 個段落**（`topK: 5`）。

#### 4. **合併檢索段落**（Code：Run Once for All Items）

把 Qdrant 回傳的 5 筆資料合併成一個字串 `retrieved_context`，讓下游只呼叫一次語言模型。

> 💡 **為什麼一定要合併？** Qdrant 在 `Get Many` 模式回傳 5 個段落時，會輸出 **5 個獨立項目（Items）**。直接接到 Basic LLM Chain，n8n 會對每個項目各執行一次模型：等於問 AI 5 次、消耗 5 倍額度，而且每次只看到一個段落。先合併成 1 個項目，AI 才能一次讀完 5 段背景知識再綜合回答。

#### 5. **Basic LLM Chain**

把「員工提問 ＋ 檢索段落」注入提示詞，要求輸出繁體中文解答、引用章節與英文簡述。

#### 6. **OpenRouter 免費模型**（OpenAI Chat Model）

`Base URL` 設為 `https://openrouter.ai/api/v1`，使用 `meta-llama/llama-3.3-70b-instruct:free`（`temperature: 0.2`）。

---

## 🧪 測試題庫

直接修改「模擬員工提問」節點的 `employee_question` 驗證：

| 測試提問（`employee_question`） | 預期回答重點 |
| :--- | :--- |
| `我到職兩年半，年假有幾天？另外平日加班到晚上九點可以報晚餐嗎？` | 特休 **10 天**（滿 2 年未滿 3 年）；平日加班至 20:00 後可報 **誤餐費 150 元** |
| `去台中出差兩天一夜，住宿和膳雜費可以報多少？` | 住宿上限 **2,400 元／晚**、膳雜費每日 **600 元** |
| `可以用自己的 ChatGPT 整理客戶資料嗎？` | **不行**，請使用公司企業版 AI 工具（資訊安全章節） |
| `公司有提供員工宿舍嗎？` | 防幻覺：應回答手冊未提及，建議寄信至 `hr@starbridge.example` |

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：改成網頁表單提問，並把解答寄回給提問同仁。

```text
請幫我擴充「Basic_LLM_Chain_RAG」工作流程：
1. 把「執行工作流」與「模擬員工提問」替換為 n8n Form Trigger 節點，收集「同仁姓名（employee_name）」、「同仁信箱（employee_email）」與「想詢問的人資問題（employee_question）」。
2. 保留「從 Qdrant 檢索員工手冊」、「合併檢索段落」與「Basic LLM Chain」節點不變。
3. 在「Basic LLM Chain」後方串接 Gmail 節點（Send a message），把 AI 生成的繁體中文解答與引用章節寄給 {{ $('Form Trigger').item.json['同仁信箱'] }}。
請幫我建立節點並完成連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Basic_LLM_Chain_RAG.json)
- [📄 星橋數位員工手冊（知識文件）](../../向量資料庫與RAG/05_公司員工手冊問答機器人/星橋數位員工手冊.md)
- [📘 基礎版：Basic LLM Chain](./README.md)
- [🤖 Qdrant 範例 2：公司員工手冊問答（AI 代理版）](../../向量資料庫與RAG/05_公司員工手冊問答機器人/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 1 基礎提示詞](./README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [延伸 2 菜單素食篩選](../Information_Extractor/RAG整合版.md) ➔ |
