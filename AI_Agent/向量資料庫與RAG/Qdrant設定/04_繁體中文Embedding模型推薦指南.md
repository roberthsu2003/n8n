📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [02 向量資料庫實作](../README.md) › [Qdrant Cloud 設定總覽](./README.md) › **延伸閱讀 · 繁中嵌入模型推薦**<br>
⬅️ **上一步**：[第三章 n8n 連線與憑證](./03_n8n連線與憑證設定.md)

---

# 🧠 延伸閱讀：繁體中文嵌入模型怎麼選

在建立繁體中文 RAG 知識庫時，**選錯 Embedding Model，就算 LLM 再聰明也找不到對的資料**。本章整理適合繁體中文情境的免費雲端、本機離線與商用付費 Embedding 模型，幫助您依課堂或專案需求挑選最佳方案。

> 📌 **本課程統一使用 3072 維**：所有範例與集合一律使用 `models/gemini-embedding-001`（`size: 3072`、`distance: Cosine`）。本篇介紹的其他模型維度不同，僅供課後自行專案參考；上課練習請勿更換。

> 🎯 **本章學習目標**
> - 理解為什麼**繁體中文**不能直接套用英文教學常見的預設 Embedding 模型
> - 比較 **Google 免費雲端**、**Ollama 本機離線免費** 與 **商用付費 API** 的優缺點與維度規格
> - 認出必須避開的「英文偏重／已停用」模型清單
> - 掌握在 n8n 與 Qdrant 之間更換 Embedding 模型的標準步驟

---

## 一、為什麼繁體中文不能隨便挑 Embedding 模型？

Embedding Model 的工作是把文字轉成代表語意的向量座標。如果您處理的是繁體中文與台灣日常用語（例如「**特休**」與「**年假**」、「**專案**」與「**項目**」、「**便當**」與「**餐盒**」），模型必須在訓練時看過大量繁體中文與多語言平行語料，才能把同義詞放在相近的空間座標中。

若直接沿用國外英文教學裡常見的模型（例如 `nomic-embed-text`），模型對繁體中文字詞切分與語意理解能力很弱，常會出現「問題明明就在手冊裡，Qdrant 卻撈出完全不相干段落」的窘境。

![繁體中文 Embedding Model 選型決策圖](./images/zh_embedding_selection.svg)

---

## 二、繁體中文 Embedding 模型規格總覽表

| 模型名稱 | 部署與費用 | 繁中能力 | 預設維度（`size`） | 最大輸入長度 | n8n 對應節點 | 適用情境 |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **`models/gemini-embedding-001`** | ☁️ 雲端免費<br/>（須註冊 Gemini API Key） | ⭐⭐⭐⭐⭐ | **`3072`** | `2,048` tokens | `Embeddings Google Gemini` | **課程 Qdrant 範例 1～4 預設**、免裝軟體、免綁信用卡 |
| **`bge-m3`** | 🖥️ 本機免費（Ollama） | ⭐⭐⭐⭐⭐ | **`1024`** | `8,192` tokens | `Embeddings Ollama` | **地端穩定首選**、資料不外流、無請求速率限制 |
| **`qwen3-embedding`** | 🖥️ 本機免費（Ollama） | ⭐⭐⭐⭐⭐ | `0.6b`: **`1024`**<br/>`4b`: **`2560`**<br/>`8b`: **`4096`** | `32,768` tokens | `Embeddings Ollama` | **地端長文與中文旗艦**、支援超長段落與彈性維度 |
| **`embed-multilingual-v3.0`** / **`embed-v4.0`** | ☁️ 雲端 API<br/>（免綁卡 Trial Key／商用付費） | ⭐⭐⭐⭐⭐ | `v3.0`: **`1024`**<br/>`v4.0`: **`1536`** | `512` (`v3.0`)<br/>`128k` (`v4.0`) | `Embeddings Cohere` | 多語言專業檢索、`v4.0` 支援圖文多模態與彈性維度 |
| **`text-embedding-3-small`** / **`large`** | ☁️ 雲端付費（OpenAI） | ⭐⭐⭐⭐ | `small`: **`1536`**<br/>`large`: **`3072`** | `8,191` tokens | `Embeddings OpenAI` | 企業正式商用、高併發查詢與既有 OpenAI 生態整合 |

---

