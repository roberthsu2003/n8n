📍 **學習進度**：[🏠 階段一總覽](../README.md) ➔ [基礎範例 2（結構化抽取）](./README.md) ➔ **整合 Qdrant RAG 版** ➔ [範例 3（RAG 版）](../Sentiment_Analysis/RAG整合版.md)

---

# 📄 範例 2（整合 Qdrant RAG 版）：Information Extractor ＋ Qdrant 過濾檢索菜單

在 [基礎版 Information Extractor](./README.md) 中，我們學會把口語訂單抽成結構化的 JSON 物件。真實商業流程裡，抽完欄位後的下一步通常是**拿這些條件去資料庫精確過濾再做語意檢索**！

本範例結合 **Information Extractor** 與 **向量資料庫（Qdrant）** 的 **附加資料過濾（Payload Filter）**，讓系統在不用寫複雜 **AI 代理（AI Agent）** 提示詞的情況下，就能精準把「吃素、不辣、過敏原、預算與想吃的口味」拆解開來查詢菜單並計算總金額。

![範例 2（RAG 整合版）：Information Extractor ＋ Qdrant 條件過濾菜單推薦](./images/Information_Extractor_RAG.svg)

---

## 📦 一、前置資料與共用知識庫準備

本工作流共用 **`menu`** 集合（與進階實戰的「餐廳菜單智慧推薦」同一份菜單資料）：

1. 在 Qdrant 建立 `menu` 集合（`size: 3072`、`distance: "Cosine"`），並**務必建立 `metadata.素食` 的 `keyword` 附加資料索引（Payload Index）**（若忘記建索引，Qdrant Cloud 嚴格模式會報錯 `Index required but not found`）。
2. 前往 [**範例 06：餐廳菜單智慧推薦**](../../向量資料庫與RAG/06_餐廳菜單智慧推薦/README.md)，執行流程 A 的上傳表單，將 [`巷弄食堂菜單.csv`](../../向量資料庫與RAG/06_餐廳菜單智慧推薦/巷弄食堂菜單.csv)（40 道菜）寫入 `menu` 集合。
3. 設定 **OpenRouter API**（`meta-llama/llama-3.3-70b-instruct:free`）與 **Google Gemini**（`models/gemini-embedding-001`）憑證。

---

## 📥 二、下載工作流程

- 🚀 [**下載整合版工作流：Information_Extractor_RAG.json**](./Information_Extractor_RAG.json)

---

## 🧩 三、為什麼「結構化抽取 ＋ 過濾檢索」這麼強？

直接拿整句「*我吃素不吃辣，對花生過敏，天氣冷想喝熱湯，預算 250*」去搜尋向量庫，常常會因為字太多而漏掉「素食」限制。透過本流程的三段設計即可徹底解決：

1. **Information Extractor（抽取結構化條件）**：
   將口語需求轉換為 6 個強型別欄位：
   - `is_vegetarian`（Boolean）：客人是否吃素
   - `max_spice_level`（Number）：可接受辣度（`0`～`3`）
   - `allergens`（Array）：需排除的過敏原（如 `["花生"]`）
   - `budget`（Number）：總預算上限
   - `search_query`（String）：萃取出純粹的口味描述（例如 `"熱呼呼的素食湯品或主食"`）拿去做語意搜尋，大幅提高向量命中率！
2. **IF 條件分流 ＋ Qdrant 過濾器（Search Filter JSON）**：
   - 當 `is_vegetarian` 為 `true` 時，走入 **檢索素食菜單** 節點，透過 `Search Filter JSON` 強制限定 `metadata.素食 = "是"`，從資料庫層級杜絕推薦到葷食。
   - 兩顆 Qdrant 節點共用同一顆 `Embeddings Google Gemini`。
3. **整理候選菜單 (Code) ＋ Basic LLM Chain**：
   - 合併檢索到的 8 道候選菜色並帶入過敏原與預算規則，請 OpenRouter 免費模型幫忙挑選 2～3 道搭配並驗算總金額。

---

## 🧪 四、測試題庫（可直接修改「模擬客人點餐需求」驗證）

| 測試需求（`customer_request`） | 預期分流與推薦結果 |
| :--- | :--- |
| `你好，我吃素而且完全不吃辣，對花生過敏。今天天氣好冷想吃點熱呼呼的，預算 250 元以內幫我配一餐！` | 走 `True` 素食過濾分支；推薦辣度 `0` 且無花生的素食組合（如昆布蔬菜鍋、番茄蔬菜燉飯／炸豆腐等），總價 ≤ `250` |
| `我無辣不歡，越辣越好！預算 400 元想吃重口味的。` | 走 `False` 全部菜單分支；推薦辣度 `3` 菜色（如麻辣鴨血豆腐鍋、川味紅油抄手等） |
| `我們兩個人預算 350 元，對甲殼類過敏，想吃清淡不辣的家常菜。` | 走 `False` 分支；自動避開蝦／海鮮菜色與辣味料理 |

---

## 🤖 五、AI 賦能延伸實作（附提詞）

<details>
<summary>👉 點擊展開可直接複製給 AI 助理的提詞</summary>

> 💡 **任務目標**：擴充條件分流，當客人「完全不吃辣（`max_spice_level == 0`）」時，在過濾條件多加一條 `metadata.辣度 = "0"`。

```text
請幫我升級「Information_Extractor_RAG」工作流程：
1. 我已經在 Qdrant Console 對 menu 集合建立了 metadata.辣度 的 keyword Payload Index。
2. 在「檢索素食菜單」與「檢索全部菜單」的 Options ➔ Search Filter JSON，改為動態表達式：
   - 若 $json.output.max_spice_level === 0，在 must 陣列裡加入 {"key": "metadata.辣度", "match": {"value": "0"}} 條件，確保不吃辣的客人只會檢索到辣度為 0 的菜色。
3. 更新後保留原有的 Code 合併與推薦鏈連線，並幫我檢查 JSON 格式是否有效。
```
</details>

---

| ⬅️ 上一頁 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [📄 範例 2 基礎版（結構化抽取）](./README.md) | [🟢 階段一總覽](../README.md) | [📄 範例 3（RAG 版）：Sentiment Analysis ＋ 客訴查條款](../Sentiment_Analysis/RAG整合版.md) |
