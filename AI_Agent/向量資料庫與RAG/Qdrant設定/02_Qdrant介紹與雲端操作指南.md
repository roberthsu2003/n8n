📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [02 向量資料庫實作](../README.md) › [Qdrant Cloud 設定總覽](./README.md) › **第二章 · Qdrant 雲端操作**<br>
⬅️ **上一步**：[第一章 向量資料庫核心觀念](./01_向量資料庫核心觀念.md)

---

# ☁️ 第二章：註冊 Qdrant Cloud 並建立集合

> 🎯 **本章學習目標**
> - 認識 **Qdrant** 向量資料庫的特色與四層管理架構
> - 完成 **Qdrant Cloud** 免費帳號註冊與 **叢集（Cluster）** 建立
> - 學會透過 **網頁管理介面（Web Dashboard）** 建立與刪除 **集合（Collection）**
> - 學會**檢視、更新與刪除資料點（Points）**，並在需要時使用進階 **主控台（Console）** 快捷指令

---

## 一、認識 Qdrant：特色與核心架構

**Qdrant**（讀作 *quadrant*）是一套以 **Rust** 語言開發的開源高效能向量資料庫，也是目前與 n8n 整合度極佳的 **檢索增強生成（RAG）** 資料庫之一。

### 為什麼選擇 Qdrant？
- ⚡ **高效能與支援混合檢索**：原生支援 **密集向量（Dense）**、**稀疏向量（Sparse）** 與 **混合檢索（Hybrid / Mixed）**，並針對 **附加資料過濾（Payload Filter）** 做了深度優化。
- 🖥️ **內建網頁管理介面（Web Dashboard）**：不用寫程式，在瀏覽器就能直接建立集合、查看切塊後的原文、編輯或刪除單筆資料。
- ☁️ **免費雲端＋地端無痛切換**：Qdrant Cloud 提供 **1 GB RAM / 0.5 vCPU / 4 GB 磁碟**的免費方案（免綁信用卡）；日後若想改成 Docker 地端自架，n8n 工作流也完全不用改，只需切換憑證即可互通。

### Qdrant 的四層管理架構

![Qdrant 四層管理架構圖](./images/qdrant_hierarchy.svg)

> 以不同的 **集合（Collection）** 區隔知識庫。本章先建立範例 1 使用的 `credit-card`。

---

## 二、註冊 Qdrant Cloud 與建立叢集（Cluster）

1. **註冊帳號**：前往 Qdrant Cloud 官方網站，點選 **Sign up**（可用 Google 或 GitHub 帳號直接登入）。
2. **建立免費叢集（Cluster）**：登入後點選左側 **Clusters** ➔ 建立 Free Cluster：
   - **Plan**：選 **Free**（0 元方案，免填信用卡）
   - **Name**：例如 `n8n-course`
   - **Cloud Provider / Region**：建議選離台灣較近的區域，例如 **Seoul**（`ap-northeast-2`）、**Tokyo**（`ap-northeast-1`）或 **Singapore**（`ap-southeast-1`）
3. **保存連線資訊**：進入建好的叢集頁面後，取得以下兩項資訊（第三章設定 n8n 憑證會用到）：
   - **端點網址（Endpoint）**：在 **`Overview`** 分頁上方（或右下角 **`Use the API`** 卡片）複製 **Endpoint**（例如 `https://xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.ap-northeast-2-0.aws.cloud.qdrant.io`）。
   - **API 金鑰（API Key）**：點選上方的 **`API Keys`** 分頁（或左側選單 **`Access Management`**）建立並複製金鑰（**只會顯示一次，請妥善保存**）。

> ⚠️ **免費叢集休眠與刪除規則**：
> - 若**連續 7 天沒有任何讀寫活動，叢集會自動進入休眠（Suspend）**；休眠超過 3 週（合計 **4 週無活動**）會被永久刪除。
> - 若隔週上課發現連不上，只要登入 Qdrant Cloud 控制台將叢集重新啟動（**Resume**）即可，資料仍會保留。

---

## 三、進入網頁管理介面（Cluster Web Dashboard）

在叢集頁面的右側 **`Access the Cluster`** 卡片中，點選 **`Manage Collections`**（或 **`Access Cluster`**），即可進入叢集的網頁管理介面：
- 若畫面要求驗證，請點右上角**鑰匙圖示**，貼上剛才建立的 **API 金鑰（API Key）**。
- 左側選單最常用的兩個功能：
  1. **`Collections`**：圖形化管理集合，建立／刪除集合、瀏覽與管理每筆切塊資料。
  2. **`Console`**：內建 **REST API** 測試台（主控台），適合進階批次建置或一次清空整個集合。

---

## 四、集合（Collection）管理：建立實作集合與下載測試資料

依照下方步驟建立 `credit-card`。完成第三章的連線設定後，就能在範例 1 上傳 [`信用卡權益說明.txt`](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/信用卡權益說明.txt)（測試資料）並查詢。

### 📌 本章實作集合規格