## 三、三大情境深入介紹與設定指南

### 1. 課堂與雲端免費首選：Google `models/gemini-embedding-001`

本課程 Qdrant 範例 1～4 統一採用 **`models/gemini-embedding-001`**，原因很單純：它對繁體中文語意理解優秀、支援超過 100 種語言，而且 **免費方案不需要綁定信用卡**，也不用在本機電腦安裝龐大的 AI 模型，對所有同學最友善。

**使用時必須注意的三件事**：
1. **必須註冊取得 Gemini API Key**：使用 Google 官方模型前，必須先前往 Google AI Studio 申請一組免費金鑰並填入 n8n 憑證，無法免登入直接呼叫。
2. **免費方案限制與隱私說明**：免費額度設有每分鐘請求次數上限（大量寫入切塊若遇到 `429 Too Many Requests`，稍候再執行或調大 `Chunk Size` 減少請求次數即可）；此外，免費版 API 輸入內容可能被 Google 用於改進模型，機密文件建議改採付費版或本機方案。
3. **維度設定對齊 `3072`**：雖然該模型支援彈性壓縮維度（MRL），但 n8n 的 **Embeddings Google Gemini** 節點預設以原生 **`3072`** 維輸出，因此 Qdrant Collection 的 `size` 務必設為 **`3072`**。

<details>
<summary>🔑 <strong>快速檢視：如何免費取得 Gemini API Key 並在 n8n 建立憑證？</strong>（點此展開）</summary>

1. 前往 Google AI Studio 並使用 Google 帳號登入（無須信用卡）。
2. 點選左側 **Get API key** ➔ **Create API key**，選擇或建立專案後複製金鑰（以 `AIza` 開頭）。
3. 回到 n8n 左側 **Credentials** ➔ **Add Credential** ➔ 搜尋 **`Google Gemini(PaLM) Api`**，貼上 API Key 並儲存。

📘 完整圖文與注意事項請見：Gemini 與 Gmail 憑證設定。

</details>

---

### 2. 本機離線免費首選：Ollama（`bge-m3` 與 `qwen3-embedding`）

如果您希望 **資料 100% 留在本機、完全不受 API 速率限制、甚至斷網也能查詢**，可以將 n8n 搭配 Qdrant Docker 地端自架 與 **Ollama** 本地模型使用：

- **`bge-m3`（穩定輕量首選）**：由智源研究院（BAAI）推出，在繁簡中文與跨語言檢索表現非常穩定。固定輸出 **`1024` 維**向量，支援最高 `8,192` tokens，對一般筆電或桌機的記憶體負擔小。
- **`qwen3-embedding`（長文與中文旗艦）**：由阿里巴巴 Qwen3 系列延伸，繁體中文詞彙與台灣用語理解力極強，最大輸入長度高達 **`32,768` tokens**，並支援自訂縮減維度（MRL）。可依本機硬體規格挑選不同參數版本：
  - `qwen3-embedding:0.6b`：原生 **`1024` 維**，輕巧快速，一般筆電即可流暢運作。
  - `qwen3-embedding:4b`：原生 **`2560` 維**，精度與資源消耗取得良好平衡。
  - `qwen3-embedding:8b`：原生 **`4096` 維**，最高精度，適合配備高記憶體 GPU 的主機。

<details>
<summary>🐳 <strong>Ollama 下載模型與 n8n 切換設定要點</strong>（點此展開）</summary>

1. 先依照 Ollama 安裝指南 完成本機安裝。
2. 在終端機下載要使用的繁體中文模型（二選一即可）：
   ```bash
   # 穩定輕量首選（1024 維）
   ollama pull bge-m3

   # 或下載 Qwen3 Embedding（例如 0.6B 輕量版，1024 維）
   ollama pull qwen3-embedding:0.6b
   ```
3. 在 Qdrant 建立 Collection 時，將 `size` 改為對應維度（例如 `1024`），`distance` 維持 `Cosine`。
4. 在 n8n 工作流中，將原本的 **Embeddings Google Gemini** 節點刪除，改接上 **Embeddings Ollama** 節點並選擇剛下載的模型名稱。

</details>

---

### 3. 企業正式商用（付費 API）：OpenAI 與 Cohere

若系統準備正式對外營運，需要高併發穩定度或企業級資料隱私條款（Zero Data Retention），可考慮以下雲端模型：

