📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **範例 1／6 · 基礎提示詞**<br>
⬅️ **上一步**：[01 基礎 AI 節點](../README.md)

---

# 基礎範例 1：翻譯顧客留言並擬定回覆（Basic LLM Chain）

**Basic LLM Chain** 是進入 n8n AI 世界最單純、最穩定的起點。本範例模擬一則海外顧客的英文留言，讓語言模型一次完成「翻譯、歸納需求、擬回覆草稿」三件事。

和會自己決定要不要呼叫工具的 **AI 代理（AI Agent）** 不同，Basic LLM Chain 是固定的 **單向處理鏈**：接收輸入資料 ➔ 組合提示詞（Prompt） ➔ 呼叫 **大型語言模型（LLM）** ➔ 輸出結果。適合翻譯、潤飾、摘要這類規則固定的文字工作。

### 🎯 本範例功能

- ✅ **模擬顧客留言**：用 Edit Fields 節點準備一則英文留言，免串接外部服務
- ✅ **動態提示詞**：在提示詞中用表達式（Expression）帶入 `$json.欄位名稱`
- ✅ **一次產出三種結果**：繁體中文翻譯、20 字內需求歸納、客服回覆草稿
- ✅ **相容 OpenAI 介面的模型**：可切換 NVIDIA NIM 或 OpenRouter 憑證

---

## ⚙️ 使用前準備

1. **建立模型憑證**：依照 [OpenRouter 設定指南](../../../openrouter/README.md) 或 [NVIDIA NIM 設定指南](../../../nvidia_nim/README.md) 建立憑證。
2. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Basic_LLM_Chain.json`](./Basic_LLM_Chain.json)。
3. **選擇憑證**：打開 `OpenAI Chat Model` 節點，選取自己的 NVIDIA NIM 或 OpenRouter 憑證。
4. **測試**：按下 **Execute Workflow**，再點開 `Basic LLM Chain` 節點查看輸出的翻譯與回覆草稿。

> 🔄 想換一則留言？直接修改「模擬客戶留言」節點的 `customer_feedback`，再執行一次。

---

## 🚀 工作流程架構

![基礎範例 1：Basic LLM Chain 流程圖](./images/workflow-diagram.svg)

### 節點說明

#### 1. **執行工作流**（Manual Trigger）

手動按下 **Execute Workflow** 啟動，適合開發測試與單次除錯。

#### 2. **模擬客戶留言**（Edit Fields / Set）

模擬收到海外顧客的英文留言：

| 欄位 | 範例值 | 說明 |
| :--- | :--- | :--- |
| `customer_name` | `Sarah Jenkins` | 顧客姓名 |
| `customer_feedback` | （英文留言） | 詢問客製化訂製與海外運送限制 |

#### 3. **Basic LLM Chain**（核心提示詞鏈）

接收上游資料，用表達式把欄位帶入提示詞，再交給語言模型：

```text
請閱讀以下來自顧客 {{ $json.customer_name }} 的留言：
"{{ $json.customer_feedback }}"

請輸出：
1. 繁體中文翻譯
2. 核心需求歸納（20 字以內）
3. 建議客服回覆草稿（繁體中文，親切專業語氣）
```

#### 4. **OpenAI Chat Model**（NVIDIA NIM / OpenRouter）

提供文字理解與生成能力，範例使用 `meta/llama-3.3-70b-instruct`。

> 💡 畫布上的 **Sticky Note（便利貼）** 只是教學說明，不會影響執行結果。

---

## 📸 工作流程圖

![Basic LLM Chain 工作流程畫面](./images/Basic_LLM_Chain.png)

---

## 🧠 學習重點

- **提示詞鏈（Chain）觀念**：分清楚單向呼叫 LLM 與 AI 代理循環推理的差異
- **動態提示詞**：在提示詞中注入 `$json.欄位名稱`，讓同一個流程處理不同資料
- **OpenAI 相容介面**：透過基礎網址（Base URL）連接 NVIDIA NIM 與 OpenRouter

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：讓流程依指定語言自動翻譯，並產生符合當地文化的問候語。

```text
請幫我在目前的「Basic LLM Chain」工作流程中進行擴充：
1. 在模擬輸入中增加一個 target_language 欄位（例如："日文"、"英文"、"德文"）。
2. 更新 Basic LLM Chain 的 Prompt，使其能根據 {{ $json.target_language }} 動態將內容翻譯為指定的目標語言。
3. 同時要求輸出一句適合該語言文化的商務開場問候語。
請幫我調整提示詞表達式！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Basic_LLM_Chain.json)
- [🔎 Qdrant 版練習：外籍同仁手冊翻譯問答](../../向量資料庫與RAG/02_外籍同仁手冊翻譯問答/README.md)
- [🔑 OpenRouter 多模型聚合平台設定](../../../openrouter/README.md)
- [🔑 NVIDIA NIM 微服務模型設定](../../../nvidia_nim/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [01 基礎 AI 節點](../README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [範例 2 資料抽取](../Information_Extractor/README.md) ➔ |