| 實作集合（Collection）名稱 | 對應練習內容 | 向量維度 (`size`) | 距離公式 (`distance`) |
| :---: | :--- | :---: | :---: |
| **`credit-card`** | 信用卡知識庫問答 | `3072` | `Cosine` |

> ⚠️ **為什麼 `size` 一定要設成 `3072`？**  
> 本章統一使用 `models/gemini-embedding-001`（原生輸出 3072 維）。**集合（Collection）建立後維度不能修改**；若設錯維度，寫入或查詢會報 `400 Bad Request`，只能刪除集合重建。

### 1. 建立實作集合（圖形介面操作）

新版 **Qdrant Cloud** 會透過四個引導問題協助您建立集合，請先看懂整張圖的選型邏輯，再依序點擊設定：

![Qdrant Cloud 新版建立集合（Create Collection）精靈選型圖解](./images/qdrant_create_collection_wizard.svg)

1. 在網頁管理介面左側點選 **`Collections`** ➔ 點選右上角的 **`+ Create Collection`**。
2. **步驟一：`Name your collection`（命名集合）**
   - **填入值**：`credit-card`
   - **規則說明**：集合名稱在同一個叢集（Cluster）中必須唯一，且只能包含英文字母、數字、連字號（`-`）與底線（`_`），不可包含中文或空白。

3. **步驟二：`What's your use case?`（使用情境選擇）**
   - **請選擇**：**`Global search`**（全域搜尋）

   | 選項名稱 | 意義與運作方式 | 適用情境 | 本課選擇 |
   | :--- | :--- | :--- | :---: |
   | **`Global search`** | 對整座集合內的全部資料做語意搜尋，需要時也可搭配附加資料過濾（Payload Filter） | 企業規章手冊、常見問答（FAQ）、商品目錄搜尋 | ✅ **選這項** |
   | **`Multitenancy`** | 多租戶隔離架構，系統會要求先設定租戶識別欄位並啟用專屬索引，讓不同客戶只搜到自己的資料 | 多家企業共用的軟體即服務（SaaS）平台、每位會員各自獨立的私有對話紀錄 | ❌ 暫不需 |

4. **步驟三：`What to use for search?`（搜尋向量架構）**
   - **請選擇**：**`Simple Single embedding`**（單一密集向量）

   | 選項名稱 | 意義與運作方式 | 為什麼選／不選它？ | 本課選擇 |
   | :--- | :--- | :--- | :---: |
   | **`Simple Single embedding`** | 每筆資料點只建立「單一組未命名」的 **密集向量（Dense Vector）**，架構最單純 | **n8n 內建的 `Qdrant Vector Store` 節點預設就是寫入單一未命名密集向量**，選它才能直接免寫程式完美相容 | ✅ **選這項** |
   | **`Simple Hybrid Search`** | 同時建立 **密集向量（Dense）＋ 稀疏向量（Sparse）** 實現 **混合檢索（Hybrid Search）** | 需要自行在外部同時計算並傳入兩組向量；n8n 原生 Qdrant 節點目前只傳單一密集向量，直接選這項會導致節點寫入格式對不上 | ❌ 暫不需 |
   | **`Custom`** | 完全自訂架構，可手動命名多組向量（Named Vectors）、調整分片（Shards）或向量量化壓縮 | 適用於千萬筆級距大型叢集效能微調、或一張表同時存文字與圖片向量的進階開發 | ❌ 暫不需 |

5. **步驟四：`Vector configuration`（向量維度與距離公式）**
   - **`Choose dimensions`（向量維度）**：輸入 **`3072`**（與 Google `models/gemini-embedding-001` 原生輸出的數字數量完全一致）。
   - **`Choose metric`（相似度距離公式）**：選擇 **`Cosine`**（餘弦相似度）。

   | 距離公式（Metric） | 白話原理 | 適用情境 | 本課選擇 |
   | :--- | :--- | :--- | :---: |
   | **`Cosine`**（餘弦相似度） | 只比較兩組向量在空間中的「方向夾角」是否相近，不受文字長短或向量長度影響 | **絕大多數文字語意搜尋與 RAG 首選**（含 `gemini-embedding-001`） | ✅ **選這項** |
   | **`Dot`**（點積／內積） | 同時受向量「方向」與「長度（數值大小）」影響，計算速度略快 | 專為 Dot Product 最佳化或已完成單位長度正規化（Normalized）的模型 | ❌ 不選 |
   | **`Euclid`**（歐氏距離） | 計算空間中兩點的「直線距離」，距離越小越相似 | 影像特徵比對、空間座標或數值大小本身具物理意義的任務 | ❌ 不選 |
   | **`Manhattan`**（曼哈頓距離） | 沿座標軸垂直計算兩點絕對值差總和（如城市街區走路距離） | 特定高維度特徵工程或稀疏數值向量比對 | ❌ 不選 |

6. 確認無誤後點擊右下角 **`Continue`** 並完成建立（若出現總覽確認畫面直接按送出即可），您現在已經準備好進入第三章連線 n8n 了！

