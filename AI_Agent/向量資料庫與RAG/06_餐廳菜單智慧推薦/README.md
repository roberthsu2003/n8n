📍 **學習進度**：[Qdrant 實作總覽](../README.md) ➔ **範例 2 餐廳菜單智慧推薦**

# Qdrant 範例 2：餐廳菜單智慧推薦

客人走進餐廳最常說的是：「有什麼推薦？」「我不吃辣」「我吃素」「我對花生過敏」「兩個人預算 500」。本範例把「巷弄食堂」的 40 道菜放進 **Qdrant Cloud**，每道菜都帶有分類、價格、辣度、素食、過敏原等**標籤（Metadata / Payload）**，做出一個懂得看菜單的點餐小幫手。

上一個範例是把「一整份文件」切塊；這個範例學的是**把表格資料（CSV）的每一列變成一筆向量**，並用 **Qdrant Payload Filter（Search Filter JSON）** 先篩選再搜尋。

### 🎯 本範例功能

- ✅ **CSV 一鍵上架**：上傳菜單 CSV，每道菜自動變成一筆向量
- ✅ **Metadata 標籤**：分類、價格、辣度、素食、過敏原跟著每道菜存進 Qdrant Payload
- ✅ **語意推薦**：「天氣好冷想吃熱的」也能找到鍋物和湯品
- ✅ **Payload Filter**：素食專用工具只會搜尋 `metadata.素食 = "是"` 的菜
- ✅ **預算計算**：AI 幫客人算總金額，不超過預算
- ✅ **過敏提醒**：排除含過敏原的菜色

---

## ⚙️ 使用前準備

> 🔗 **共用知識庫與模型切換提示**：
> - 完成本範例的 `menu` 集合建立與 `metadata.素食` 索引後，即可直接用於 [階段一範例 2：Information Extractor（整合 Qdrant RAG 版）](../../階段一_基礎專用AI節點/Information_Extractor/RAG整合版.md)！
> - 聊天模型預設為 Gemini，亦可替換為 [OpenRouter 免費模型](../../../openrouter/README.md)（`meta-llama/llama-3.3-70b-instruct:free`）。

1. **Qdrant 與 Gemini**：參考 [Qdrant Cloud 設定指南](../Qdrant設定/README.md) 與 [Gemini 與 Gmail 憑證設定](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md)（若使用本機 Docker，請看 [🐳 Qdrant Docker 安裝指南](../Qdrant_Docker設定/README.md)）。
2. **建立 `menu` Collection 與 Payload Index（必做！）**：
   在 Qdrant Cloud Cluster 頁面右側點選 **Manage Collections** ➔ 左側 **Console**（或本機 Dashboard 的 **Console**）執行以下指令（`size: 3072` 對應 `models/gemini-embedding-001`）：
   ```http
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
   ```
   > ⚠️ **Qdrant Cloud 預設啟用 Strict Mode**：一定要建立 `metadata.素食` 的 `keyword` Payload Index，否則使用 `search_vegetarian_menu` 過濾查詢時會報錯 `Index required but not found`。
3. **匯入工作流**：匯入 [`餐廳菜單智慧推薦.json`](./餐廳菜單智慧推薦.json)，Qdrant 節點選 **Qdrant** 憑證，Gemini 相關節點選 **Google Gemini** 憑證。
4. **菜單上架**：點兩下「上傳菜單 CSV」➔ **Test step**，上傳 [`巷弄食堂菜單.csv`](./巷弄食堂菜單.csv)。到 Cluster Dashboard 左側 **Collections** ➔ `menu`，應該可以看到 **40 筆**（Points）。
5. **開始點餐**：按 **Open chat**，試試：

| 客人說 | 預期 |
| :--- | :--- |
| 我不吃辣，想吃素，預算 250 有什麼推薦？ | 使用 `search_vegetarian_menu`；推薦辣度 0 的素食，例如番茄蔬菜燉飯、炸豆腐、玉米濃湯，總價 ≤ 250 |
| 我吃全素，有什麼主食？ | 排除番茄燉飯、青醬義大利麵（蛋奶素），推薦蔬食咖哩飯、三杯杏鮑菇飯、素食麻婆豆腐飯 |
| 天氣好冷，想吃熱呼呼的 | 語意搜尋找到麻油雞腿麵線、鍋物、湯品 |
| 我超愛吃辣，越辣越好 | 推薦辣度 3：川味紅油抄手、麻婆豆腐飯、麻辣鴨血豆腐鍋、口水雞 |
| 我對花生過敏，想吃點心和甜點 | 排除川味口水雞、花生湯圓，並提醒告知店員 |
| 兩個大人一個小孩，預算 600，幫我配一餐 | 主食 + 小菜 + 湯，計算總金額 |

