📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [02 向量資料庫實作](../README.md) › **範例 2／4 · 公司員工手冊問答**<br>
⬅️ **上一步**：[範例 1 信用卡知識庫問答](../01_信用卡知識庫問答/README.md)

---

# Qdrant 範例 2：HR 員工手冊問答機器人

新人到職第一週總有問不完的問題：「特休有幾天？」「加班費怎麼算？」「出差住宿上限多少？」HR 每天回答一樣的問題，員工手冊又厚到沒人想翻。

本範例把員工手冊放進 **向量資料庫（Qdrant）**，做一個 HR 問答機器人：員工用自己的話提問，**AI 代理（AI Agent）** 會使用檢索工具從手冊找到相關段落再回答，並註明依據哪一章。

### 🎯 本範例功能

- ✅ **上傳就建立知識庫**：用表單上傳手冊，自動切塊、轉向量、存入 Qdrant
- ✅ **語意搜尋**：問「年假」也找得到寫著「特別休假」的段落
- ✅ **只根據手冊回答**：找不到就引導員工詢問 HR，不亂編
- ✅ **註明出處**：每個回答最後標示依據的章節
- ✅ **可於 Console 檢視與重建**：手冊改版時清空 `handbook` 後重新上傳，也能直接瀏覽切塊內容與中繼資料（Metadata）

---

## ⚙️ 使用前準備

1. **建立 Qdrant 集合**：在 Qdrant 建立 `handbook`（`size: 3072`、`distance: Cosine`），並在 n8n 設定 [Qdrant 連線憑證](../Qdrant設定/03_n8n連線與憑證設定.md)。
2. **建立 Google Gemini 憑證**：參考 [Gemini 與 Gmail 憑證設定](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)，聊天模型與嵌入模型都會用到。
3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`公司員工手冊問答機器人.json`](./公司員工手冊問答機器人.json)。Qdrant 節點選 **Qdrant** 憑證，Gemini 相關節點選 **Google Gemini** 憑證。
4. **建立知識庫**：
   - 點兩下「上傳員工手冊」➔ **Test step**，在表單上傳 [`星橋數位員工手冊.md`](./星橋數位員工手冊.md)。
   - 完成後到 Qdrant Cloud Cluster 頁面右側 **Manage Collections** ➔ 左側 **Collections** ➔ `handbook`，應該看到約 10 筆資料點（Point，實際筆數依切塊結果而定）；點開就能看到段落文字與 `metadata`。
5. **開始提問**：按 **Open chat**，用下方測試題庫提問。

> 💡 在 AI 代理的執行紀錄裡點開 `search_handbook`，可以看到 Qdrant 找回來的 5 段原文和相似度分數，這是理解向量搜尋最好的方式。

---

## 📄 知識文件

[`星橋數位員工手冊.md`](./星橋數位員工手冊.md)：虛構的「星橋數位科技」員工手冊，約 4,800 字、十個章節：

| 章節 | 內容 | 可以問的問題 |
| :--- | :--- | :--- |
| 二、上班時間與出勤 | 彈性上班、打卡、遠端工作 | 最晚幾點要打卡？可以在家工作嗎？ |
| 三、請假規定 | 特休、病假、婚喪假、生日假 | 我到職 2 年半，特休有幾天？病假有薪水嗎？ |
| 四、加班 | 加班費倍率、補休、誤餐費 | 平日加班 3 小時，加班費怎麼算？ |
| 五、出差與報帳 | 住宿上限、膳雜費、報帳期限 | 去台中出差住宿可以報多少？發票要打什麼統編？ |
| 六、薪資與福利 | 發薪日、三節禮金、各種補助 | 健康檢查有補助嗎？幾號發薪水？ |
| 七、資訊安全 | 密碼規則、AI 工具使用、設備遺失 | 可以用個人 ChatGPT 處理客戶資料嗎？ |

> 💡 手冊故意寫入一些「關鍵字對不上」的內容，讓學生體驗語意搜尋：手冊寫「特別休假」，學生問「年假」；手冊寫「誤餐費」，學生問「加班晚餐可以報嗎」。

---

## 🚀 工作流程架構

**檢索增強生成（RAG）** 就是先「找資料」，再「生成回答」。流程 A 把手冊寫入 `handbook`，流程 B 讓 AI 代理在回答前先搜尋手冊：

![員工手冊寫入與聊天查詢，共用 Qdrant 的 handbook 集合](./images/workflow.svg)

> 💡 **為什麼不把整本手冊直接貼給 AI？** 手冊很長時會超過 AI 一次能讀的長度，而且每次提問都要付整本手冊的用量費用。RAG 只把 **最相關的幾段** 交給 AI，又快又省，也比較不會被無關內容干擾。

### 節點說明

**🅰️ 流程 A：建立知識庫**

