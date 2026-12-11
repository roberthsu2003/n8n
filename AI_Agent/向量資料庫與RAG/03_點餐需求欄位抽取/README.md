📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [02 向量資料庫實作](../README.md) › **範例 3／6 · 欄位抽取：點餐需求**<br>
⬅️ **上一步**：[範例 2 外籍同仁手冊翻譯問答](../02_外籍同仁手冊翻譯問答/README.md)

---

# Qdrant 範例 3：從一句話抽出點餐條件再推薦菜色（Information Extractor）

客人點餐時常一口氣說完：「我吃素、不吃辣、對花生過敏，天氣好冷想吃熱的，預算 250。」直接拿整句去搜尋菜單，常常會漏掉「素食」這種硬性條件。

本範例先用 **資訊擷取器（Information Extractor）** 把這句話拆成 6 個欄位，再分工處理：硬性條件交給 **附加資料過濾（Payload Filter）**，口味描述交給 **語意搜尋（Semantic Search）**，最後由語言模型挑菜並計算總價。

### 🎯 本範例功能

- ✅ **抽取 6 個欄位**：是否吃素、素食種類、最高辣度、過敏原、預算、口味描述
- ✅ **依欄位決定查詢方式**：吃素時只搜尋 `metadata.素食 = 是` 的菜
- ✅ **條件與推薦分開**：先抽條件，再依條件挑菜，每一步都能在執行紀錄核對
- ✅ **自動驗算總價**：推薦 1～3 道菜，總價不超過預算

---

## ⚙️ 使用前準備

1. **設定憑證**：在 n8n 建立 [Qdrant 憑證](../Qdrant設定/03_n8n連線與憑證設定.md) 與 [Google Gemini 憑證](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。
2. **建立 `menu` 集合與附加資料索引（Payload Index，必做）**：在 Qdrant Cloud Cluster 頁面右側點 **Manage Collections** ➔ 左側 **Console**（或本機 Dashboard 的 **Console**）執行：

   ```http
   PUT collections/menu
   {
     "vectors": {
       "size": 3072,
       "distance": "Cosine"
     }
   }

   PUT collections/menu/index
   {
     "field_name": "metadata.素食",
     "field_schema": "keyword"
   }
   ```

   > ⚠️ **Qdrant Cloud 預設啟用嚴格模式（Strict Mode）**：沒有建立 `metadata.素食` 索引時，素食查詢會出現 `Index required but not found`。

3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`點餐需求欄位抽取.json`](./點餐需求欄位抽取.json)，並為各節點選好憑證。
4. **菜單上架**：點兩下「上傳菜單 CSV」➔ **Test step**，上傳 [`巷弄食堂菜單.csv`](./巷弄食堂菜單.csv)。到 Qdrant 的 **Collections** ➔ `menu`，應該看到 **40 筆** 資料點（Point）。
5. **開始點餐**：按 **Open chat**，用下方測試題庫點餐。

---

## 📄 菜單資料

[`巷弄食堂菜單.csv`](./巷弄食堂菜單.csv)：40 道菜，每道菜存成一筆向量，並把下列欄位寫進中繼資料（Metadata）：

| 欄位 | 範例 | 說明 |
| :--- | :--- | :--- |
| `菜名`、`類別`、`價格` | 招牌滷肉飯、主食、60 | 類別有主食、鍋物、小菜、湯品、飲料、甜點 |
| `辣度` | 0 | 0 不辣、1 微辣、2 小辣、3 大辣 |
| `素食` | 是 | 全素與蛋奶素都填「是」，介紹欄會註明是哪一種 |
| `過敏原` | 大豆、芝麻 | 沒有則填「無」 |

---

## 🚀 工作流程架構

![流程 A 上架菜單；流程 B 先抽取點餐條件，再依條件過濾、檢索與推薦](./images/workflow.svg)

### 節點說明

**🅰️ 流程 A：菜單上架**

| 節點 | 設定重點 |
| :--- | :--- |
| **上傳菜單 CSV**（Form Trigger） | 一個檔案欄位，接受 `.csv` |
| **解析 CSV**（Extract from File） | Operation 選 `Extract From CSV`，每一列變成一個項目（Item） |
| **每道菜一筆文件**（Default Data Loader） | Mode 選 `Load Specific Data`，用運算式組出菜色描述，並把欄位寫進 Metadata |
| **寫入 Qdrant（menu）** | Collection Config 設 `size: 3072`、`distance: Cosine` |

