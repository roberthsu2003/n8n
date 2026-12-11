📍 **學習進度**：[🏠 總覽](./README.md) ➔ [1️⃣ 向量資料庫核心觀念](./01_向量資料庫核心觀念.md) ➔ **2️⃣ Qdrant 註冊與操作** ➔ [3️⃣ n8n 連線設定](./03_n8n連線與憑證設定.md) ➔ [4️⃣ 繁體中文 Embedding 推薦](./04_繁體中文Embedding模型推薦指南.md)

---

# 🔷 第二章：Qdrant 介紹與雲端操作指南

> 🎯 **本章學習目標**
> - 認識 **Qdrant** 向量資料庫的特色與四層管理架構
> - 完成 **Qdrant Cloud** 免費帳號註冊與 **Cluster（叢集）** 建立
> - 學會透過 **Web 圖形介面（Dashboard）** 建立與刪除 **Collection**
> - 學會**檢視、更新與刪除資料點（Points）**，並在需要時使用進階 Console 快捷指令

---

## 一、認識 Qdrant：特色與核心架構

**Qdrant**（讀作 *quadrant*）是一套以 **Rust** 語言開發的開源高效能向量資料庫，也是目前與 n8n 整合度極佳的 RAG 資料庫之一。

### 為什麼選擇 Qdrant？
- ⚡ **高效能與支援混合檢索**：原生支援 Dense（密集）、Sparse（稀疏）與混合檢索，並針對 Payload 過濾做了深度優化。
- 🖥️ **內建圖形化 Web Dashboard**：不用寫程式，在瀏覽器就能直接建立集合、查看切塊後的原文、編輯或刪除單筆資料。
- ☁️ **免費雲端＋地端無痛切換**：Qdrant Cloud 提供 **1 GB RAM / 0.5 vCPU / 4 GB 磁碟**的免費方案（免綁信用卡）；日後若想改成 [Docker 地端自架](../Qdrant_Docker設定/README.md)，n8n 工作流也完全不用改，只需切換憑證即可互通。

### Qdrant 的四層管理架構

```mermaid
graph LR
    A["👤 Account<br/>（Qdrant Cloud 帳號）"] --> B["☁️ Cluster<br/>（資料庫叢集主機）"]
    B --> C["🗂️ Collection<br/>（集合：類似資料表）"]
    C --> D["📍 Point<br/>（資料點：ID + Vector + Payload）"]
```

> 💡 Qdrant 沒有 Pinecone 的 Namespace 概念，而是直接用不同的 **Collection（集合）** 來區隔不同專案的知識庫（例如 `handbook`、`menu`、`repair-faq`）。

---

## 二、註冊 Qdrant Cloud 與建立 Cluster（叢集）

