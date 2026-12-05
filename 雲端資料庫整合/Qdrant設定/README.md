# Qdrant Cloud 註冊與 n8n 連線設定

本章後三個範例（05～07）使用 **Qdrant Cloud** 向量資料庫，讓 AI 能「依照意思」而不是「依照關鍵字」找資料。這份指南帶您完成：註冊免費帳號 ➔ 建立叢集 (Cluster) ➔ 建立集合 (Collection) 與索引 ➔ 在 n8n 建立憑證。約 5 分鐘，**免費、不用綁信用卡**。

> ⚠️ **先修課程提醒**：在學習向量資料庫與 RAG 實作前，**必須先完成 [🤖 AI Agent 與 LLM 模型整合](../../AI_Agent/README.md)** 章節，熟悉 LLM Chat Model、System Prompt、Memory 與 Tool 工具調用觀念後再進行本章範例（05～07）。
>
> 💡 **想在本機自架 Qdrant？** 如果不想受限於雲端免費叢集 7 天未活動休眠的規則，或希望資料完全留在本機電腦，請改看 [🐳 Qdrant Docker 地端安裝與 n8n 連線指南](../Qdrant_Docker設定/README.md)。範例 05～07 只需切換憑證就能無痛互通！

---

## 📋 向量資料庫是什麼？跟 Supabase 有什麼不同？

| | 🐘 Supabase（關聯式資料庫） | 🔷 Qdrant（向量資料庫） |
| :--- | :--- | :--- |
| **存什麼** | 表格：訂單、會員、庫存 | 文字轉成的「向量」（一長串數字）＋ Metadata |
| **怎麼查** | `WHERE price < 200` 精確條件 | 「跟這句話意思最接近的段落」＋ Payload 過濾 |
| **擅長** | 計算、統計、狀態管理 | 讓 AI 從文件找答案（RAG） |
| **本章範例** | 01～04 | 05～07（07 兩個一起用） |

```mermaid
graph LR
    A["📄 文件：員工手冊、菜單、FAQ"] --> B["✂️ 切成小段"]
    B --> C["🔢 Gemini Embedding<br/>gemini-embedding-001（3072 維）"]
    C --> D[("🔷 Qdrant 儲存")]
    Q["❓ 使用者提問"] --> E["🔢 問題也轉成向量"]
    E --> D
    D --> F["📚 找出意思最接近的段落"]
    F --> G["🤖 Gemini 根據段落回答"]
```

> 💡 **舉例**：員工手冊寫的是「特別休假」，學生問「我可以請幾天年假？」——關鍵字完全對不上，但向量資料庫知道兩者意思相近，所以找得到。

---

## 🚀 第一步：註冊 Qdrant Cloud 免費帳號並建立叢集 (Cluster)