### 2. 刪除整個集合（集合建錯時使用）

若不小心把向量維度設成 `3072` 以外的數字：
1. 回到左側 **`Collections`** 列表。
2. 找到要刪除的集合，點選右側的 **垃圾桶（Delete）** 圖示。
3. 依照提示輸入集合名稱確認，即可刪除後重建正確的 `3072` 維集合。

<details>
<summary>其他集合與附加資料索引（Payload Index）</summary>

使用 **主控台（Console）** 時，依範例選擇對應的建立指令。範例 1 使用 `credit-card`，範例 2 使用 `handbook`，範例 3 使用 `menu`，範例 4 使用 `repair-faq`，範例 5 使用 `appliance-manuals`，範例 6 使用 `rental-guide`。

> ⚠️ **特別提醒**：實作範例 3（`menu`）與範例 5（`appliance-manuals`）時，因 Qdrant Cloud 預設開啟 **嚴格模式（Strict Mode）**，必須分別為 `metadata.素食`、`metadata.產品` 建立 `keyword` 附加資料索引（Payload Index），否則過濾查詢時會報錯 `Index required but not found`。

```http
PUT collections/credit-card
{
  "vectors": {
    "size": 3072,
    "distance": "Cosine"
  }
}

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

PUT collections/appliance-manuals
{
  "vectors": {
    "size": 3072,
    "distance": "Cosine"
  }
}

PUT collections/appliance-manuals/index
{
  "field_name": "metadata.產品",
  "field_schema": "keyword"
}

PUT collections/rental-guide
{
  "vectors": {
    "size": 3072,
    "distance": "Cosine"
  }
}
```

</details>

---

## 五、資料點（Points）的管理：檢視、更新與刪除

把文件或菜單寫入 Qdrant 後，您可以隨時在圖形介面檢查與維護內容。

### 1. 檢視資料（查看切塊與附加資料）
1. 點選左側 **`Collections`** ➔ 點進實作集合 `credit-card`。
2. 切換到 **`Points`** 分頁，就能看到每一筆資料的 **識別編號（`id`）**、切塊後的**原文內容**與 **`metadata` 標籤**，非常適合用來檢查 **檢索增強生成（RAG）** 的切塊效果是否理想。

### 2. 更新資料（更新／寫入更新，Update / Upsert）
- **情況 A：只想修改中繼資料（Metadata）標籤屬性**  
  在 **`Points`** 分頁中展開單筆資料的附加資料（`payload`），即可直接檢視或編輯欄位內容（不影響原本的向量）。
- **情況 B：文件文字內容改版（必須重算向量）**  
  > ⚠️ **重要觀念**：直接手動修改文字的 **附加資料（Payload）** 並**不會自動重新計算向量**！  
  > 若《信用卡權益說明.txt》或手冊的文字內容有更新，請務必「**先清空舊資料，再由 n8n 重新上傳文件**」（或使用相同資料點編號進行更新寫入 `Upsert`），讓 `models/gemini-embedding-001` 重新生成對應的新向量。

### 3. 刪除資料（單筆刪除 vs 清空整個集合）
- **刪除單筆資料（網頁介面）**：在 **`Points`** 分頁找到該筆資料，直接點擊該列旁的 **垃圾桶圖示** 即可刪除。
- **清空整個集合的資料（重新上傳文件前使用）**：  
  n8n 內建的 Qdrant 節點沒有「上傳前自動清空」的開關。為了避免新舊版本文件混在一起，建議比較以下兩種清空方式：

| 做法 | 保留 `3072` 維度與索引設定？ | 適用情境 |
| :--- | :---: | :--- |
| **清空集合所有資料點**（推薦） | ✅ **會保留**，不用重建 | 規章或手冊改版，準備重新上傳 |
| **刪除整個集合（Collection）** | ❌ **全部刪除**，須重建 | 維度設錯、換 **嵌入模型（Embedding Model）**，或不再使用該集合 |

<details>
<summary>🧹 <strong>如何「清空集合所有資料點」而不破壞設定？（點此展開 Console 指令）</strong></summary>

前往左側 **`Console`**，貼上並執行以下指令（以 `credit-card` 為例；若是其他集合，將網址中的 `credit-card` 換成對應集合名稱即可）：

```http
POST collections/credit-card/points/delete
{
  "filter": {}
}
```

執行後只會清空裡面的資料筆數，原本設好的 `3072` 維度與 **附加資料索引（Payload Index）** 都會完整保留。

</details>

---

## 🔗 相關設定與文件

- [Docker 地端自架](../Qdrant_Docker設定/README.md)
- [Qdrant Cloud 官方網站](https://cloud.qdrant.io/)
- [範例 1 信用卡知識庫問答](../01_信用卡知識庫問答/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [第一章 向量資料庫核心觀念](./01_向量資料庫核心觀念.md) | [🏠 Qdrant 設定總覽](./README.md) | [第三章 n8n 連線與憑證](./03_n8n連線與憑證設定.md) ➔ |