1. **註冊帳號**：前往 [Qdrant Cloud 官方網站](https://cloud.qdrant.io/)，點選 **Sign up**（可用 Google 或 GitHub 帳號直接登入）。
2. **建立免費叢集**：登入後點選左側 **Clusters** ➔ 建立 Free Cluster：
   - **Plan**：選 **Free**（0 元方案，免填信用卡）
   - **Name**：例如 `n8n-course`
   - **Cloud Provider / Region**：建議選離台灣較近的區域，例如 **Seoul**（`ap-northeast-2`）、**Tokyo**（`ap-northeast-1`）或 **Singapore**（`ap-southeast-1`）
3. **保存連線資訊**：進入建好的 Cluster 頁面後，取得以下兩項資訊（第三章設定 n8n 憑證會用到）：
   - **Endpoint**：在 **`Overview`** 分頁上方（或右下角 **`Use the API`** 卡片）複製 **Endpoint**（例如 `https://xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.ap-northeast-2-0.aws.cloud.qdrant.io`）。
   - **API Key**：點選上方的 **`API Keys`** 分頁（或左側選單 **`Access Management`**）建立並複製金鑰（**只會顯示一次，請妥善保存**）。

> ⚠️ **免費叢集休眠與刪除規則**：
> - 若**連續 7 天沒有任何讀寫活動，叢集會自動進入休眠（Suspend）**；休眠超過 3 週（合計 **4 週無活動**）會被永久刪除。
> - 若隔週上課發現連不上，只要登入 Qdrant Cloud 控制台將叢集重新啟動（**Resume**）即可，資料仍會保留。

---

## 三、進入圖形化介面（Cluster Web Dashboard）

在 Cluster 頁面的右側 **`Access the Cluster`** 卡片中，點選 **`Manage Collections`**（或 **`Access Cluster`**），即可進入叢集的 Web Dashboard：
- 若畫面要求驗證，請點右上角**鑰匙圖示**，貼上剛才建立的 **API Key**。
- 左側選單最常用的兩個功能：
  1. **`Collections`**：圖形化管理集合，建立／刪除 Collection、瀏覽與管理每筆切塊資料。
  2. **`Console`**：內建 REST API 測試台，適合進階批次建置或一次清空整個集合。

---

## 四、Collection 管理：建立、建立索引與刪除

### 📌 課程所需 Collection 規格對照表

| 對應範例 | Collection 名稱 | 向量維度 (`size`) | 距離公式 (`distance`) | 額外設定 |
| :---: | :---: | :---: | :---: | :--- |
| 範例 05 員工手冊問答 | `handbook` | `3072` | `Cosine` | — |
| 範例 06 餐廳菜單推薦 | `menu` | `3072` | `Cosine` | **必須建立 `metadata.素食` 的 `keyword` Payload Index** |
| 範例 07 維修客服回覆 | `repair-faq` | `3072` | `Cosine` | — |

> ⚠️ **為什麼 `size` 一定要設成 `3072`？**
> 本章統一使用 `models/gemini-embedding-001`（原生輸出 3072 維）。**Collection 建立後維度不能修改**；若設錯維度，寫入或查詢會報 `400 Bad Request`，只能刪除 Collection 重建。

### 1. 建立 Collection（圖形介面操作）

1. 在 Web Dashboard 左側點選 **`Collections`**。
2. 點選右上角的 **`+ Create Collection`** 按鈕。
3. 依序填入設定並送出（範例 05～07 請依序建立 `handbook`、`menu`、`repair-faq`）：
   - **Collection Name**：輸入集合名稱（例如 `handbook`）
   - **Vector Size**：輸入 `3072`
   - **Distance**：選擇 `Cosine`
4. 點選 **Create** 即完成建立。

### 2. 建立 Payload Index（範例 06 `menu` 必做）

Qdrant Cloud 預設開啟 **Strict Mode（嚴格模式）**。若工作流會透過 Metadata 過濾資料（例如範例 06 過濾 `metadata.素食`），必須先替該欄位建立 Payload Index，否則查詢時會報錯 `Index required but not found for "metadata.素食"`。

- **在 Web UI 管理索引**：點進集合後的 **`Info`** 分頁可檢視／管理已建立的 Payload Schema 索引；若資料已經匯入，也可在 **`Points`** 分頁把滑鼠移到任一 Payload 欄位旁，點擊索引圖示直接建立。
- **在匯入資料前先建好索引**：由於範例 06 需在匯入前就準備好 `metadata.素食` 索引，最快速的做法是使用下方折疊區的 **`Console` 指令**一鍵建立！

### 3. 刪除整個 Collection（圖形介面操作）

若不小心把向量維度設錯，或某份知識庫已完全廢棄：
1. 回到左側 **`Collections`** 列表。
2. 找到要刪除的 Collection，點選右側的 **垃圾桶（Delete）** 圖示。
3. 依照提示輸入 Collection 名稱確認，即可連同設定與所有資料一併刪除。

<details>
<summary>⚡ <strong>進階快捷方式：使用 Console 一次建好所有 Collection 與 Payload Index（可選）</strong></summary>

如果您想一次建立完範例 05～07 所需的 3 個 Collection 與範例 06 的 `metadata.素食` 索引，可以點選左側 **`Console`**，貼上以下四段指令並依序點擊每段上方的 **▶（Run）**：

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

每段執行後回傳 `{"result": true, "status": "ok"}` 即代表建立成功；切回左側 **`Collections`** 應可看到 `handbook`、`menu`、`repair-faq` 三個集合。

</details>

---

## 五、資料點（Points）的管理：檢視、更新與刪除

把文件或菜單寫入 Qdrant 後，您可以隨時在圖形介面檢查與維護內容。

### 1. 檢視資料（查看切塊與 Payload）
1. 點選左側 **`Collections`** ➔ 點進目標集合（例如 `handbook`）。
2. 切換到 **`Points`** 分頁，就能看到每一筆資料的 **ID**、切塊後的**原文內容**與 **`metadata` 標籤**，非常適合用來檢查 RAG 的切塊效果是否理想。

### 2. 更新資料（Update / Upsert）
- **情況 A：只想修改標籤屬性（Payload Metadata）**  
  在 **`Points`** 分頁中展開單筆資料的 Payload，即可直接檢視或編輯欄位內容（不影響原本的向量）。
- **情況 B：文件文字內容改版（必須重算向量）**  
  > ⚠️ **重要觀念**：直接手動修改文字 Payload **不會自動重新計算向量**！  
  > 若員工手冊或菜單的文字內容有更新，請務必「**先清空舊資料，再由 n8n 重新上傳文件**」（或使用相同 Point ID 進行 Upsert），讓 `models/gemini-embedding-001` 重新生成對應的新向量。

### 3. 刪除資料（單筆刪除 vs 清空整個集合）
- **刪除單筆資料（Web UI）**：在 **`Points`** 分頁找到該筆資料，直接點擊該列旁的 **垃圾桶圖示** 即可刪除。
- **清空整個集合的資料（重新上傳文件前使用）**：  
  n8n 內建的 Qdrant 節點沒有「上傳前自動清空」的開關。為了避免新舊版本文件混在一起，建議比較以下兩種清空方式：

| 做法 | 保留 `3072` 維度與索引設定？ | 適用情境 |
| :--- | :---: | :--- |
| **清空集合所有資料點**（推薦） | ✅ **會保留**，不用重建 | 員工手冊、菜單或 FAQ 改版，準備重新上傳 |
| **刪除整個 Collection** | ❌ **全部刪除**，須重建 | 維度設錯、換 Embedding 模型，或不再使用該集合 |

<details>
<summary>🧹 <strong>如何「清空集合所有資料點」而不破壞設定？（點此展開 Console 指令）</strong></summary>

前往左側 **`Console`**，貼上並執行以下指令（以 `handbook` 為例；若是範例 06 或 07，將網址中的 `handbook` 換成 `menu` 或 `repair-faq` 即可）：

```http
POST collections/handbook/points/delete
{
  "filter": {}
}
```

執行後只會清空裡面的資料筆數，原本設好的 `3072` 維度與 Payload Index 都會完整保留。

</details>

---

| ⬅️ 上一章 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [📖 第一章：向量資料庫核心觀念](./01_向量資料庫核心觀念.md) | [🏠 Qdrant 設定總覽](./README.md) | [🔐 第三章：n8n 連線與憑證設定](./03_n8n連線與憑證設定.md) |
