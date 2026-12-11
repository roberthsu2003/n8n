📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **選做 2／2 · Google Drive 規章同步**<br>
⬅️ **上一步**：[選做 1 LINE 智慧客服](../Question_and_Answer_Chain_應用1/README.md)

---

# 選做 2：Google 雲端硬碟規章同步與 LINE 防重複回覆

選做 1 已經讓 LINE 接上信用卡問答，但實際上線還會遇到兩個問題：規章一改版就得請工程師進 n8n 貼上幾萬字的新內容；AI 回答要花幾秒，LINE 等不到回應就會重送訊息，機器人連回兩三次同樣的答案。

本範例把規章改放到 **Google 雲端硬碟（Google Drive）**，由 n8n 自動搜尋、下載並重建知識庫；LINE 端則加上 **Respond to Webhook**，收到訊息就先回應 LINE，再慢慢產生答案。

### 🎯 本範例功能

- ✅ **規章雲端維護**：行政或法務人員只要更新雲端硬碟上的 `信用卡權益說明.txt`
- ✅ **自動同步三步驟**：搜尋檔案 ➔ 下載檔案 ➔ 擷取文字，再切片寫入向量庫
- ✅ **雙軌回應**：一路立刻回傳 `{"status": "ok"}` 給 LINE，另一路進行檢索與回答
- ✅ **杜絕重複回覆**：LINE 不會因為等太久而重送同一則訊息

| 問題 | 選做 1 的做法 | 選做 2 的解法 |
| :--- | :--- | :--- |
| 規章改版 | 工程師手動貼上新內容 | 更新雲端硬碟檔案，重新執行寫入端 |
| LINE 重送訊息 | AI 回答完才回應 LINE，可能逾時 | 收到訊息立即回應 200 OK，答案另外回覆 |

---

## ⚙️ 使用前準備

1. **完成選做 1**：先完成 [LINE 智慧客服](../Question_and_Answer_Chain_應用1/README.md) 的 LINE Channel、Header Auth 憑證與 Webhook 設定。
2. **準備雲端硬碟資料夾**：
   - 在 Google Cloud Console 啟用 **Google Drive API**，建立 OAuth 2.0 用戶端 ID（或使用 n8n 內建的 Google OAuth 連結）。
   - 在雲端硬碟建立專用資料夾（例如 `企業規章知識庫`），上傳 [`信用卡權益說明.txt`](./信用卡權益說明.txt)。
   - 複製資料夾網址最後一段英數字，這就是 Folder ID。
3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`回應line_bot4.json`](./回應line_bot4.json)。
4. **設定 Google Drive 節點**：打開「Google Drive 搜尋檔案」節點，選擇雲端硬碟憑證，以 ID 模式把 Folder ID 貼到 `Folder` 欄位，按 **Test step** 確認能找到檔案。
5. **建立知識庫**：按「**When clicking ‘Execute workflow’**」，觀察搜尋 ➔ 下載 ➔ 擷取文字 ➔ 切片 ➔ 寫入是否都成功。
6. **正式啟用**：工作流切換為 **Active**，在 LINE 聊天室傳送下方測試題。

> 🔄 規章更新或 n8n 重新啟動後，再執行一次寫入端即可。

---

## 🚀 工作流程架構

本流程由 **雲端同步路線（寫入端）** 與 **LINE 雙軌路線（查詢端）** 組成：

![選做應用 2：Google Drive 規章同步與 LINE 高可用客服流程圖](./images/workflow-diagram.svg)

### 節點說明

**🅰️ 雲端同步與向量寫入端**

| 節點名稱 | 節點類型 | 關鍵參數 | 功能 |
| :--- | :--- | :--- | :--- |
| **When clicking ‘Execute workflow’** | `manualTrigger` | 預設 | 手動執行雲端同步與向量庫重建 |
| **Google Drive 搜尋檔案** | `googleDrive` | `resource = fileFolder`、`queryString = 信用卡權益說明`、`folderId`、`limit = 1` | 在指定資料夾搜尋規章檔案 |
| **Google Drive 下載檔案** | `googleDrive` | `operation = download`、`fileId = ={{ $json.id }}`、Binary Property `data` | 下載檔案為二進位資料 |
| **Extract from File** | `extractFromFile` | `operation = text` | 把二進位檔轉成純文字 |
| **Set 整理欄位** | `set` | `policy_text = ={{ $json.data }}` | 統一欄位名稱，供資料載入器讀取 |
| **Simple Vector Store** | `vectorStoreInMemory` | `mode = insert`、`memoryKey = vector_store_key`、`clearStore = true` | 清空後寫入記憶體向量庫 |
| **Default Data Loader** | `documentDefaultDataLoader` | `jsonMode = expressionData`、`jsonData = ={{ $json.policy_text }}` | 轉成文件（Document）物件 |
| **Recursive Character Text Splitter** | `textSplitterRecursiveCharacterTextSplitter` | `chunkSize = 600`、`chunkOverlap = 200` | 依語意遞迴切片 |
| **Embeddings Google Gemini** | `embeddingsGoogleGemini` | `modelName = models/gemini-embedding-001` | 產生 3072 維語意向量 |

**🅱️ LINE 雙軌查詢端**