1. 前往 [Qdrant Cloud 官方網站](https://cloud.qdrant.io/)，點選 **Sign up**（可用 Google 或 GitHub 帳號直接登入）。
2. 系統自動提供免費的 **Free Tier**（1 GB RAM、0.5 vCPU、4 GB 磁碟空間），**不需要填寫信用卡資訊**。
3. 登入後點選左側 **Clusters** ➔ 建立 Free Cluster（建立 Cluster）：
   - **Plan**：選 **Free**（0 元方案）
   - **Name**：例如 `n8n-course`
   - **Cloud Provider / Region**：建議選離台灣較近的區域，例如 **Seoul**（`ap-northeast-2`）、**Tokyo**（`ap-northeast-1`）或 **Singapore**（`ap-southeast-1`）
4. 建立完成並進入該 Cluster 頁面後，取得以下兩項連線資訊：
   - **Endpoint**：在 **`Overview`** 分頁上方（或右下角 **`Use the API`** 卡片）複製 **Endpoint**（例如 `https://xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.ap-northeast-2-0.aws.cloud.qdrant.io`）。
   - **API Key**：點選上方的 **`API Keys`** 分頁（或左側選單 **`Access Management`**）建立並複製金鑰（只會顯示一次，請妥善保存）。

> ⚠️ **免費叢集休眠與刪除規則**：
> - Qdrant Cloud 免費方案若**連續 7 天沒有任何讀寫活動，會自動進入休眠（Suspend）**。
> - 休眠超過 3 週（合計 **4 週無活動**）會被永久刪除。
> - 若隔週上課發現連不上，只要登入 Qdrant Cloud 控制台將叢集重新啟動（Resume）即可，資料仍會保留。

---

## 🗂️ 第二步：建立集合 (Collection) 與 Payload Index

Qdrant 沒有 Pinecone 的 Namespace 概念，而是直接用不同的 **Collection（集合）** 來區隔不同範例的資料：

| 範例 | Collection 名稱 | 向量維度 (`size`) | 距離公式 (`distance`) | 額外設定 |
| :--- | :---: | :---: | :---: | :--- |
| 05 公司員工手冊問答機器人 | `handbook` | `3072` | `Cosine` | — |
| 06 餐廳菜單智慧推薦 | `menu` | `3072` | `Cosine` | **必須建立 `metadata.素食` 的 `keyword` Payload Index** |
| 07 維修中心客服信自動回覆 | `repair-faq` | `3072` | `Cosine` | — |

> ⚠️ **為什麼 `size` 一定要設成 `3072`？**
> 本章統一使用 Google 免費的 `models/gemini-embedding-001` 模型，它原生輸出 **3072 維** 向量。Collection 建立後**維度不能修改**；如果維度不對，寫入或查詢會出現 `400 Bad Request` 錯誤，只能刪除 Collection 重建。
>
> ⚠️ **為什麼範例 06 必須建立 Payload Index？**
> Qdrant Cloud 預設開啟 **Strict Mode（嚴格模式）**，使用 Metadata 過濾（`searchFilterJson`）前必須先替該欄位建立 Payload Index，否則查詢會報錯 `Index required but not found for "metadata.素食"`。

### 在 Qdrant Cloud Console 一次建好所有集合

1. 在 Cluster 頁面的右側 **`Access the Cluster`** 卡片中，點選 **`Manage Collections`**（或 **`Access Cluster`**），進入 Cluster Dashboard（左上角會出現 `Back to Cloud`；若畫面要求驗證，請點右上角鑰匙圖示貼上剛才的 API Key）。
2. 在左側選單點選 **`Console`**，於右側編輯器貼上以下四段指令，依序點選每段上方的 **▶（Run）** 執行：

```http
PUT collections/handbook
{
  "vectors": {
    "size": 3072,
    "distance": "Cosine"
  }
}

PUT collections/menu
{
  "vectors": {
    "size": 3072,
    "distance": "Cosine"
  }
}

PUT collections/menu/index
{
  "field_name": "metadata.素食",
  "field_schema": "keyword"
}

PUT collections/repair-faq
{
  "vectors": {
    "size": 3072,
    "distance": "Cosine"
  }
}
```

3. 執行後回傳 `{"result": true, "status": "ok"}` 即代表建立成功；切回左側 **`Collections`** 應可看到 `handbook`、`menu`、`repair-faq` 三個集合（該頁面右上角雖有 **`+ Create Collection`** 按鈕，但使用 **`Console`** 可以一次建好 3072 維集合與範例 06 必備的 Payload Index）。

---

## 🔐 第三步：在 n8n 建立憑證

1. n8n 左側選單 **Credentials** ➔ **Add Credential** ➔ 搜尋 **QdrantApi**（顯示名稱為 **Qdrant API**）。
2. 填入第一步取得的連線資訊：
   - **Qdrant URL**：貼上剛才複製的 **Endpoint**，並**建議在結尾手動補上 `:6333`**（例如 `https://xxxxxxxx.ap-northeast-2-0.aws.cloud.qdrant.io:6333`，**末尾不要加 `/`**）。
     > 💡 新版 Qdrant Cloud 畫面上的 `Endpoint` 預設沒有帶 `:6333`，部分 n8n 版本若未加上 `:6333`，測試連線或讀取 Collection 下拉選單可能會失敗，補上 `:6333` 最保險。
   - **API Key**：貼上剛才複製的 API Key
3. 憑證名稱改為 `Qdrant`，點 **Save**，確認出現 `Connection tested successfully`。

範例中的 AI 與 Embedding 還需要 **Google Gemini** 憑證，請參考 [Gemini 與 Gmail 憑證設定](../Gemini與Gmail憑證/README.md)。

---

## 🧹 第四步：如何清空集合資料（重新上傳時使用）

n8n 內建的 **Qdrant Vector Store** 節點沒有像 Pinecone 一樣的自動清空開關。若您的手冊、菜單或 FAQ 內容有更新，想先清空舊向量再重新上傳（避免新舊版本混在一起），請回到 Cluster 頁面右側 **`Access the Cluster`** ➔ **`Manage Collections`** ➔ 左側 **`Console`**，執行刪除所有資料點的指令（以 `handbook` 為例）：

```http
POST collections/handbook/points/delete
{
  "filter": {}
}
```

> 💡 **這樣做的好處**：`points/delete` 只會清空裡面的資料筆數，**不會破壞原本設定好的 `3072` 維度與 Payload Index**。若是範例 06（`menu`）或範例 07（`repair-faq`），只要把網址中的 `handbook` 換成 `menu` 或 `repair-faq` 即可。

---

## ⚠️ 常見問題

| 問題現象 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| **400 Bad Request / Vector dimension error** | Collection 維度 ≠ Embedding 輸出維度 | 確認 Embedding 節點選 `models/gemini-embedding-001`，並確認 Collection 的 `size` 為 `3072`（建錯須刪除 Collection 重建） |
| **Index required but not found for "metadata.素食"** | Qdrant Cloud Strict Mode 要求過濾欄位須先建索引 | 在 Console 執行 `PUT collections/menu/index` 建立 `metadata.素食` 的 `keyword` Payload Index |
| **Collection 下拉選單是空的或連線逾時** | 憑證 URL 缺少 `:6333`、API Key 錯誤，或免費叢集因 7 天未用而休眠 | 確認 Qdrant URL 已在 Endpoint 結尾補上 `:6333`（結尾勿加 `/`）與 API Key 正確，或登入 Qdrant Cloud 控制台喚醒休眠中的 Cluster |
| **AI 回答「找不到相關資料」** | 該 Collection 還沒寫入資料 | 先執行範例中的「建立知識庫／上架」表單流程 |
| **同一份文件重複出現好幾次** | 重複上傳且未先清空舊資料 | 先到 **Manage Collections** ➔ **`Console`** 執行 `POST collections/{集合名稱}/points/delete`（Body `{"filter": {}}`）後再重新上傳 |
| **忘記 API Key** | 建立時未保存 | 在 Cluster 頁面上方 **`API Keys`** 分頁（或左側 **`Access Management`**）重新產生一組 API Key 並更新 n8n 憑證 |