**🅱️ 流程 B：點餐推薦**

#### 1. **Information Extractor（抽取點餐條件）**

`Schema Type` 選 `Define using JSON Schema`，定義 6 個欄位：

| 欄位 | 型別 | 說明 |
| :--- | :--- | :--- |
| `is_vegetarian` | Boolean | 是否吃素（全素或蛋奶素都算） |
| `vegetarian_type` | String | `全素`、`蛋奶素` 或 `無` |
| `max_spice_level` | Number | 可接受的最高辣度，沒提到填 `3` |
| `allergens` | Array | 不能吃的食材，例如 `["花生"]` |
| `budget` | Number | 整餐預算，沒提到填 `500` |
| `search_query` | String | 只留口味描述，例如 `熱呼呼的湯品或燉飯` |

> 💡 **為什麼要另外抽出 `search_query`？** 「花生過敏」「預算 250」這些字對語意搜尋沒有幫助，反而會干擾結果。只拿口味描述去搜尋，找回的菜色更貼近客人想吃的東西。

#### 2. **是否吃素？**（IF）

判斷 `{{ $json.output.is_vegetarian }}`：

- `true` ➔ **檢索素食菜色**：Options ➔ Search Filter 限定 `metadata.素食` 等於 `是`
- `false` ➔ **檢索全部菜色**：不加過濾

兩個 Qdrant 節點的 `Prompt` 都填 `{{ $json.output.search_query }}`，`Limit` 設 `8`。

#### 3. **整理候選菜色**（Code）

把 8 道候選菜合併成一筆，並把抽取出的條件整理成 `max_spice_level`、`allergens`、`budget` 等欄位，方便下一步放進提示詞。

#### 4. **推薦菜色並計算總價**（Basic LLM Chain）

提示詞列出抽取的條件與候選菜色，要求排除太辣或含過敏原的菜；全素時再排除蛋奶素，最後列出總價算式。回答第一行會寫出「我理解的點餐條件」，方便核對抽取結果。

> 💡 辣度、過敏原、全素這些條件交給語言模型處理，是因為它們要讀「介紹」或「過敏原」文字才能判斷。只有「素食 = 是」這種明確的欄位值，才適合交給 Qdrant 過濾。

---

## 🧪 測試題庫

| 點餐需求 | 預期抽取結果 | 預期推薦重點 |
| :--- | :--- | :--- |
| `我吃素，完全不吃辣，對花生過敏，天氣好冷想吃熱的，預算 250` | 吃素、辣度 0、`["花生"]`、預算 250 | 例如昆布蔬菜鍋（250），或番茄蔬菜燉飯＋玉米濃湯（250）；不會出現花生湯圓 |
| `想吃辣一點的下飯菜，預算 300，我對大豆過敏` | 不吃素、辣度 3、`["大豆"]`、預算 300 | 例如泰式打拋豬飯＋涼拌小黃瓜；排除麻婆豆腐飯、紅油抄手（含大豆） |
| `我吃全素，想吃甜點，預算 100` | 吃素、全素、預算 100 | 從手工豆花、黑糖粉粿等全素甜點挑選；排除焦糖烤布丁、芒果冰（蛋奶素） |
| `兩個大人一個小孩，小孩不能吃辣，預算 600，想吃鍋物` | 不吃素、辣度 0、預算 600 | 以不辣的鍋物為主，例如酸菜白肉鍋、昆布蔬菜鍋，搭配地瓜球 |

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./點餐需求欄位抽取.json)
- [📄 巷弄食堂菜單（CSV）](./巷弄食堂菜單.csv)
- [🧩 基礎範例 2：把口語訂單整理成結構化資料（Information Extractor）](../../階段一_基礎專用AI節點/Information_Extractor/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 2 外籍同仁手冊翻譯問答](../02_外籍同仁手冊翻譯問答/README.md) | [🏠 向量資料庫實作總覽](../README.md) | [範例 4 顧客留言情緒分流](../04_顧客留言情緒分流/README.md) ➔ |
