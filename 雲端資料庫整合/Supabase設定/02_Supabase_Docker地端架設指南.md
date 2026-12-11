📍 **學習進度**：[🏠 總覽](./README.md) ➔ [1️⃣ 雲端免費版註冊與連線](./01_Supabase雲端註冊與連線設定.md) ➔ **2️⃣ Docker 地端自架** ➔ [3️⃣ 建表腳本與中文命名](./03_建表腳本與中文命名規範.md)

---

# 🐳 第二章：Supabase Docker 地端自架與 n8n 連線指南

如果您不想受限於 Supabase 免費專案 **7 天未使用自動暫停**的規則，或希望把測試與企業資料完全留在自己的電腦／內網伺服器，可以透過官方的 **Docker Compose** 設定檔在本機架設完整的 Supabase。架設完成後同樣擁有網頁版 **Supabase Studio（Table Editor / SQL Editor）** 與完整的 **Data API／PostgreSQL**，**範例 01～04 與 07 工作流不用改寫任何邏輯，只需切換憑證就能無痛互通！**

> 🎯 **本章學習目標**
> - 看懂 Supabase Docker 自架架構與主要連接埠（`8000`、`5432`、`6543`）的用途
> - 使用官方腳本自動產生安全金鑰並設定 `.env` 環境變數
> - 成功啟動所有容器並登入本機 **Supabase Studio**（`http://localhost:8000`）
> - 區分本機與 Docker 容器內的連線位址，正確建立 n8n 的地端 **Postgres** 與 **Supabase API** 憑證

---

## 一、架構原理與服務埠對照

與單一容器的資料庫不同，完整的 Supabase 是由 **API Gateway（Kong / Envoy）**、**Studio**、**PostgREST**、**Supavisor 連線池**與 **PostgreSQL** 等多個服務組成的堆疊：

![Supabase Docker 地端自架架構與 n8n 連線埠對照](./images/supabase_docker_architecture.svg)

| 連接埠 | 背後服務 | 對應用途 |
| :---: | :--- | :--- |
| **`8000`** | API Gateway（Kong / Envoy） | 統一 HTTP 入口：瀏覽器開啟 **Supabase Studio**（`http://localhost:8000`），以及 n8n **Supabase 節點**連線 `/rest/v1/` Data API |
| **`5432`** | Supavisor（Session 模式） | n8n **Postgres 節點**、DBeaver 與一般桌面資料庫工具的標準連線埠 |
| **`6543`** | Supavisor（Transaction 模式） | 供高併發、短連線的應用程式或 Serverless 函式使用 |

---

## 二、前置準備與硬體建議

1. 🐳 **已安裝 Docker 與 Git**：若尚未安裝 Docker，請先參考 [Docker 安裝指南](../../docker安裝/README.md)。
2. ⚡ **已安裝本機版 n8n**（Docker 或 npm）：可參考 [n8n 獨立容器安裝與啟動](../../n8n簡介與安裝/README.md) 或 [n8n + ngrok 容器化整合方案](../../n8n_ngrok/README.md)。
3. 💻 **硬體資源需求**：Supabase Docker 會同時啟動十多個微服務容器，建議電腦至少保留 **4 GB 以上可用記憶體**（使用 Docker Desktop 者建議於設定中分配 **6～8 GB RAM**）與 **10 GB 以上硬碟空間**。

> ⚠️ **注意（n8n Cloud 用戶）**：若您使用的是 **n8n Cloud（官方雲端版）**，雲端伺服器無法直接連入您電腦本機的 `localhost`，請改用 [☁️ 第一章：Supabase 雲端免費版設定](./01_Supabase雲端註冊與連線設定.md)。
>
> 💡 **只想跑範例 02～04、07，需要那麼多個容器嗎？**
> 如果您完全不跑範例 01（不需 HTTP Data API），也不需要網頁版 Table Editor，也可單純啟動一個官方 `postgres` 容器來執行 SQL；但若希望獲得**與課堂完全一致的圖形化操作介面、SQL Editor，以及跑通全部範例 01～04 與 07**，建議依照本章完整架設 Supabase Docker。

