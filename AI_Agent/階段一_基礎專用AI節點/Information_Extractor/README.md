📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **範例 2／6 · 資料抽取**<br>
⬅️ **上一步**：[範例 1 基礎提示詞](../Basic_LLM_Chain/README.md)

---

# 基礎範例 2：把口語訂單整理成結構化資料（Information Extractor）

使用者傳來的資料常是雜亂的口語文字，例如 LINE 訊息、Email 詢價、客服留言或發票的光學文字辨識（OCR）結果。過去得寫難以維護的正規表達式（Regular Expression）硬抓文字；現在只要給 **Information Extractor** 一份 **JSON 結構規格（JSON Schema）**，AI 就會依指定型別把資訊抽出來，變成乾淨的 JSON 物件，方便後續寫入資料庫。

### 🎯 本範例功能

- ✅ **口語訂購留言**：一段混合姓名、電話、地址、統編與商品明細的中文訊息
- ✅ **強型別抽取**：字串、數字、陣列、物件依 Schema 自動轉換（「2 盒」➔ `2`）
- ✅ **巢狀陣列**：一次抽出多筆商品明細（品名、數量、單價）
- ✅ **必填檢查**：用 `required` 確保下游流程拿到完整欄位

---

## ⚙️ 使用前準備

1. **建立模型憑證**：依照 [OpenRouter 設定指南](../../../openrouter/README.md) 或 [NVIDIA NIM 設定指南](../../../nvidia_nim/README.md) 建立憑證。
2. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Information_Extractor.json`](./Information_Extractor.json)。
3. **選擇憑證**：打開 `OpenAI Chat Model` 節點，選取自己的憑證。
4. **測試**：按下 **Execute Workflow**，點開 `Information Extractor` 節點，確認右側輸出了姓名、電話、地址與商品明細陣列。

> 💡 建議把模型的 `temperature` 設為 `0` 或 `0.1`，數值與欄位抽取會更穩定一致。

---

## 🚀 工作流程架構

![基礎範例 2：Information Extractor 流程圖](./images/workflow-diagram.svg)

### 節點說明

#### 1. **模擬自然語言訂購留言**（Edit Fields / Set）

準備一段混合中文、數字、地址、商品明細與統編的口語訂購文字，欄位名稱為 `raw_message`。

#### 2. **Information Extractor**（資訊抽取核心）

- **Text**：傳入 `{{ $json.raw_message }}`
- **Schema**：定義要抽出的欄位

| 欄位 | 型別 | 說明 |
| :--- | :--- | :--- |
| `customer_name` | String | 顧客姓名 |
| `phone` | String | 聯絡電話 |
| `shipping_address` | String | 收件地址 |
| `tax_id` | String | 統一編號（沒有則為空） |
| `order_items` | Array | 商品明細，每筆含 `item_name`、`quantity`、`unit_price` |
| `total_amount` | Number | 訂單預估總金額 |

#### 3. **OpenAI Chat Model**（NVIDIA NIM / OpenRouter）

推薦 `meta/llama-3.3-70b-instruct`，或 OpenRouter 上的 `anthropic/claude-3.5-sonnet`。

---

## 📖 JSON 結構規格（JSON Schema）設計說明

在 Information Extractor 中設定的不是一般的資料 JSON，而是描述「資料長什麼樣子」的 **JSON Schema**。

<details>
<summary>📄 範例 Schema 完整結構</summary>

```json
{
  "type": "object",
  "properties": {
    "customer_name": { "type": "string", "description": "顧客姓名" },
    "phone": { "type": "string", "description": "聯絡電話" },
    "shipping_address": { "type": "string", "description": "收件地址" },
    "tax_id": { "type": "string", "description": "統一編號（若無則為空）" },
    "order_items": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "item_name": { "type": "string", "description": "商品名稱" },
          "quantity": { "type": "number", "description": "購買數量" },
          "unit_price": { "type": "number", "description": "單價" }
        },
        "required": ["item_name", "quantity"]
      }
    },
    "total_amount": { "type": "number", "description": "訂單預估總金額" }
  },
  "required": ["customer_name", "phone", "shipping_address", "order_items"]
}
```
</details>

| 關鍵字 | 作用 |
| :--- | :--- |
| `"type": "object"` | 最外層輸出必須是鍵值對物件 |
| `"properties"` | 列出物件底下的所有欄位與規格 |
| `"type": "string"`／`"number"`／`"array"`… | 強型別約束，例如「單價 600 元」會轉成 `600` |
| `"description"` | **給 LLM 的語意提示**，AI 依這段描述在文字中找資料 |
| `"items"` | 定義陣列中每一筆的子結構 |
| `"required"` | 必填欄位，確保下游拿到完整資料 |

> 💡 **為什麼不直接在提示詞寫「請輸出 JSON」？**

| 比較 | 提示詞要求「請輸出 JSON」 | 使用 JSON Schema（結構化輸出） |
| :--- | :--- | :--- |
| **型別** | 數字常變成字串 `"2"` 或夾帶中文單位 | 依指定型別輸出數值 `2` |
| **格式** | 容易夾帶 ` ```json ` 標籤或漏掉括號 | 輸出受結構約束，可直接解析 |
| **多筆清單** | 難以穩定抽出多筆商品 | 透過 `items` 一次抽出陣列 |

---

## 📸 工作流程圖

![Information Extractor 工作流程畫面](./images/Information_Extractor.png)

---

## 🧠 學習重點

- **強型別 Schema 設計**：定義字串、數字、布林、陣列、物件等資料型態
- **陣列與巢狀抽取**：從一段文字一次抽出多筆購買清單
- **零程式碼取代正規表達式**：讓 LLM 依語意抓資料，自動忽略無關內容

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：把抽出的商品明細逐筆寫入資料表。

```text
請幫我在目前的「Information Extractor」工作流程後方擴充：
1. 接收 Information Extractor 抽取出的 order_items 陣列。
2. 串接一個 Loop (Item Lists / Split Out) 節點將陣列拆解為單筆資料。
3. 串接 DataTable 節點（或 Google Sheets），將每一筆訂購項目的「顧客姓名」、「聯絡電話」、「商品名稱」、「數量」與「金額」自動寫入資料表。
請幫我建立相關節點並完成資料映射！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Information_Extractor.json)
- [🔎 Qdrant 版練習：點餐需求欄位抽取](../../向量資料庫與RAG/03_點餐需求欄位抽取/README.md)
- [🔑 OpenRouter 多模型聚合平台設定](../../../openrouter/README.md)
- [🔑 NVIDIA NIM 微服務模型設定](../../../nvidia_nim/README.md)
- [📚 JSON Schema 官方範例](https://json-schema.org/learn/miscellaneous-examples)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 1 基礎提示詞](../Basic_LLM_Chain/README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [範例 3 情緒分流](../Sentiment_Analysis/README.md) ➔ |
