📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **Qdrant 延伸 2／5 · 菜單素食篩選**<br>
⬅️ **上一步**：[延伸 1 員工手冊檢索](../Basic_LLM_Chain/RAG整合版.md)

---

# Qdrant 延伸 2：抽取飲食條件後過濾菜單（Information Extractor）

基礎範例 2 學會把口語訂單抽成 JSON。實際流程裡，抽完欄位的下一步通常是 **拿這些條件去資料庫過濾，再做語意檢索**。

本範例結合 **Information Extractor** 與 **向量資料庫（Qdrant）** 的 **附加資料過濾（Payload Filter）**，不用寫複雜的 AI 代理（AI Agent）提示詞，就能把「吃素、不辣、過敏原、預算、想吃的口味」拆開來查菜單，並驗算總金額。

### 🎯 本範例功能

- ✅ **共用 `menu` 集合**：和 Qdrant 範例 3 同一份 40 道菜的菜單
- ✅ **抽取 6 個條件欄位**：素食、辣度、過敏原、預算、口味描述
- ✅ **資料庫層級過濾**：吃素時用 `metadata.素食 = "是"` 限定，杜絕推薦到葷食
- ✅ **推薦並驗算**：從 8 道候選菜挑 2～3 道搭配，總價不超過預算

---

## ⚙️ 使用前準備

1. **建立 `menu` 集合**：在 Qdrant 建立 `menu`（`size: 3072`、`distance: Cosine`），並 **建立 `metadata.素食` 的 `keyword` 附加資料索引（Payload Index）**。
2. **寫入菜單**：到 [Qdrant 範例 3：餐廳菜單智慧推薦](../../向量資料庫與RAG/06_餐廳菜單智慧推薦/README.md) 執行流程 A 的上傳表單，把 [`巷弄食堂菜單.csv`](../../向量資料庫與RAG/06_餐廳菜單智慧推薦/巷弄食堂菜單.csv) 寫入 `menu`。
3. **建立憑證**：[OpenRouter API](../../../openrouter/README.md)（`meta-llama/llama-3.3-70b-instruct:free`）與 [Google Gemini](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)（`models/gemini-embedding-001`）。
4. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Information_Extractor_RAG.json`](./Information_Extractor_RAG.json)，並為各節點選好憑證。
5. **測試**：按下 **Execute Workflow**，確認素食需求走 `True` 分支。

> ⚠️ 忘記建立索引時，Qdrant Cloud 的嚴格模式會出現 `Index required but not found`。

---

## 🚀 工作流程架構

![Qdrant 延伸 2：Information Extractor ＋ Qdrant 條件過濾菜單推薦](./images/Information_Extractor_RAG.svg)

> 💡 **為什麼要先抽取再檢索？** 直接拿整句「我吃素不吃辣，對花生過敏，天氣冷想喝熱湯，預算 250」去搜尋向量庫，常因為字太多而忽略「素食」限制。先把條件拆出來，用過濾器處理硬性條件、用口味描述做語意搜尋，結果會準確得多。

### 節點說明

#### 1. **Information Extractor**（抽取結構化條件）

| 欄位 | 型別 | 說明 |
| :--- | :--- | :--- |
| `is_vegetarian` | Boolean | 客人是否吃素 |
| `max_spice_level` | Number | 可接受辣度（`0`～`3`） |
| `allergens` | Array | 要排除的過敏原，例如 `["花生"]` |
| `budget` | Number | 總預算上限 |
| `search_query` | String | 只保留口味描述（例如 `"熱呼呼的素食湯品或主食"`），拿去做語意搜尋 |

#### 2. **IF 條件分流 ＋ Qdrant 過濾器**（Search Filter JSON）

- `is_vegetarian` 為 `true` ➔ **檢索素食菜單**：用 `Search Filter JSON` 限定 `metadata.素食 = "是"`
- `is_vegetarian` 為 `false` ➔ **檢索全部菜單**
- 兩個 Qdrant 節點共用同一個 `Embeddings Google Gemini`

#### 3. **整理候選菜單**（Code）＋ **Basic LLM Chain**

合併檢索到的 8 道候選菜，帶入過敏原與預算規則，請 OpenRouter 免費模型挑 2～3 道搭配並驗算總金額。

---

## 🧪 測試題庫

直接修改「模擬客人點餐需求」節點的 `customer_request` 驗證：

| 測試需求（`customer_request`） | 預期分流與推薦結果 |
| :--- | :--- |
| `你好，我吃素而且完全不吃辣，對花生過敏。今天天氣好冷想吃點熱呼呼的，預算 250 元以內幫我配一餐！` | 走 `True` 素食分支；推薦辣度 `0`、無花生的素食組合（如昆布蔬菜鍋、番茄蔬菜燉飯、炸豆腐），總價 ≤ `250` |
| `我無辣不歡，越辣越好！預算 400 元想吃重口味的。` | 走 `False` 分支；推薦辣度 `3` 的菜色（如麻辣鴨血豆腐鍋、川味紅油抄手） |
| `我們兩個人預算 350 元，對甲殼類過敏，想吃清淡不辣的家常菜。` | 走 `False` 分支；避開蝦、海鮮與辣味料理 |

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：客人完全不吃辣（`max_spice_level == 0`）時，過濾條件多加一條 `metadata.辣度 = "0"`。

```text
請幫我升級「Information_Extractor_RAG」工作流程：
1. 我已經在 Qdrant Console 對 menu 集合建立了 metadata.辣度 的 keyword Payload Index。
2. 在「檢索素食菜單」與「檢索全部菜單」的 Options ➔ Search Filter JSON，改為動態表達式：
   - 若 $json.output.max_spice_level === 0，在 must 陣列裡加入 {"key": "metadata.辣度", "match": {"value": "0"}} 條件，確保不吃辣的客人只會檢索到辣度為 0 的菜色。
3. 更新後保留原有的 Code 合併與推薦鏈連線，並幫我檢查 JSON 格式是否有效。
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Information_Extractor_RAG.json)
- [📄 巷弄食堂菜單（CSV）](../../向量資料庫與RAG/06_餐廳菜單智慧推薦/巷弄食堂菜單.csv)
- [📘 基礎版：Information Extractor](./README.md)
- [🍜 Qdrant 範例 3：餐廳菜單智慧推薦](../../向量資料庫與RAG/06_餐廳菜單智慧推薦/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [延伸 1 員工手冊檢索](../Basic_LLM_Chain/RAG整合版.md) | [🏠 基礎 AI 節點總覽](../README.md) | [延伸 3 情緒分流＋保固條文](../Sentiment_Analysis/RAG整合版.md) ➔ |