---

## 三、步驟 1：取得官方 Docker 設定檔

在工作目錄下執行以下指令，下載 Supabase 官方倉庫中的 Docker 設定檔並複製 `.env.example`：

```bash
# 1. 淺層複製官方倉庫（只取最新版本檔案，速度最快）
git clone --depth 1 https://github.com/supabase/supabase

# 2. 建立獨立的專案資料夾並複製 Docker 設定檔
mkdir supabase-project
cp -rf supabase/docker/* supabase-project
cp supabase/docker/.env.example supabase-project/.env

# 3. 進入工作資料夾
cd supabase-project
```

<details>
<summary>🪟 <strong>Windows PowerShell 使用者請點此展開對應指令</strong></summary>

```powershell
git clone --depth 1 https://github.com/supabase/supabase
New-Item -ItemType Directory -Force -Path supabase-project
Copy-Item -Path "supabase\docker\*" -Destination "supabase-project" -Recurse -Force
Copy-Item -Path "supabase\docker\.env.example" -Destination "supabase-project\.env" -Force
Set-Location supabase-project
```

</details>

---

## 四、步驟 2：產生安全金鑰與設定 `.env`

`.env.example` 內含官方預設的示範密碼與測試金鑰，啟動前必須先產生專屬於您的安全金鑰。官方在 `utils/` 資料夾內已準備好自動更新腳本：

```bash
# 1. 自動產生 POSTGRES_PASSWORD、JWT_SECRET、ANON_KEY、SERVICE_ROLE_KEY 等基礎金鑰
sh utils/generate-keys.sh --update-env

# 2. 若目錄內包含新版腳本，一併產生新版 Publishable / Secret Key（沒有此檔可略過）
if [ -f utils/add-new-auth-keys.sh ]; then
  sh utils/add-new-auth-keys.sh --update-env
fi
```

> 🪟 **Windows 提醒**：`.sh` 為 Shell 腳本，請使用安裝 Git 時附帶的 **Git Bash** 或 **WSL2** 終端機進入 `supabase-project` 資料夾執行上述指令。

執行完畢後，請打開 `.env` 檔案檢視並記下以下關鍵欄位（同時建議修改 Studio 登入帳號密碼）：

| `.env` 變數名稱 | 說明與預設值 | 之後哪裡會用到？ |
| :--- | :--- | :--- |
| **`POSTGRES_PASSWORD`** | 已由腳本自動產生隨機高強度密碼 | n8n **Postgres 節點**與 **DBeaver** 連線密碼 |
| **`DASHBOARD_USERNAME`** | Studio 網頁控制台帳號（預設常為 `supabase`） | 登入 `http://localhost:8000` 時使用（建議自行修改） |
| **`DASHBOARD_PASSWORD`** | Studio 網頁控制台密碼 | 登入 `http://localhost:8000` 時使用（**強烈建議修改預設值**） |
| **`POOLER_TENANT_ID`** | Supavisor 租戶代碼（預設為 `your-tenant-id`） | n8n **Postgres 節點**的 User 必須寫成 `postgres.<POOLER_TENANT_ID>` |
| **`SERVICE_ROLE_KEY`** | 擁有最高權限的後端 JWT 金鑰（若執行過 `add-new-auth-keys.sh` 亦會有 `SUPABASE_SECRET_KEY`） | n8n **Supabase 節點（API 憑證）** 的 Secret Key |
| **`KONG_HTTP_PORT`** | API Gateway 對外埠號（預設 `8000`） | Studio 與 Data API 的連線埠號 |
| **`POSTGRES_PORT`** | Supavisor Session 模式埠號（預設 `5432`） | Postgres 節點與 DBeaver 的連線埠號 |

> 🔒 **資安提醒**：以上設定若僅供本機開發與上課練習已足夠安全；若您是部署在公開雲端主機（VPS），務必修改所有預設密碼、將 `8000` 僅綁定在 `127.0.0.1` 並透過反向代理加上 HTTPS，切勿將 `5432` 埠或未加密的 Studio 直接暴露於公網。

