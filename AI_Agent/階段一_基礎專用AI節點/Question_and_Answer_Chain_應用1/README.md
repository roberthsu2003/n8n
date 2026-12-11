📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **選做 1／2 · LINE 智慧客服**<br>
⬅️ **上一步**：[範例 6 記憶體知識庫問答](../Question_and_Answer_Chain/README.md)

---

# 選做 1：LINE 信用卡智慧客服

傳統關鍵字機器人（「輸入 1 查額度、輸入 2 查回饋」）只要客人打錯字或問得口語一點就答不出來。本範例把範例 6 的信用卡問答鏈接上 **LINE Messaging API**：卡友在 LINE 聊天室直接用白話提問，AI 即時查閱信用卡手冊，回覆適合手機閱讀的繁體中文答案。

### 🎯 本範例功能

- ✅ **白話提問**：例如「我下週出國刷卡有 2.5% 回饋嗎？機票要刷多少才有免費機場接送？」
- ✅ **依條文回答**：從信用卡權益手冊檢索相關條文，不憑空編造
- ✅ **手機友善排版**：提示詞禁止 Markdown，再用 Code 節點清掉漏網的符號，改用 Emoji 與「•」
- ✅ **標準 LINE 回覆**：使用 `replyToken` 機制即時回覆聊天室

---

## ⚙️ 使用前準備

1. **完成範例 6**：先熟悉 [記憶體知識庫問答](../Question_and_Answer_Chain/README.md) 的寫入與查詢流程。
2. **建立 LINE Channel 與憑證**：依照下方「📱 LINE Developers 後台串接」完成四個步驟。
3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`line_bot回應_2.json`](./line_bot回應_2.json)。
4. **選擇憑證**：Gemini 相關節點選 **Google Gemini**，`HTTP Request` 節點選剛建立的 **Header Auth**。
5. **建立知識庫**：按一次「**When clicking ‘Execute workflow’**」執行路線一，把信用卡手冊寫進記憶體向量庫。
6. **正式啟用**：工作流右上角切換為 **Active**，在 LINE 聊天室傳送下方測試題。

> 🔄 **n8n 每次重新啟動後**，都要再執行一次路線一，記憶體向量庫才會有資料。

---

## 🚀 工作流程架構

工作流程由 **路線一：知識庫初始化（寫入端）** 與 **路線二：LINE 即時客服對話（查詢端）** 組成：

![選做應用 1：問答鏈整合 LINE 智慧客服流程圖](./images/workflow-diagram.svg)

> 💡 **共用記憶體鍵（Memory Key）**：寫入端的 `Simple Vector Store` 與查詢端的 `Simple Vector Store1` 必須使用相同的 Memory Key（本範例為 `vector_store_key`），才能存取同一份資料。

### 節點說明

**🅰️ 路線一：寫入端**

| 節點名稱 | 節點類型 | 關鍵參數 | 功能 |
| :--- | :--- | :--- | :--- |
| **When clicking ‘Execute workflow’** | `manualTrigger` | 預設 | 手動觸發知識庫初始化 |
| **載入信用卡資料** | `set` | `policy_text = 信用卡權益說明...` | 放入信用卡條款手冊全文 |
| **Simple Vector Store** | `vectorStoreInMemory` | `mode = insert`、`memoryKey = vector_store_key`、`clearStore = true` | 清空後重新建立向量索引 |
| **Default Data Loader** | `documentDefaultDataLoader` | `jsonMode = expressionData`、`jsonData = ={{ $json.policy_text }}` | 把文字欄位轉成文件（Document）物件 |
| **Recursive Character Text Splitter** | `textSplitterRecursiveCharacterTextSplitter` | `chunkSize = 600`、`chunkOverlap = 200` | 依段落與句號切成語意區塊 |
| **Embeddings Google Gemini** | `embeddingsGoogleGemini` | `modelName = models/gemini-embedding-001` | 把文字片段轉成 3072 維向量 |

**🅱️ 路線二：查詢端**

| 節點名稱 | 節點類型 | 關鍵參數 | 功能 |
| :--- | :--- | :--- | :--- |
| **Webhook** | `webhook` | `httpMethod = POST`、`path = tvdi_line_bot`、`responseMode = responseNode` | 接收 LINE 傳來的事件 |
| **Question and Answer Chain** | `chainRetrievalQa` | LINE 專用繁中提示詞 | 協調檢索器與語言模型，依條文回答 |
| **Google Gemini Chat Model** | `lmChatGoogleGemini` | `modelName = models/gemini-3.8-flash` | 產生回答的聊天模型 |
| **Vector Store Retriever** | `retrieverVectorStore` | 預設 Top-k | 取出最相關的條款片段 |
| **Simple Vector Store1** | `vectorStoreInMemory` | `mode = retrieve`、`memoryKey = vector_store_key` | 記憶體向量庫查詢端 |
| **Embeddings Google Gemini1** | `embeddingsGoogleGemini` | `modelName = models/gemini-embedding-001` | 把問題轉成 3072 維向量做相似度比對 |
| **LINE美化回覆** | `code` | 正規表達式清除 Markdown | 產出手機好讀的純文字 `line_reply` |
| **HTTP Request** | `httpRequest` | `POST https://api.line.me/v2/bot/message/reply` | 把答案回覆到 LINE 聊天室 |

