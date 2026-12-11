📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **範例 4／6 · 意圖分類**<br>
⬅️ **上一步**：[範例 3 情緒分流](../Sentiment_Analysis/README.md)

---

# 基礎範例 4：依信件意圖自動派工到各部門（Text Classifier）

公司只有一個客服信箱，信件卻要分給業務、工程、財務不同部門處理。**Text Classifier** 節點讀懂信件想做什麼，再把資料送到對應部門的分支。

在節點裡定義幾個類別（Categories），右側就會 **自動長出幾個輸出端**，不用再另外接 Switch 節點。

### 🎯 本範例功能

- ✅ **模擬進線信件**：一封詢問 50 套企業授權與統編折扣的採購信
- ✅ **四種意圖類別**：業務商機、技術支援、帳務發票、一般諮詢
- ✅ **動態輸出端**：定義幾個類別就有幾個輸出端，直接拉線到各部門
- ✅ **可選多標籤與其他分支**：一封信同時符合多類，或完全不符合時都有處理方式

---

## ⚙️ 使用前準備

1. **建立模型憑證**：依照 [OpenRouter 設定指南](../../../openrouter/README.md) 或 [NVIDIA NIM 設定指南](../../../nvidia_nim/README.md) 建立憑證。
2. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Text_Classifier.json`](./Text_Classifier.json)。
3. **選擇憑證**：打開 `OpenAI Chat Model` 節點，選取自己的憑證。
4. **測試**：按下 **Execute Workflow**，確認採購信從 `sales_lead`（第 1 個輸出端）流出，並觸發「💼 業務商機分支」。

---

## 🚀 工作流程架構

![基礎範例 4：Text Classifier 流程圖](./images/workflow-diagram.svg)

> 💡 **為什麼不需要 Switch 節點？** 每個類別的 **Category（類別名稱）** 會直接成為一個輸出端的標籤。AI 比對語意後，資料會從對應的輸出端流出。

### 節點說明

#### 1. **模擬進線諮詢信件**（Edit Fields / Set）

包含 `inquiry_message`（信件內容）與 `sender_email`（寄件者）。

#### 2. **Text Classifier**（意圖分類核心）

- **Input Text**：切換為 **Expression** 模式，填入 `{{ $json.inquiry_message }}`
- **Categories**：

| 輸出端 | Category | Description（給 LLM 的判斷說明） |
| :---: | :--- | :--- |
| 1 | `sales_lead` | 企業採購、商務合作、大量授權、專屬報價洽詢 |
| 2 | `technical_support` | 系統報錯、無法登入、API 串接異常、功能故障 |
| 3 | `billing_issue` | 退款申請、信用卡扣款失敗、發票更換 |
| 4 | `general_inquiry` | 其他常見問題、營業時間、門市地點 |

> 💡 **Description 是分類準確度的關鍵**：描述越具體、關鍵字越完整，AI 越不會分錯。

#### 3. **OpenAI Chat Model**（NVIDIA NIM / OpenRouter）

`temperature` 設為 `0`，讓分類結果穩定。

#### 4. **四種業務處置分支**

| 分支 | 處理方式 |
| :--- | :--- |
| 💼 業務商機（`sales_lead`） | 通知業務並建立客戶關係管理（CRM）商機 |
| 🔧 技術支援（`technical_support`） | 指派值班工程師並開立 Jira 工單 |
| 💳 帳務發票（`billing_issue`） | 轉給財務團隊處理開票與退款 |
| 💬 一般諮詢（`general_inquiry`） | 自動寄出常見問題手冊 |

<details>
<summary>⚙️ <strong>Options 進階選項（Add Option）</strong></summary>

| 選項 | 說明 |
| :--- | :--- |
| **Allow Multiple Classes To Be True** | 多標籤分類。預設關閉；開啟後，一封信同時提到「系統錯誤」與「要求退款」會從多個輸出端流出 |
| **Fallback / Other Branch** | 開啟後，完全不符合任何類別的資料會從額外的 `Other` 輸出端流出，避免資料遺失 |

</details>

---

## 🛠️ 常見問題排錯

| 錯誤訊息／狀況 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| `Parameter "Category" is required.` | 某個類別的 **Category** 欄位空白 | 為每個類別填入英文名稱，例如 `sales_lead` |
| `Input Text is required` | 沒有帶入待分類文字 | 按 **Execute previous nodes** 載入資料，再以 **Expression** 填入 `={{ $json.inquiry_message }}` |
| 只有第一類資料流進下游 | 在後面接了 Switch，只拉了一條線 | 移除 Switch，從 Text Classifier 的每個輸出端各自拉線到處理節點 |

---

## 📸 工作流程圖

![Text Classifier 工作流程畫面](./images/Text_Classifier.png)

---

## 🧠 學習重點

- **動態多路路由**：n8n AI 節點依類別數量自動產生輸出端
- **意圖分類提示技巧**：用 Description 清楚劃分類別邊界
- **跨部門自動派工**：單一收件匣自動分給業務、工程、財務

> **情緒和意圖怎麼分？** 情緒問的是「客人滿不滿意？」，意圖問的是「客人想請哪個部門處理什麼事？」同一封信可能帶著負面情緒，意圖卻是詢問帳務。

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：在業務分支自動抽取聯絡資訊並推播通知。

```text
請幫我在目前的「Text Classifier」工作流程中擴充業務分支：
1. 當 Text Classifier 走入 sales_lead（第 1 個輸出端）時：
   - 串接一個 Information Extractor 節點，依 JSON Schema 抽取信件中的「公司名稱」、「預計採購數量」與「聯絡人信箱」。
   - 串接 Telegram（或 Slack）節點，向業務群組發送通知：「🔥【高價值商機通知】公司：{{ $json.company_name }}，數量：{{ $json.quantity }} 套，請業務同仁儘速跟進！」。
2. 當走入 technical_support（第 2 個輸出端）時：
   - 串接 HTTP Request 節點自動建立 Jira 工單。
請幫我配置好該分支的節點與連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Text_Classifier.json)
- [🔑 OpenRouter 多模型聚合平台設定](../../../openrouter/README.md)
- [🔑 NVIDIA NIM 微服務模型設定](../../../nvidia_nim/README.md)
- [🔎 Qdrant 版練習：家電客服意圖分類](../../向量資料庫與RAG/05_家電客服意圖分類/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 3 情緒分流](../Sentiment_Analysis/README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [範例 5 長文摘要](../Summarization_Chain/README.md) ➔ |