- **OpenAI（`Embeddings OpenAI` 節點）**：
  - **`text-embedding-3-small`**（**`1536` 維**）：成本低、速度極快，中英文混合表現不錯，是業界最常見的入門商用選項。
  - **`text-embedding-3-large`**（**`3072` 維**）：語意精準度更高，適合對回答品質要求較嚴格的知識庫。
- **Cohere（`Embeddings Cohere` 節點）**：
  - **`embed-multilingual-v3.0`**（**`1024` 維**）與新一代 **`embed-v4.0`**（預設 **`1536` 維**，可調整 256～1536）：Cohere 的多語言模型在跨語種（例如「用繁體中文問英文技術文件」）表現極為突出；另外 Cohere Dashboard 提供免綁信用卡的限速 **Trial Key**，適合先測試再升級正式版。

---

## 四、繁體中文避坑清單（這些模型先不要選！）

新手在網路上搜尋 RAG 教學時，常會直接複製英文教學中的模型名稱，以下幾款在繁體中文場景容易踩雷：

| 應避開的模型 | 常見來源 | 不建議的原因 |
| :--- | :--- | :--- |
| **`nomic-embed-text`** | Ollama 英文教學常設 | 訓練語料以英文為主，繁體中文語意理解力與召回率偏低，建議改用 `bge-m3` 或 `qwen3-embedding` |
| **`mxbai-embed-large`** | Ollama 英文教學常設 | 同樣偏重英文基準測試，面對繁體中文同義詞轉換效果不理想 |
| **`all-minilm`** | 輕量範例預設 | 僅適合純英文短句，處理繁體中文幾乎無法正確匹配語意 |
| **`text-embedding-004`** | 舊版 Google Gemini 教學 | 舊世代模型（768 維），Google 官方已由支援更廣、效果更好的 **`models/gemini-embedding-001`** 取代 |

---

## 五、在 n8n 與 Qdrant 更換 Embedding 模型的標準步驟（SOP）

只要把握「**維度對齊、雙邊同步、重新建庫**」三個原則，就能安全切換任何 Embedding 模型：

1. **確認新模型維度**：先查清楚新模型在 n8n 預設輸出的向量維度（例如改用 `bge-m3` 就是 **`1024`**）。
2. **重建 Qdrant Collection**：在 Qdrant Dashboard 刪除舊的 Collection（或改建新的 Collection 名稱），將 **`size`** 設為新維度、**`distance`** 設為 **`Cosine`**。
   - 💡 若使用 Qdrant 範例 3 餐廳菜單智慧推薦，別忘了順手補建 `metadata.素食` 的 `keyword` Payload Index。
3. **雙邊同步切換 n8n 節點**：開啟工作流，將「**寫入知識庫（Insert Documents）**」與「**AI 問答檢索（Retrieve Documents）**」兩處的 Embedding 子節點**同時**更換成同一個新模型。
4. **重新匯入所有文件**：重新執行一次上傳／建庫流程，讓所有文件以新模型重新計算向量並寫入 Qdrant。

---

## ✅ 本章重點回顧

1. **繁體中文 RAG 一定要選對模型**：課堂實作首選免費免綁卡的 **`models/gemini-embedding-001`**（須先註冊 Gemini API Key），地端離線則推薦 **`bge-m3`** 或 **`qwen3-embedding`**。
2. **避開英文專用模型**：如 `nomic-embed-text`、`mxbai-embed-large`、`all-minilm` 都不適合繁體中文知識庫。
3. **更換模型務必重建 Collection 並重新匯入資料**：確保寫入、查詢與 Qdrant 的 `size` 完全一致。

---

## 🔗 相關設定與文件

- [Google AI Studio](https://aistudio.google.com/)
- [Gemini 與 Gmail 憑證設定](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md)
- [Qdrant Docker 地端自架](../Qdrant_Docker設定/README.md)
- [Ollama 安裝指南](../../../ollama安裝/README.md)
- [Qdrant 範例 3 餐廳菜單智慧推薦](../06_餐廳菜單智慧推薦/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [第三章 n8n 連線與憑證](./03_n8n連線與憑證設定.md) | [🏠 Qdrant 設定總覽](./README.md) | [範例 1 信用卡知識庫問答](../01_信用卡知識庫問答/README.md) ➔ |
