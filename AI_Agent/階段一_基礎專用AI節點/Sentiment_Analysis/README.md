📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **範例 3／6 · 情緒分流**<br>
⬅️ **上一步**：[範例 2 資料抽取](../Information_Extractor/README.md)

---

# 基礎範例 3：依顧客情緒自動分流客訴（Sentiment Analysis）

客服最怕的是負面留言沒人看見，等到在網路上爆開才處理。**Sentiment Analysis** 節點用語言模型判讀留言的情緒，再 **直接把資料送到對應的分支**：正面、中立、負面各走各的路。

它本身就是一個 **語意路由器（Semantic Router）**，不用另外接 IF 節點判斷 `sentiment` 的值。

### 🎯 本範例功能

- ✅ **模擬客訴留言**：一則訂單延誤、客服失聯的強烈不滿留言
- ✅ **原生三路輸出**：Positive／Neutral／Negative 三個輸出端，自動分流
- ✅ **附帶信心分數**：輸出自動加上 `sentiment` 與 `confidence_score`（0～1）
- ✅ **三種處置分支**：好評送禮券、中立存檔、負面即時通報主管

---

## ⚙️ 使用前準備

1. **建立模型憑證**：依照 [OpenRouter 設定指南](../../../openrouter/README.md) 或 [NVIDIA NIM 設定指南](../../../nvidia_nim/README.md) 建立憑證。
2. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Sentiment_Analysis.json`](./Sentiment_Analysis.json)。
3. **選擇憑證**：打開 `OpenAI Chat Model` 節點，選取自己的憑證。
4. **測試**：按下 **Execute Workflow**，確認資料從 `Negative`（第 3 個輸出端）流出，並觸發「🚨 發送緊急主管客訴警報」。
5. **換一則留言**：把 `review_text` 改成稱讚的內容再執行一次，比對亮起的路徑。

---

## 🚀 工作流程架構

![基礎範例 3：Sentiment Analysis 流程圖](./images/workflow-diagram.svg)

> 💡 **為什麼不需要 IF 節點？** Sentiment Analysis 原生就有 3 個輸出端：🟢 `Positive`（第 1 個）、⚪ `Neutral`（第 2 個）、🔴 `Negative`（第 3 個）。AI 判讀後會自動把資料送往對應的輸出端，下游直接拉線即可。

### 節點說明

#### 1. **模擬顧客評論與客訴**（Edit Fields / Set）

| 欄位 | 說明 |
| :--- | :--- |
| `customer_name` | 顧客姓名 |
| `order_id` | 訂單編號 |
| `review_text` | 評論原文（訂單延誤、客服失聯的不滿留言） |

#### 2. **Sentiment Analysis**（情緒分析與語意路由）

- **Text to Analyze**：切換為 **Expression** 模式，填入 `{{ $json.review_text }}`（必填）
- **Model**：節點底部紅星的 `Model *` 插槽必須連接語言模型
- **輸出**：自動附加 `sentiment`（情緒類別）與 `confidence_score`（信心分數）

#### 3. **OpenAI Chat Model**（NVIDIA NIM / OpenRouter）

建議 `temperature` 設為 `0`，讓情緒判定結果穩定一致。

#### 4. **三種處置分支**

| 輸出端 | 分支 | 處理方式 |
| :--- | :--- | :--- |
| 🟢 `Positive` | 💖 好評感謝 | 產生感謝詞並發送回購禮券 |
| ⚪ `Neutral` | 📝 常規日誌 | 寫入紀錄，供日後客服參考 |
| 🔴 `Negative` | 🚨 緊急警報 | 帶出訂單編號、姓名、原文與信心分數，通報主管介入 |

<details>
<summary>⚙️ <strong>Options 進階選項（Add Option）</strong></summary>

| 選項 | 說明 |
| :--- | :--- |
| **Sentiment Property** | 自訂情緒欄位名稱（預設 `sentiment`） |
| **Score Property** | 自訂信心分數欄位名稱（預設 `confidence_score`） |
| **Custom Sentiments** | 自訂情緒類別與輸出端，例如增加 `Toxic`、`Urgent` |

</details>

---

## 🛠️ 常見問題排錯

| 錯誤訊息／狀況 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| `Parameter "Text to Analyze" is required.` | 待分析文字欄位是空的 | 先按左側 **Execute previous nodes** 載入資料，再切換為 **Expression** 填入 `={{ $json.review_text }}`（或從左側拖曳 `review_text`） |
| 節點無法執行、顯示紅色警示 | 底部 `Model *` 沒接語言模型 | 從節點底部拉線連接 `OpenAI Chat Model` |
| 只有一個分支有資料 | 這是正常行為 | 每筆資料只會從判定結果對應的輸出端流出 |

---

## 📸 工作流程圖

![Sentiment Analysis 工作流程畫面](./images/Sentiment_Analysis.png)

---

## 🧠 學習重點

- **AI 語意路由**：用多個輸出端（Output Ports）分流，取代繁瑣的 IF 條件串接
- **即時客訴攔截**：負面留言第一時間走 Negative 分支，立即通報
- **顧客分群經營**：正面好評即時觸發獎勵，提升回購率

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：在三個分支後方串接 Telegram 警報與 Google Sheets 紀錄。

```text
請幫我擴充目前的「Sentiment Analysis」情緒分流工作流程：
1. 當 Sentiment Analysis 判定為 Negative（第 3 個輸出端）時：
   - 串接 Telegram 節點（或 Slack 節點），向「客服主管群組」發送緊急告警，內容包含：訂單編號、顧客姓名、評論原文與情緒信心分數。
2. 當判定為 Positive（第 1 個輸出端）時：
   - 串接 Google Sheets 節點（Append row），將顧客姓名、好評內容與日期自動寫入「優良顧客感謝清單」。
3. 當判定為 Neutral（第 2 個輸出端）時：
   - 串接 Google Sheets 節點記錄至「常規意見反應表」。
請幫我建立所有目標節點並完成三路連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Sentiment_Analysis.json)
- [🔑 OpenRouter 多模型聚合平台設定](../../../openrouter/README.md)
- [🔑 NVIDIA NIM 微服務模型設定](../../../nvidia_nim/README.md)
- [🔎 Qdrant 版練習：顧客留言情緒分流](../../向量資料庫與RAG/04_顧客留言情緒分流/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 2 資料抽取](../Information_Extractor/README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [範例 4 意圖分類](../Text_Classifier/README.md) ➔ |
