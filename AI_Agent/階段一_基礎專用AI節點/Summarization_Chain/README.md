📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **範例 5／6 · 長文摘要**<br>
⬅️ **上一步**：[範例 4 意圖分類](../Text_Classifier/README.md)

---

# 基礎範例 5：長篇報告自動分塊摘要（Summarization Chain）

會議逐字稿、產業研究報告、合約或 PDF 文件常常長到超過語言模型一次能讀的上限（上下文視窗，Context Window）。**Summarization Chain** 會先把長文 **自動分塊（Chunking）**，分段閱讀後再合併成一份完整摘要，幾萬字的內容也能處理。

### 🎯 本範例功能

- ✅ **模擬長篇報告**：用一篇產業趨勢報告當作摘要素材
- ✅ **自動分塊**：每 1,000 字元切一塊，相鄰兩塊重疊 200 字元
- ✅ **分段濃縮再合併**：支援 Map-Reduce、Stuff、Refine 等摘要方式
- ✅ **結構化輸出**：產出核心結論、三大趨勢與行動建議

---

## ⚙️ 使用前準備

1. **建立模型憑證**：依照 [OpenRouter 設定指南](../../../openrouter/README.md) 或 [NVIDIA NIM 設定指南](../../../nvidia_nim/README.md) 建立憑證。
2. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Summarization_Chain.json`](./Summarization_Chain.json)。
3. **選擇憑證**：打開 `OpenAI Chat Model` 節點，選取自己的憑證。
4. **測試**：按下 **Execute Workflow**，點開最後的「整理與發布摘要成果」節點，查看核心結論、三大趨勢與行動建議。
5. **核對原文**：挑摘要中的一項發現，回到原報告確認內容沒有被改寫走樣。

---

## 🚀 工作流程架構

![基礎範例 5：Summarization Chain 流程圖](./images/workflow-diagram.svg)

### 節點說明（Summarization Chain 參數）

| 參數 | 本範例設定 | 說明 |
| :--- | :--- | :--- |
| **Data to Summarize** | `Use Node Input (JSON)` | 直接摘要上游節點傳來的文字欄位 |
| **Chunking Strategy** | `Simple (Define Below)` | 直接在面板設定切塊大小與重疊量 |
| **Characters Per Chunk** | `1000` | 每 1,000 字元切成一個片段（Chunk） |
| **Chunk Overlap** | `200` | 相鄰片段重疊 200 字元，避免句子被切斷 |
| **Model** | `OpenAI Chat Model` | 底部紅星插槽，必須連接語言模型 |

<details>
<summary>📂 <strong>Data to Summarize 與 Chunking Strategy 的其他選項</strong></summary>

| 選項 | 適用情境 |
| :--- | :--- |
| `Use Node Input (Binary)` | 摘要上游讀進來的 PDF、DOCX、TXT 等二進位檔案 |
| `Use Document Loader` | 在節點下方接文件載入器（Document Loader），從網頁、Notion 或雲端硬碟讀取長文 |
| `Advanced (Connect Splitter)` | 外接文字切分器，例如 `Recursive Character Text Splitter` |
| **Options ➔ Prompt** | 指定摘要格式，例如「1. 核心結論 2. 三大亮點 3. 行動建議」 |

</details>

> ⚠️ **為什麼一定要設定重疊（Overlap）？** 如果硬性每 1,000 字切一刀，一句重要的話可能剛好被切成兩半：前一塊少了後半句，後一塊少了主詞。設定 200 字元重疊後，第 2 塊的開頭會包含第 1 塊結尾的 200 字，段落脈絡就能保持完整。

```text
[------------- Chunk 1 (1000 字) -------------]
                               [==== 200 字重疊 ====]
                               [------------- Chunk 2 (1000 字) -------------]
```

---

## 🛠️ 常見問題排錯

| 錯誤訊息／狀況 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| `No input data` 或輸出空白 | 上游模擬文章節點還沒執行 | 按左側 **Execute previous nodes**，再按 **Execute step** |
| 摘要內容不是原文的重點 | 資料來源模式選錯 | 確認 **Data to Summarize** 為 `Use Node Input (JSON)` |
| 節點無法執行 | 底部 `Model *` 沒接語言模型 | 從節點底部拉線連接 `OpenAI Chat Model` |

---

## 📸 工作流程圖

![Summarization Chain 工作流程畫面](./images/Summarization_Chain.png)

---

## 🧠 學習重點

- **突破上下文視窗上限**：理解長文透過分塊處理的機制
- **重疊緩衝**：重疊字元如何保護跨段落的語意
- **結構化摘要**：用提示詞讓 AI 產出清楚的決策者摘要

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：摘要完成後自動推播到 Telegram／Slack 頻道。

```text
請幫我在目前的「Summarization Chain」工作流程後方擴充推播通知：
1. 接收 Summarization Chain 產出的摘要內容。
2. 串接一個 Telegram 節點（或 Slack 節點），向「營運主管戰情報告群」發送訊息：
   - 標題：📢【每日產業 AI 趨勢洞察摘要】
   - 內容：{{ $json.text }}
   - 附加發布時間：{{ $now.format('yyyy-MM-dd HH:mm') }}
請幫我建立推播節點並完成訊息排版連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Summarization_Chain.json)
- [🔑 OpenRouter 多模型聚合平台設定](../../../openrouter/README.md)
- [🔑 NVIDIA NIM 微服務模型設定](../../../nvidia_nim/README.md)
- [🔎 Qdrant 版練習：租屋契約主題摘要](../../向量資料庫與RAG/06_租屋契約主題摘要/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 4 意圖分類](../Text_Classifier/README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [範例 6 記憶體知識庫問答](../Question_and_Answer_Chain/README.md) ➔ |