---

## 五、步驟 3：啟動 Supabase 並驗證 Studio

1. **拉取映像檔並在背景啟動所有容器**：

```bash
docker compose pull
docker compose up -d
```

2. **檢查所有服務狀態**：

```bash
docker compose ps
```

確認核心服務（如 `supabase-db`、`supabase-kong`、`supabase-studio`、`supabase-rest`、`supabase-pooler`）狀態皆為 **`healthy`** 或 **`running`**。

3. **開啟本機 Supabase Studio**：
   - 瀏覽器前往 **`http://localhost:8000`**
   - 輸入 `.env` 內的 `DASHBOARD_USERNAME` 與 `DASHBOARD_PASSWORD` 登入
   - 成功進入後，左側即可看到與雲端版相同的 **Table Editor** 與 **SQL Editor**！

---

## 六、步驟 4：在 n8n 建立地端 Supabase 憑證

雲端版與地端 Docker 版在 n8n 憑證欄位上有幾個關鍵差異，請先對照下表：

| 設定項目 | ☁️ Supabase 雲端免費版 | 🐳 Supabase Docker 地端自架版 |
| :--- | :--- | :--- |
| **Postgres Host** | `aws-0-....pooler.supabase.com` | `host.docker.internal`（Docker n8n）或 `localhost`（本機 npm） |
| **Postgres User** | `postgres.<專案代碼>` | `postgres.<POOLER_TENANT_ID>`（預設 `postgres.your-tenant-id`） |
| **Postgres SSL** | **`Require`**（並開 Ignore SSL Issues） | **`Disable`** |
| **Supabase API Host** | `https://<專案代碼>.supabase.co` | `http://host.docker.internal:8000`（Docker n8n）或 `http://localhost:8000`（本機 npm） |
| **Supabase Secret Key** | 控制台取得的 `sb_secret_...` | `.env` 中的 `SERVICE_ROLE_KEY`（或新版 `SUPABASE_SECRET_KEY`） |

### 憑證 A：Postgres（範例 02、03、04、07 與 DBeaver 使用）

1. 在 n8n 左側選單點選 **Credentials** ➔ **Add Credential** ➔ 搜尋 **Postgres**。
2. 依照您執行 **n8n 的方式** 填入 **Host**：

| n8n 執行環境 | Host 填寫方式 | 說明 |
| :--- | :--- | :--- |
| **本機直接執行（npm / npx）或 DBeaver** | `localhost` | 與 Supabase 容器在同一台主機，直接連 `localhost` |
| **獨立 Docker 容器（macOS / Windows）** | `host.docker.internal` | Docker 容器內的 `localhost` 是容器自己，須透過此位址連回宿主機 |
| **獨立 Docker 容器（Linux / 樹莓派）** | `host.docker.internal` | ⚠️ 啟動 n8n 容器時須加上 `--add-host=host.docker.internal:host-gateway`（詳見 [n8n 獨立容器安裝](../../n8n簡介與安裝/README.md)） |

3. 其餘欄位依序填寫：
   - **Database**：`postgres`
   - **User**：`postgres.<POOLER_TENANT_ID>`（若未改 `.env`，預設為 **`postgres.your-tenant-id`**）
   - **Password**：填入 `.env` 中的 **`POSTGRES_PASSWORD`**
   - **Port**：`5432`
   - **SSL**：選擇 **`Disable`**（⚠️ 非常重要！本機 Docker 預設無 SSL，選 `Require` 會連線失敗）
4. 憑證名稱建議取為 `Supabase Docker Postgres`，點 **Save**，出現 `Connection tested successfully` 即完成！

### 憑證 B：Supabase API（範例 01 使用）