> 🔬 **小實驗**：把 System Message 中「吃素時一定要用 search_vegetarian_menu」刪掉，再問「我吃素」，觀察 AI 是否推薦到葷食，體會 Metadata Filter 的價值。

---

## 📄 菜單資料

[`巷弄食堂菜單.csv`](./巷弄食堂菜單.csv)：40 道菜，欄位如下：

| 欄位 | 範例 | 說明 |
| :--- | :--- | :--- |
| `編號` | D01 | 菜色編號 |
| `菜名` | 招牌滷肉飯 | |
| `類別` | 主食 | 主食／鍋物／小菜／湯品／飲料／甜點 |
| `價格` | 60 | |
| `辣度` | 0 | 0 不辣、1 微辣、2 小辣、3 大辣 |
| `素食` | 否 | 是／否（「是」包含全素與蛋奶素，介紹中會註明） |
| `過敏原` | 大豆 | 用「、」分隔 |
| `介紹` | 手切五花肉以醬油、冰糖慢滷 6 小時… | 菜色介紹（語意搜尋主要靠這欄） |

---

## 🏷️ Metadata 與 Payload Filter

每道菜透過 n8n 的 Default Data Loader 存進 Qdrant 時，結構如下（Metadata 會自動包在 `payload.metadata` 裡面）：

```text
┌───────────────────────────── 一筆 Qdrant Point ──────────────────────┐
│ pageContent（轉成 3072 維向量，用來做語意搜尋）                           │
│   菜名：番茄蔬菜燉飯                                                   │
│   類別：主食  價格：190 元  辣度：0  素食：是  過敏原：乳製品             │
│   介紹：新鮮番茄熬煮醬汁，加入櫛瓜、甜椒、蘑菇與帕瑪森起司，屬蛋奶素。       │
├────────────────────────────────────────────────────────────────────┤
│ payload.metadata（不轉向量，用來精確篩選）                              │
│   編號: "D05"   菜名: "番茄蔬菜燉飯"   類別: "主食"   價格: "190"       │
│   辣度: "0"   素食: "是"   過敏原: "乳製品"                            │
└────────────────────────────────────────────────────────────────────┘
```

| 搜尋方式 | 運作 | 適合 |
| :--- | :--- | :--- |
| **語意搜尋** | 比對「意思」有多接近 | 「想吃熱的」「下飯的」「清爽的」 |
| **Payload Filter** | 先用 `metadata.<欄位>` **精確**篩選，再做語意搜尋 | 「一定要素食」這種不能出錯的條件 |

> 💡 為什麼素食要用 Filter？只靠語意搜尋，「素食」可能會找到「麻婆豆腐飯」（有豆腐，看起來很素），但它其實有豬絞肉。用 `metadata.素食 = "是"` 先過濾，就保證不會推薦到葷食。且因為欄位在 `payload.metadata` 下，Qdrant 的過濾鍵名必須寫成 **`metadata.素食`**。

---

## 🚀 工作流程架構

![範例 2 餐廳菜單智慧推薦的建庫與查詢流程](./images/workflow.svg)

### 節點說明

#### 流程 A：菜單上架

**1. 上傳菜單 CSV**（n8n Form Trigger）：接受 `.csv`

**2. 解析 CSV**（Extract from File：Extract From CSV）
- **Input Binary Field**：`={{ Object.keys($binary)[0] }}`（自動抓上傳檔案的欄位名稱）
- 輸出 40 筆資料，每筆是一道菜

**3. 寫入 Qdrant**（Qdrant Vector Store：Insert Documents）
- Qdrant Collection：`menu`
- **Options ➔ Collection Config**：設定 `size: 3072`、`distance: "Cosine"`（安全網）
- 💡 重新上架菜單前，請先到 Qdrant Console 執行 `POST collections/menu/points/delete`（Body：`{"filter": {}}`）清空舊菜單，再重新上傳 CSV。