| 節點名稱 | 節點類型 | 關鍵參數 | 功能 |
| :--- | :--- | :--- | :--- |
| **Webhook** | `webhook` | `httpMethod = POST`、`path = tvdi_line_bot`、`responseMode = responseNode` | 接收 LINE 訊息事件 |
| **Respond to Webhook** | `respondToWebhook` | `respondWith = JSON`、`responseBody = {"status": "ok"}` | ⚡ 立即回覆 200 OK，避免 LINE 重送 |
| **Question and Answer Chain** | `chainRetrievalQa` | LINE 專用繁中提示詞 | 檢索條文並產生回答 |
| **Google Gemini Chat Model** | `lmChatGoogleGemini` | `modelName = models/gemini-3.8-flash` | 產生回答的聊天模型 |
| **Vector Store Retriever** | `retrieverVectorStore` | 預設 Top-k | 取出最相關的條文片段 |
| **Simple Vector Store1** | `vectorStoreInMemory` | `mode = retrieve`、`memoryKey = vector_store_key` | 查詢端向量庫 |
| **Embeddings Google Gemini1** | `embeddingsGoogleGemini` | `modelName = models/gemini-embedding-001` | 把問題轉成 3072 維向量 |
| **LINE美化回覆** | `code` | 正規表達式清除 Markdown | 產出純文字回覆 `line_reply` |
| **HTTP Request** | `httpRequest` | `POST https://api.line.me/v2/bot/message/reply` | 把答案回覆到 LINE 聊天室 |

---

## 🌟 雙軌回應設計（Respond to Webhook）

LINE 送出 Webhook 後，幾秒內沒收到 `HTTP 200 OK` 就會判定遞送失敗並重送。若等整條 AI 流程跑完才回應，很容易逾時。因此本流程在 `Webhook` 後方 **並行分成兩路**：

```text
                  ┌───► Respond to Webhook（立即回 200 OK，向 LINE 簽收）
Webhook（收到訊息）┤
                  └───► QA Chain ➔ LINE美化回覆 ➔ HTTP Request（慢慢思考並送出答案）
```

> 💡 提示詞與 Code 清洗節點的設計和 [選做 1](../Question_and_Answer_Chain_應用1/README.md#-三個設計重點) 相同：禁止 Markdown，改用 Emoji 與「•」條列。

---

## 🧪 測試題庫

在 LINE 聊天室針對雲端下載的最新規章實測：

| 題目 | LINE 提問 | 預期回覆重點 |
| :---: | :--- | :--- |
| **1. 分期手續費** | `請問刷卡買 3 萬元的電腦想分 12 期，手續費是多少？每期要繳多少錢？` | 費率 7.5%，手續費 2,250 元，總額 32,250 元，每期 2,687 元 |
| **2. 班機延誤** | `刷你們的卡買機票有送旅遊平安險嗎？如果飛機延誤 8 小時可以賠多少錢？` | 500 萬元旅平險；延誤 8 小時理賠 6,000 元（上限 9,000 元） |

<details>
<summary>📱 查看完整的預期 LINE 回覆</summary>

**題 1：分期付款手續費**
```text
📌 重點答案
• 12 期手續費率為 7.5%
• 分期手續費：30,000 × 7.5% = 2,250 元
• 總支付金額：32,250 元
• 每期應繳金額：2,687 元

💡 補充說明
單筆消費滿 3,000 元即可辦理分期，須於結帳日前 3 天提出申請。若店家有提供配合的特約零利率分期則免手續費。
```

**題 2：旅遊平安險與班機延誤**
```text
📌 重點答案
• 刷卡購買 80% 以上團費或機票，享 500 萬元旅遊平安險
• 班機延誤 4 小時理賠 3,000 元
• 班機延誤 8 小時理賠 6,000 元（上限 12 小時 9,000 元）

💡 補充說明
申請理賠時請務必保留登機證正本與航空公司開立之班機延誤證明書。
```
</details>

---

## 🛠️ 常見問題排錯

| 錯誤訊息／狀況 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| 🔴 Google Drive 搜尋不到檔案 | Folder ID 錯誤，或檔名不含搜尋關鍵字 | 確認檔案在該資料夾內、檔名包含「信用卡權益說明」，且 Folder ID 正確 |
| 🔴 `Extract from File` 報錯 | 二進位屬性名稱不一致 | 確認下載節點的 Binary Property Name 為 `data`，Extract 節點也讀取 `data` |
| 🔴 LINE 仍然重複送出訊息 | `Webhook` 未設定 `responseMode = responseNode`，`Respond to Webhook` 沒生效 | Webhook 節點的 **Response Mode** 改為 **Using 'Respond to Webhook' Node** |
| 🔴 重新啟動 n8n 後沒有資料 | 記憶體向量庫重啟後清空 | 再執行一次寫入端，重新從雲端下載並建立索引 |

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./回應line_bot4.json)
- [📄 信用卡權益說明（上傳到雲端硬碟用）](./信用卡權益說明.txt)
- [🔗 LINE Developers Console](https://developers.line.biz/)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [選做 1 LINE 智慧客服](../Question_and_Answer_Chain_應用1/README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [02 向量資料庫實作](../../向量資料庫與RAG/README.md) ➔ |