#### 1. **上傳員工手冊**（n8n Form Trigger）

一個檔案欄位，接受 `.md`、`.txt`。

#### 2. **寫入 Qdrant**（Qdrant Vector Store：Insert Documents）

| 設定 | 值 | 說明 |
| :--- | :--- | :--- |
| Qdrant Collection | `handbook` | 每個知識庫使用獨立集合 |
| Options ➔ Collection Config | `size: 3072`, `distance: "Cosine"` | 由 n8n 自動建立集合時，維度仍符合 `gemini-embedding-001` |

> 💡 **手冊改版怎麼重新上傳？** Qdrant Vector Store 節點不會自動清空舊資料。重新上傳前，先到 Qdrant 的 **Console** 執行 `POST collections/handbook/points/delete`（Body 填 `{"filter": {}}`）清空舊段落。

#### 3. **Gemini Embeddings**（寫入用嵌入模型）

- **Model**：`models/gemini-embedding-001`（免費額度可用，原生輸出 3072 維）
- ⚠️ 請確認 Model 欄位選的是 `models/gemini-embedding-001`，向量維度才會是集合設定的 **3072**。

#### 4. **讀取文件內容**（Default Data Loader）

| 設定 | 值 |
| :--- | :--- |
| Type of Data | `Binary`（上傳的檔案） |
| Data Format | `Text` |
| Text Splitting | `Custom`（使用下方連接的切分器） |
| Options ➔ Metadata | `來源` = `星橋數位員工手冊`（每一段都會帶上這個標籤） |

#### 5. **切成小段**（Recursive Character Text Splitter）

| 設定 | 值 | 說明 |
| :--- | :--- | :--- |
| Chunk Size | `800` | 每段最多約 800 字元 |
| Chunk Overlap | `150` | 相鄰兩段重疊 150 字元，避免句子被切斷 |
| Options ➔ Split Code | `markdown` | 優先在 Markdown 標題（`##`）處切開，讓每段盡量是完整小節 |

**🅱️ 流程 B：員工問答**

#### 6. **員工提問**（Chat Trigger）

#### 7. **HR 小幫手**（AI Agent）

系統提示詞（System Message）重點：
- 每個問題都 **必須先用 `search_handbook` 工具搜尋**
- **只能根據手冊回答**，找不到就回答「員工手冊沒有提到…請寄信到 hr@starbridge.example」
- 回答最後註明「📖 依據：第三章 3.1 特別休假」

#### 8. **Google Gemini Chat Model**

`models/gemini-3.8-flash`，Temperature `0.2`。

#### 9. **對話記憶**（Simple Memory）

記住最近 6 輪對話，可以追問「那病假呢？」

#### 10. **search_handbook**（Qdrant Vector Store：Retrieve Documents as Tool）

| 設定 | 值 |
| :--- | :--- |
| Description | 搜尋星橋數位科技的員工手冊，內容包含上班時間、請假、加班… |
| Qdrant Collection | `handbook` |
| Limit | `5`（每次取回最相關的 5 段） |

> ⚠️ **工具節點請用英文命名**：AI 看到的工具名稱就是節點名稱，n8n 會把中文等特殊字元換成底線 `_`。兩個中文名稱的工具會變成相同的 `_` 而互相衝突。

#### 11. **Gemini Embeddings**（查詢用嵌入模型）

必須和寫入時 **使用同一個模型**。

---

## 🧪 測試題庫

| 問題 | 預期回答重點 |
| :--- | :--- |
| `我到職兩年半，年假有幾天？` | 10 天（滿 2 年未滿 3 年） |
| `平日加班 3 小時，時薪 200 元，加班費多少？` | 200×1.34×2 + 200×1.67×1 = 870 元 |
| `去台中出差兩天一夜，住宿和膳雜費可以報多少？` | 住宿上限 2,400 元、膳雜費每日 600 元 |
| `加班到很晚可以報晚餐嗎？` | 20:00 後可報誤餐費 150 元 |
| `可以用自己的 ChatGPT 整理客戶資料嗎？` | 不行，請使用公司企業版 AI 工具 |
| `公司有提供員工宿舍嗎？` | 手冊沒有提到，請洽 HR |

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./公司員工手冊問答機器人.json)
- [📄 星橋數位員工手冊（知識文件）](./星橋數位員工手冊.md)
- [🔷 Qdrant Cloud 設定指南](../Qdrant設定/README.md)／[🐳 Qdrant Docker 地端安裝指南](../Qdrant_Docker設定/README.md)
- [🔑 Gemini 與 Gmail 憑證設定](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 1 信用卡知識庫問答](../01_信用卡知識庫問答/README.md) | [🏠 向量資料庫實作總覽](../README.md) | [範例 3 餐廳菜單智慧推薦](../06_餐廳菜單智慧推薦/README.md) ➔ |