**4. 每道菜一筆文件**（Default Data Loader）
- **Type of Data**：JSON
- **Mode**：Load Specific Data
- **Data**：把欄位組成一段文字（這段文字會被轉成向量）
  ```text
  菜名：{{ $json.菜名 }}
  類別：{{ $json.類別 }}
  價格：{{ $json.價格 }} 元
  辣度：{{ $json.辣度 }}（0 不辣～3 大辣）
  素食：{{ $json.素食 }}
  過敏原：{{ $json.過敏原 }}
  介紹：{{ $json.介紹 }}
  ```
- **Options ➔ Metadata**：`編號`、`菜名`、`類別`、`價格`、`辣度`、`素食`、`過敏原`（CSV 的欄位名稱直接當成 Metadata 名稱）
- 每道菜不到 200 字，不需要額外切塊，一道菜剛好一筆向量

**5. Gemini Embeddings（寫入）**：`models/gemini-embedding-001`（免費額度可用，原生輸出 3072 維）

#### 流程 B：點餐推薦

**6. 點餐推薦小幫手**（AI Agent）
System Message 重點：
- 客人提到吃素時**一定要用 `search_vegetarian_menu`**
- 不吃辣 ➔ 只推薦辣度 0；全素 ➔ 排除「蛋奶素」；過敏 ➔ 排除含該過敏原的菜並提醒告知店員
- 有預算時計算總金額，不可超過
- 推薦 2～4 道，每道寫菜名、價格、推薦理由

**7. Google Gemini Chat Model**：Temperature `0.5`（推薦語可以活潑一點）

**8. search_menu**（Qdrant Vector Store：Retrieve Documents (As Tool)）
- Qdrant Collection：`menu`，Limit：`8`

**9. search_vegetarian_menu**（Qdrant Vector Store：Retrieve Documents (As Tool)）
- Qdrant Collection：`menu`，Limit：`8`
- **Options ➔ Search Filter JSON**：
  ```json
  {
    "must": [
      {
        "key": "metadata.素食",
        "match": {
          "value": "是"
        }
      }
    ]
  }
  ```

---

## 📸 工作流程圖

<!-- 截圖請放在 ./images/餐廳菜單智慧推薦.png -->

---

## 📥 相關檔案下載

- [🚀 下載完整工作流 (JSON)](./餐廳菜單智慧推薦.json)
- [📄 菜單資料 (CSV)](./巷弄食堂菜單.csv)

---

**💡 進階應用**：
- 新增「不吃辣專用工具」：先替 `metadata.辣度` 建立 `keyword` Payload Index，再於 `Search Filter JSON` 設定 `metadata.辣度 = "0"`
- 把菜單放到 Google Sheets，店家改價格後自動重新上架
- 推薦完成後，用 Supabase 記錄客人點了什麼，累積「熱門推薦」資料

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：新增「不吃辣」專用工具，並把客人最後決定的點餐內容記錄到 Supabase。

**可直接複製給 AI 的提詞**：
```text
請幫我擴充「Qdrant 範例 2 餐廳菜單智慧推薦」工作流程：
1. 我會先在 Qdrant Console 對 menu 集合建立 metadata.辣度 的 keyword Payload Index。
2. 複製「search_vegetarian_menu」節點，命名為 search_mild_menu：
   - Options ➔ Search Filter JSON 改為過濾 metadata.辣度 等於 "0"（{"must": [{"key": "metadata.辣度", "match": {"value": "0"}}]}）。
   - 工具描述：「只搜尋完全不辣的菜色，客人說不吃辣、怕辣、帶小孩時使用」。
   - 連接同一個 Gemini Embeddings 與 AI Agent。
3. 新增一個 Postgres Tool 節點，命名為 save_order，讓 AI 在客人說「就點這些」時呼叫：
   - 執行 INSERT INTO 點餐紀錄 (點了哪些菜, 總金額, 備註) VALUES ($1, $2, $3)，參數由 $fromAI 提供。
   - 我會先在 Supabase 建立「點餐紀錄」資料表（編號, 點了哪些菜 text, 總金額 int, 備註 text, 建立時間），名稱都是中文。
4. 更新 AI Agent 的 System Message，說明兩個新工具的使用時機。
請幫我建立節點、設定參數並完成連線！
```
</details>

---

| ⬅️ 上一篇 | 🏠 回總覽 | 下一篇 ➔ |
| :--- | :---: | ---: |
| [範例 1 公司員工手冊問答機器人](../05_公司員工手冊問答機器人/README.md) | [Qdrant 實作總覽](../README.md) | [範例 3 維修中心客服信自動回覆](../07_維修中心客服信自動回覆/README.md) |