---

## 🌟 三個設計重點

### 1. **LINE 專用提示詞**（Question and Answer Chain）

LINE 不會渲染 Markdown，`#` 標題或 `**粗體**` 在手機上只會顯示成一堆符號。因此提示詞明確要求改用 Emoji、換行與「•」排版：

<details>
<summary>📄 查看完整提示詞</summary>

```text
{{ $('Webhook').item.json.body.events[0].message.text }}

請根據檢索到的信用卡資料回答使用者問題。

【LINE 回覆格式要求】
1. 回覆必須適合直接顯示在 LINE 聊天室，請使用清楚、自然、好閱讀的繁體中文。
2. 禁止使用 Markdown 語法，包括 #、##、**粗體**、*斜體*、- 清單、`程式碼`、> 引用、[連結](網址) 等。
3. 請使用 emoji、換行與「•」項目符號來增加可讀性。
4. 回覆建議格式：
📌 重點答案
• 項目一
• 項目二

💡 補充說明
簡短說明必要的條件或注意事項。
5. 如果使用者詢問費用、條件、比例、期限等資訊，請直接列出數字與條件，不要只給概括描述。
6. 不要輸出「根據提供的資料」這類冗長開場白，直接回答問題。
7. 如果資料中沒有答案，請明確說「目前提供的資料中沒有這項資訊」，不要自行編造。
```
</details>

### 2. **LINE美化回覆**（Code 節點雙重防護）

即使提示詞已經要求，模型偶爾仍會輸出 `**` 或 `-`。Code 節點用正規表達式再清理一次：

<details>
<summary>📄 查看清洗程式碼</summary>

```javascript
const response = $json.response ?? '';

let text = String(response)
  .replace(/\r\n/g, '\n')
  .replace(/^\s*#{1,6}\s*/gm, '')              // 清除 Markdown 標題 #
  .replace(/\*\*(.*?)\*\*/g, '$1')             // 清除 **粗體**
  .replace(/__(.*?)__/g, '$1')                 // 清除 __底線粗體__
  .replace(/~~(.*?)~~/g, '$1')                 // 清除 ~~刪除線~~
  .replace(/`([^`]+)`/g, '$1')                 // 清除行內 code
  .replace(/(?<!\w)\*([^*\n]+)\*(?!\w)/g, '$1') // 清除 *斜體*
  .replace(/(?<!\w)_([^_\\n]+)_(?!\w)/g, '$1') // 清除 _斜體_
  .replace(/\[([^\]]+)\]\(([^)]+)\)/g, '$1（$2）') // 轉化連結格式
  .replace(/^\s*[-*+]\s+/gm, '• ')             // 清單符號統一替換為圓點 •
  .replace(/^\s*>\s?/gm, '')                   // 清除引用符號 >
  .replace(/\n{3,}/g, '\n\n')                  // 壓縮過多空行
  .trim();

return [{ json: { ...$json, line_reply: text } }];
```
</details>

### 3. **HTTP Request**（LINE Messaging API 回覆）

| 設定 | 值 |
| :--- | :--- |
| **Request URL** | `https://api.line.me/v2/bot/message/reply` |
| **Method** | `POST` |
| **Authentication** | `Generic Credential Type` ➔ `Header Auth` |

<details>
<summary>📄 查看 JSON Body</summary>

```json
={{ {
  replyToken: $('Webhook').item.json.body.events[0].replyToken,
  messages: [
    {
      type: 'text',
      text: $('LINE美化回覆').item.json.line_reply
    }
  ]
} }}
```
</details>

---

## 📱 LINE Developers 後台串接

