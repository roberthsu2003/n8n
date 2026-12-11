# 🐳 Qdrant Docker 地端安裝與 n8n 連線指南

如果您不想受限於 Qdrant Cloud 免費叢集 **7 天未活動自動休眠**的規則，或者因為資安考量希望把公司文件與向量資料完全留在自己的電腦／內網伺服器，可以透過 **Docker** 在本機一鍵架設 Qdrant，完全免費、沒有容量休眠限制，還內建圖形化 Web Dashboard 可以即時查看切塊內容！

## 目錄

- [Qdrant Cloud vs Qdrant Docker 怎麼選？](#-qdrant-cloud-vs-qdrant-docker-怎麼選)
- [運作架構原理](#docker-architecture)
- [前置準備](#-前置準備)
- [方式一：使用 docker run 快速啟動（最簡單）](#-方式一使用-docker-run-快速啟動最簡單)
- [方式二：使用 Docker Compose 管理（推薦與 n8n 整合）](#-方式二使用-docker-compose-管理推薦與-n8n-整合)
- [驗證安裝與使用內建 Web Dashboard](#️-驗證安裝與使用內建-web-dashboard)
- [建立 3072 維 Collection（對應 gemini-embedding-001）](#docker-create-collection)
- [在 n8n 建立地端 Qdrant 憑證（關鍵連線網址對照）](#-在-n8n-建立地端-qdrant-憑證關鍵連線網址對照)
- [版本更新、資料備份與完整重置](#-版本更新資料備份與完整重置)
- [常見問題排錯](#️-常見問題排錯)

---

## 🌟 Qdrant Cloud vs Qdrant Docker 怎麼選？

| 比較項目 | ☁️ Qdrant Cloud（免費版） | 🐳 Qdrant Docker（地端自架） |
| :--- | :--- | :--- |
| **安裝難度** | ✅ 免安裝，註冊即可用 | 需先安裝 Docker Desktop / Docker Engine |
| **費用與資源** | 免費 1 GB RAM / 4 GB 空間 | 完全免費，取決於本機硬體空間 |
| **休眠規則** | ⚠️ 連續 7 天未使用休眠，滿 4 週刪除 | ✅ **7x24 永久不休眠** |
| **資料隱私** | 向量與原文存於雲端機房 | ✅ **資料完全留在本機／內網** |
| **Web Dashboard** | 雲端控制台 | ✅ 內建 `http://localhost:6333/dashboard` |
| **適用情境** | 課堂快速練習、n8n Cloud 用戶 | 長期專案、企業內部知識庫、自架 Docker n8n 用戶 |

> 💡 **切換零成本**：Qdrant 範例 1～3 使用相同版本的 Qdrant API，只要在 n8n 把 Qdrant 節點的憑證從 `Qdrant` 切換為 `Qdrant Docker`，工作流完全不用修改就能無痛切換！

---

<a name="docker-architecture"></a>

## 🏗️ 運作架構原理

Qdrant 容器啟動後會同時開啟兩個連接埠，並把向量與 Metadata 持久化保存在 `qdrant_storage` 資料卷（Volume）中：

```mermaid
graph LR
    N8N["n8n 工作流"] -->|"REST API (Port 6333)<br/>http://host.docker.internal:6333 或 http://qdrant:6333"| QD["🐳 Qdrant 容器<br/>(6333: REST / Dashboard<br/>6334: gRPC)"]
    QD <--> VOL[("💾 qdrant_storage<br/>持久化 Volume")]
    BROWSER["💻 本機瀏覽器"] -->|"http://localhost:6333/dashboard"| QD
```

---

## 📋 前置準備

1. 🐳 **已安裝 Docker**：若尚未安裝，請先參考 [Docker 安裝指南](../../../docker安裝/README.md)。
2. ⚡ **已安裝本機版 n8n**（Docker 或 npm）：可參考 [n8n 獨立容器安裝與啟動](../../../n8n簡介與安裝/README.md) 或 [n8n + ngrok 容器化整合方案](../../../n8n_ngrok/README.md)。

> ⚠️ **注意**：若您使用的是 **n8n Cloud（官方雲端版）**，雲端伺服器無法直接連入您電腦本機的 `localhost`，請直接使用 [Qdrant Cloud 設定指南](../Qdrant設定/README.md)，或另外透過 Cloudflare Tunnel 暴露內網（不建議新手直接對外開放資料庫）。

---

## 🚀 方式一：使用 docker run 快速啟動（最簡單）

### 步驟 1：建立資料持久化資料卷 (Volume)

先建立獨立的 Docker Volume，確保之後刪除或更新 Qdrant 容器時，已經匯入的向量知識庫不會消失：

```bash
docker volume create qdrant_storage
```

### 步驟 2：啟動 Qdrant 容器

> ⚠️ **指令語法提醒**：macOS / Linux 終端機使用反斜線 `\` 換行（`\` 前保留一個空格，後面不可有字元）；若使用 **Windows PowerShell**，請改用反引號 `` ` `` 換行，或直接寫成同一行。

#### 情境 A：本機個人練習版（不設 API Key，最快）

```bash
docker run -d \
  --name qdrant \
  --restart always \
  -p 6333:6333 \
  -p 6334:6334 \
  -v qdrant_storage:/qdrant/storage \
  qdrant/qdrant
```

#### 情境 B：加上 API Key 保護版（推薦區域網路或多人共用環境）

若同一台主機有其他人可連線，建議透過 `-e QDRANT__SERVICE__API_KEY` 設定存取金鑰：

```bash
docker run -d \
  --name qdrant \
  --restart always \
  -p 6333:6333 \
  -p 6334:6334 \
  -e QDRANT__SERVICE__API_KEY=my-secret-qdrant-key \
  -v qdrant_storage:/qdrant/storage \
  qdrant/qdrant
```

---

## 🧩 方式二：使用 Docker Compose 管理（推薦與 n8n 整合）

如果您習慣用 `compose.yaml` 管理服務，可以建立獨立的 `compose.yaml`，或是直接把 Qdrant 加進現有的 n8n Docker Compose 檔案中。

### 選項 A：獨立啟動 Qdrant

建立資料夾並新增 `compose.yaml`：

```yaml
services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: always
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - qdrant_storage:/qdrant/storage
    # 若需要啟用 API Key 保護，取消下方註解並自行修改金鑰：
    # environment:
    #   - QDRANT__SERVICE__API_KEY=my-secret-qdrant-key

volumes:
  qdrant_storage:
```

常用管理指令：

```bash
# 背景啟動
docker compose up -d

# 查看即時日誌
docker compose logs -f qdrant

# 停止並移除容器（qdrant_storage 資料會保留）
docker compose down
```

### 選項 B：直接併入現有的 n8n `compose.yaml`

若您的 n8n 也是用 Docker Compose（例如 `n8n_ngrok` 或 `n8n_cloudflare`）啟動，只要在同一個 `compose.yaml` 補上 `qdrant` 服務與 `qdrant_storage` volume，兩個容器就會自動在同一個 Docker 虛擬網路裡，n8n 可直接用 **`http://qdrant:6333`** 連線！

---

## 🖥️ 驗證安裝與使用內建 Web Dashboard

1. **檢查容器狀態與健康檢查**：

```bash
docker ps | grep qdrant
curl http://localhost:6333/healthz
```

看到 `healthz check passed`（或狀態為 `Up`）即代表啟動成功。

2. **開啟內建 Web Dashboard**：
   在瀏覽器開啟 `http://localhost:6333/dashboard`：
   - **Collections**：點進去可以直接看到每一個切塊（Point）的原文內容 `pageContent`、向量數量與 `metadata` 標籤，是理解 RAG 切塊與檢索最好的畫面。
   - **Console**：內建 API 測試台，可直接貼上 REST 指令建立 Collection、建立索引或清空資料。

> 💡 若您有設定 `QDRANT__SERVICE__API_KEY`，進入 Dashboard 後請點選右上角鑰匙圖示輸入 API Key 才能查看 Collections。

---

<a name="docker-create-collection"></a>

## 🗂️ 建立 3072 維 Collection（對應 gemini-embedding-001）

打開 `http://localhost:6333/dashboard#/console`，依範例選擇指令。從範例 1 開始時，只需執行 `PUT collections/handbook`。範例 2 使用 `menu` 與附加資料索引，範例 3 使用 `repair-faq`。選做信用卡摘要時才需要 `credit-card`。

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

PUT collections/credit-card
{
  "vectors": {
    "size": 3072,
    "distance": "Cosine"
  }
}
```

> ⚠️ **注意**：地端 Docker 版 Qdrant 預設未強制開啟 Strict Mode，但仍強烈建議替Qdrant 範例 2 建立 `metadata.素食` 的 `keyword` Payload Index，除了能大幅加速過濾搜尋，也能確保設定與 Qdrant Cloud 完全一致。

---

## 🔐 在 n8n 建立地端 Qdrant 憑證（關鍵連線網址對照）

1. 在 n8n 左側選單點選 **Credentials** ➔ **Add Credential** ➔ 搜尋 **QdrantApi**（**Qdrant API**）。
2. 依照您啟動 **n8n 的方式**，填寫對應的 **Qdrant URL**：

| n8n 執行環境 | Qdrant URL 填寫方式 | 說明 |
| :--- | :--- | :--- |
| **本機直接執行（npm / npx）** | `http://localhost:6333` | n8n 與瀏覽器在同一台主機，可直接連 `localhost` |
| **獨立 Docker 容器（macOS / Windows）** | `http://host.docker.internal:6333` | 容器內的 `localhost` 是容器自己，必須用 `host.docker.internal` 連回宿主的 6333 埠 |
| **獨立 Docker 容器（Linux / Raspberry Pi）** | `http://host.docker.internal:6333` | ⚠️ 啟動 n8n 容器時必須有加上 `--add-host=host.docker.internal:host-gateway`（詳見 [n8n 獨立容器安裝](../../../n8n簡介與安裝/README.md)） |
| **與 Qdrant 在同一個 Docker Compose** | `http://qdrant:6333` | 直接透過 Compose 的服務名稱 `qdrant` 內部互通 |

3. **API Key**：
   - 若採用情境 A（未設環境變數），此欄**留空**即可。
   - 若採用情境 B（有設 `QDRANT__SERVICE__API_KEY`），填入相同的金鑰。
4. 憑證名稱改為 `Qdrant Docker`，點 **Save**，確認出現 `Connection tested successfully`。

連線完成後，前往 [範例 1 公司員工手冊問答機器人](../05_公司員工手冊問答機器人/README.md)，從上傳手冊開始。

> 💡 **想要 100% 完全離線、連 Google Gemini API 都不用嗎？**
> 本章範例預設採用 Google 免費的 `models/gemini-embedding-001`（3072 維）搭配 Qdrant；如果您想打造完全斷網也能跑的本地 RAG，可以參考 [Ollama 安裝指南](../../../ollama安裝/README.md)，改用本地 Embedding 模型（例如 `bge-m3`，1024 維），並把 Qdrant Collection 的 `size` 改建為對應維度即可！

---

## 🔄 版本更新、資料備份與完整重置

### 1. 升級 Qdrant 到最新版（資料不遺失）

```bash
docker stop qdrant
docker rm qdrant
docker pull qdrant/qdrant
# 再執行原本的 docker run 指令（掛載相同的 -v qdrant_storage:/qdrant/storage）
```

### 2. 清空單一集合的資料（保留 Collection 與維度設定）

在 Dashboard 的 **Console** 執行（以 `handbook` 為例）：

```http
POST collections/handbook/points/delete
{
  "filter": {}
}
```

### 3. 備份單一 Collection（Snapshot 快照）

在 Dashboard 的 **Console** 執行，或使用 `curl` 下載快照檔：

```bash
curl -X POST "http://localhost:6333/collections/handbook/snapshots"
```

### 4. 完整重置所有資料

> 🚨 **警告**：刪除 `qdrant_storage` Volume 會徹底清空所有 Collection 與向量資料！

```bash
docker stop qdrant
docker rm qdrant
docker volume rm qdrant_storage
docker volume create qdrant_storage
```

---

## ⚠️ 常見問題排錯

| 問題現象 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| **`ECONNREFUSED 127.0.0.1:6333`** | n8n 跑在 Docker 容器裡，但 Qdrant URL 填了 `localhost` | 將 Qdrant URL 改為 `http://host.docker.internal:6333`（若在同一個 Compose 則填 `http://qdrant:6333`） |
| **Linux / 樹莓派連不到 `host.docker.internal`** | 原生 Linux Docker 預設不會解析 `host.docker.internal` | 重建 n8n 容器時加上 `--add-host=host.docker.internal:host-gateway`，或改用 Docker Compose 同網路名稱 `http://qdrant:6333` |
| **Port 6333 is already allocated** | 6333 埠已被另一個 Qdrant 或其他程式佔用 | 用 `docker ps` 檢查是否已啟動過 Qdrant，或改用 `-p 16333:6333` |
| **重啟電腦後資料全部不見** | 啟動容器時忘記掛載 `-v qdrant_storage:/qdrant/storage` | 務必掛載 Volume 才能持久化儲存 |
| **401 / 403 Unauthorized** | 容器有設定 `QDRANT__SERVICE__API_KEY`，但 n8n 憑證或 Dashboard 未填或填錯 | 確認 n8n 憑證中的 API Key 與環境變數完全一致 |
| **400 Bad Request（維度錯誤）** | Collection 維度不是 `3072` | 確認使用 `models/gemini-embedding-001` 時，Collection 的 `vectors.size` 為 `3072` |
