📍 **學習進度**：[🏠 階段一總覽](../README.md) ➔ [基礎範例 6（記憶體版）](./README.md) ➔ **整合 Qdrant RAG 持久化版** ➔ [📱 範例 7：LINE 智慧客服](../Question_and_Answer_Chain_應用1/README.md)

---

# 🔷 範例 6（整合 Qdrant RAG 版）：Question &amp; Answer Chain ＋ Qdrant 持久化知識庫

在 [基礎版 Question &amp; Answer Chain](./README.md) 中，我們用 **記憶體向量庫（In-Memory Vector Store）** 學會了標準 **檢索增強生成（RAG）** 流程，但它有一個實際痛點：**每次重啟 n8n 或更新流程，知識庫都會從記憶體消失，必須重新執行寫入。**

本整合版將寫入端與查詢端升級為 **向量資料庫（Qdrant）** 的共用集合 **`credit-card`**，實現「**上傳建庫一次、重啟永不遺失、透過對話介面連續提問**」，同時還能把這份 `credit-card` 知識庫共用給 [範例 5（RAG 版）](../Summarization_Chain/RAG整合版.md) 產出主題懶人包！

![範例 6（RAG 整合版）：Question & Answer Chain ＋ Qdrant 持久化信用卡知識庫](./images/Question_and_Answer_Chain_RAG.svg)

---

## 📦 一、前置資料與憑證準備

1. **建立 `credit-card` 集合**：
   依照 [**Qdrant Cloud 設定指南**](../../向量資料庫與RAG/Qdrant設定/README.md)（或 [Qdrant Docker 地端指南](../../向量資料庫與RAG/Qdrant_Docker設定/README.md)），建立集合 `credit-card`（`size: 3072`、`distance: "Cosine"`）。
2. **準備兩組免費 API 憑證**：
   - **OpenRouter API 憑證**（聊天模型）：`meta-llama/llama-3.3-70b-instruct:free`（見 [**OpenRouter 設定指南**](../../../openrouter/README.md)）
   - **Google Gemini 憑證**（向量嵌入）：`models/gemini-embedding-001`（見 [**Gemini 與 Gmail 憑證設定**](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md)）
3. **準備知識文件**：直接使用本目錄的 [`信用卡權益說明.txt`](./信用卡權益說明.txt)。

---

## 📥 二、下載工作流程

- 🚀 [**下載整合版工作流：Question_and_Answer_Chain_RAG.json**](./Question_and_Answer_Chain_RAG.json)

---

## 🔄 三、基礎版（記憶體）vs 整合版（Qdrant）對照

| 比較項目 | 🧠 基礎版（In-Memory） | 🔷 整合版（Qdrant 持久化） |
| :--- | :--- | :--- |
| **資料儲存位置** | n8n 記憶體（RAM），重啟即消失 | Qdrant Cloud / Docker，永久保存 |
| **寫入觸發方式** | 每次測試皆須從頭重跑 `Set` 載入文字 | 獨立 **Form Trigger** 表單上傳 `.txt`，只需做一次 |
| **提問互動入口** | 手動修改 `Set` 節點欄位 | **Chat Trigger** 即時聊天視窗，可連續輸入不同問題 |
| **跨範例共用性** | 僅限單一工作流內部 | 建庫一次，可直接共用給 **範例 5（RAG 版）** 與 LINE 機器人 |

---

## ⚙️ 四、操作步驟（兩步完成建庫與提問）

### 步驟 1：執行「流程 A」建立 `credit-card` 知識庫（只需做一次）
1. 匯入 [`Question_and_Answer_Chain_RAG.json`](./Question_and_Answer_Chain_RAG.json)，替所有 Qdrant、Gemini 與 OpenRouter 節點選取對應憑證。
2. 點兩下「**上傳信用卡權益說明**」表單節點 ➔ 點擊 **Test step** 開啟上傳表單。
3. 選擇本目錄的 [`信用卡權益說明.txt`](./信用卡權益說明.txt) 並送出。
4. 執行完成後可至 Qdrant 網頁管理介面（`Collections` ➔ `credit-card` ➔ `Points`）查看每個切片（約 25～30 筆，含 `來源: 台灣聯合銀行信用卡權益說明` 標籤）。

> 🧹 **手冊改版如何重新上傳？**  
> 重新執行流程 A 前，請先到 Qdrant Web Console 執行 `POST collections/credit-card/points/delete`（Body 填 `{"filter": {}}`）清空舊片段，避免新舊版本條文混雜。

### 步驟 2：開啟「流程 B」與卡友問答機器人對話
1. 點擊畫布下方的 **Open chat** 按鈕。
2. 直接輸入 [基礎版測試題庫](./README.md#六測試題庫對應信用卡權益說明txt防幻覺驗證) 中的任意問題（例如：「*機場接送一年幾次？幾天前要預約？*」或「*紅利點數怎麼換星宇航空哩程？*」），觀察問答鏈從 Qdrant 取回最相關的 5 段條文並精準作答！

---

## 🚀 五、延伸銜接：升級為 LINE 智慧客服（範例 7 與範例 8）

學會了 Qdrant 持久化 `credit-card` 集合後，您也可以把接下來兩篇實戰中的 **記憶體向量庫** 直接換成這個 `credit-card` 集合：
- 📱 [**範例 7（應用實戰 1）：LINE 智慧客服**](./../Question_and_Answer_Chain_應用1/README.md)：將查詢端向量庫改為連接 `credit-card`，LINE 機器人就不用每次重開機都重新灌入權益手冊！
- ☁️ [**範例 8（應用實戰 2）：Google Drive 動態同步 + LINE 高可用客服**](./../Question_and_Answer_Chain_應用2/README.md)：當總行更新 Google Drive 上的《信用卡權益說明.txt》，先清空 `credit-card` 舊資料點再寫入 Qdrant，實現企業級不中斷知識庫更新！

---

| ⬅️ 上一頁 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [📄 範例 6 基礎版（記憶體版）](./README.md) | [🟢 階段一總覽](../README.md) | [📱 範例 7：LINE 智慧客服](../Question_and_Answer_Chain_應用1/README.md) |