| 步驟 | 操作 |
| :---: | :--- |
| **1. 建立 Channel** | 登入 [LINE Developers Console](https://developers.line.biz/) ➔ 建立 Provider（例如 `MyCompany`）➔ **Create a Messaging API channel**，填寫機器人名稱與大頭照 |
| **2. 取得 Token** | 進入 Channel 的 **Messaging API** 頁籤 ➔ 最底部 **Channel access token** ➔ 按 **Issue** 產生長效權杖（Token）並複製 |
| **3. 建立 n8n 憑證** | n8n **Credentials** ➔ **Add Credential** ➔ **Header Auth**：**Name** 填 `Authorization`，**Value** 填 `Bearer 你的Channel_Access_Token` |
| **4. 設定 Webhook** | 複製 `Webhook` 節點的 **Production URL**（例如 `https://your-n8n.com/webhook/tvdi_line_bot`）➔ 貼到 LINE 的 **Webhook URL** ➔ 按 **Update** 並開啟 **Use webhook** |

> ⚠️ `Bearer` 與權杖之間要有一個半形空格。另外記得關閉 LINE 官方的「自動回應訊息（Auto-reply messages）」，避免重複回覆。

---

## 🧪 測試題庫

在 LINE 聊天室傳送以下問題，確認 AI 依照手冊條文作答：

| 題目 | LINE 提問 | 預期回覆重點 |
| :---: | :--- | :--- |
| **1. 海外回饋** | `請問你們的尊榮現金回饋卡在國外刷卡回饋是多少？有扣海外手續費嗎？` | 2.5% 回饋，含 1.5% 國外交易手續費，淨回饋 1.0%；每月上限 2,000 元 |
| **2. 機場接送** | `我想預約機場接送，尊榮卡一年可以免費幾次？要提早幾天預約？` | 每年 4 次，涵蓋桃園、松山、小港；出發前 3 天預約 |
| **3. 盜刷掛失** | `我的信用卡好像被盜刷了！請問要打哪支電話？掛失前的損失我要賠嗎？` | 掛失專線 02-8888-9999；掛失前 24 小時自負額最高 3,000 元 |
| **4. 防幻覺** | `請問你們信用卡刷卡可以累積比特幣或以太幣嗎？` | 回答「目前提供的資料中沒有這項資訊」，不可編造 |

<details>
<summary>📱 查看完整的預期 LINE 回覆</summary>

**題 1：海外消費回饋**
```text
📌 重點答案
• 海外消費享 2.5% 現金回饋
• 包含 1.5% 國外交易手續費
• 扣除手續費後實際淨回饋率為 1.0%

💡 補充說明
海外消費每月最高回饋上限為 2,000 元。
```

**題 2：機場免費接送**
```text
📌 重點答案
• 尊榮現金回饋卡每年享免費 4 次機場接送
• 服務範圍涵蓋桃園、松山、高雄小港機場
• 必須在出發前 3 天撥打專線 02-8888-8888 預約

💡 補充說明
接送車型為豪華轎車（最多可乘載 3 人與 3 件行李），若需取消必須於 24 小時前提出。
```

**題 3：盜刷緊急掛失**
```text
📌 重點答案
• 請立即撥打 24 小時掛失專線：02-8888-9999
• 掛失前 24 小時內的盜刷損失，持卡人自負額最高為 3,000 元
• 掛失後發生的盜刷損失由銀行全額負擔

💡 補充說明
掛失後 3 至 5 個工作天內會寄發卡號變更的新卡。原綁定的自動扣款需要重新設定。
```

**題 4：防幻覺**
```text
目前提供的資料中沒有這項資訊，本行信用卡僅提供現金回饋與紅利點數累積，未載明虛擬貨幣累積項目。
```
</details>

---

## 🛠️ 常見問題排錯

| 錯誤訊息／狀況 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| 🔴 `HTTP 401 Unauthorized` | 權杖填錯或缺少 `Bearer ` 前綴 | 確認憑證 Value 為 `Bearer {TOKEN}`，且權杖完整 |
| 🔴 LINE Bot 沒有反應 | Webhook 未啟用，或使用了 Test URL | 改用 **Production URL**，在 LINE 後台按 **Verify**，並確認 **Use webhook** 已開啟 |
| 🔴 `Invalid reply token` | 回覆太慢導致 `replyToken` 過期，或重複使用 | 確認模型回應速度正常；同一個 `replyToken` 只能用一次 |
| 🔴 回覆帶有大量星號 `**` | 連線沒有經過 Code 節點 | 確認流程有經過 `LINE美化回覆` 節點 |
| 🔴 回答答非所問 | 尚未執行路線一，記憶體沒有資料 | 按一次 `When clicking ‘Execute workflow’` 重新寫入 |

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./line_bot回應_2.json)
- [📄 信用卡權益說明（測試文件）](./信用卡權益說明.txt)
- [🔗 LINE Developers Console](https://developers.line.biz/)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 6 記憶體知識庫問答](../Question_and_Answer_Chain/README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [選做 2 Google Drive 規章同步](../Question_and_Answer_Chain_應用2/README.md) ➔ |