1. 在 n8n 點選 **Add Credential** ➔ 搜尋 **Supabase**，驗證方式保持 **Secret Key**。
2. 填寫以下欄位：
   - **Host**：
     - 若 n8n 跑在本機（npm / npx）：`http://localhost:8000`
     - 若 n8n 跑在 Docker 容器：`http://host.docker.internal:8000`
     - ⚠️ **結尾不要加上 `/rest/v1` 或 `/rest/v1/`**，保留到 `:8000` 即可。
   - **Secret Key**（舊版 n8n 顯示為 Service Role Secret）：貼上 `.env` 中的 **`SERVICE_ROLE_KEY`**（若執行過 `add-new-auth-keys.sh` 且 n8n 支援新版金鑰，亦可填入 `SUPABASE_SECRET_KEY`）。
3. 憑證名稱建議取為 `Supabase Docker API`，點 **Save**，出現 `Connection tested successfully` 即完成！

> 💡 **無痛切換範例**：所有範例 01～04 與 07 匯入後，只要把節點上的 Credential 切換成上述的 `Supabase Docker API` 或 `Supabase Docker Postgres`，即可在本機離線／不休眠環境完整執行！

---

## 七、日常維運、資料備份與完整重置

<details>
<summary>🛠️ <strong>展開查看常用維運、備份與重置指令</strong></summary>

### 1. 暫停與重新啟動（不遺失資料）

```bash
# 暫停所有容器（保留容器與資料）
docker compose stop

# 重新喚醒啟動
docker compose start

# 停止並移除容器（volumes/db/data 資料仍保留）
docker compose down
```

### 2. 修改 `.env` 後重新套用設定

```bash
docker compose up -d --force-recreate
```

### 3. 查看特定容器即時日誌

```bash
docker compose logs -f db
docker compose logs -f studio
```

### 4. 備份與還原 PostgreSQL 資料庫

```bash
# 匯出整個資料庫為 SQL 備份檔
docker compose exec db pg_dump -U postgres postgres > supabase_backup.sql

# 從備份檔還原
cat supabase_backup.sql | docker compose exec -T db psql -U postgres -d postgres
```

### 5. 完整重置所有資料（回到剛安裝完的空白狀態）

> 🚨 **警告**：此操作會清空所有自建資料表、測試資料與儲存檔案，執行前請務必確認已備份重要資料！

```bash
# 使用官方附帶的重置腳本（會停止容器並清除 volumes 資料夾內容）
sh reset.sh
```

</details>

---

## 八、常見問題排錯

| 問題現象 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| **`The server does not support SSL connections`** | Postgres 憑證的 SSL 沿用了雲端版的 `Require` | 將 n8n Postgres 憑證的 **SSL** 改為 **`Disable`** |
| **`ECONNREFUSED 127.0.0.1:5432` 或 `:8000`** | n8n 跑在 Docker 容器內，Host 卻填了 `localhost` | 將 Host 改為 `host.docker.internal`（Linux 須加 `--add-host` 參數） |
| **`Tenant or user not found`** | User 只填了 `postgres`，漏掉 `.POOLER_TENANT_ID` | 對照 `.env` 的 `POOLER_TENANT_ID`，將 User 填寫為 `postgres.your-tenant-id` |
| **Port 5432 / 8000 衝突啟動失敗** | 電腦本機已安裝其他 PostgreSQL 或服務佔用埠號 | 修改 `.env` 的 `POSTGRES_PORT`（如 `54322`）或 `KONG_HTTP_PORT`（如 `8001`），並執行 `docker compose up -d --force-recreate` |
| **部分容器不斷 Restarting（unhealthy）** | 記憶體配額不足，或未執行 `generate-keys.sh` 導致 `.env` 金鑰缺漏 | 確認 Docker 記憶體配額（建議 6～8 GB），並確認 `.env` 內金鑰皆已正確產生 |
| **Studio 網頁帳密登入失敗** | 修改過 `.env` 的 `DASHBOARD_USERNAME`/`PASSWORD` 但未重建容器 | 執行 `docker compose up -d --force-recreate` 讓新環境變數生效 |

---

| ⬅️ 上一頁 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [☁️ 第一章：雲端免費版設定](./01_Supabase雲端註冊與連線設定.md) | [🏠 回總覽](./README.md) | [📜 第三章：建表腳本與中文命名](./03_建表腳本與中文命名規範.md) |
