📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **範例 6／6 · 記憶體知識庫問答**<br>
⬅️ **上一步**：[範例 5 長文摘要](../Summarization_Chain/README.md)

---

# 基礎範例 6：信用卡手冊知識庫問答（Question and Answer Chain）

把 **檢索增強生成（RAG）** 想成開書作答。問到「尊榮卡次年刷多少可以免年費？」時，流程先從《信用卡權益說明》找出最多 5 個最相關的片段，再交給 **大型語言模型（LLM）** 整理答案。

本範例的知識庫存在 n8n 記憶體中，只需要 OpenRouter 和 Google Gemini 憑證，**不用設定 Qdrant**。

### 🎯 本範例功能

- ✅ **預載信用卡手冊**：原文已放在「載入信用卡權益說明」節點，匯入就能執行
- ✅ **寫入知識庫**：切分手冊、生成嵌入向量（Embeddings），存進記憶體向量庫（Simple Vector Store）
- ✅ **檢索後回答**：檢索器（Vector Store Retriever）取出最相關的 5 個片段交給問答鏈
- ✅ **防幻覺測試題**：手冊沒寫的問題，AI 要誠實回答「未載明」

> ⚠️ **重新啟動 n8n 後知識庫會清空**：記憶體向量庫不會保存資料。再按一次 **Execute workflow** 就會重建並執行問答。想讓資料長期保存，請接著做 [Qdrant 版信用卡知識庫問答](../../向量資料庫與RAG/01_信用卡知識庫問答/README.md)。

---

<a name="run-workflow"></a>

## ⚙️ 使用前準備

1. **建立憑證**：完成 [OpenRouter 設定](../../../openrouter/README.md) 與 [Google Gemini 憑證](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。
2. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Question_and_Answer_Chain.json`](./Question_and_Answer_Chain.json)。
3. **選擇憑證**：
   - `OpenAI Chat Model`（OpenRouter 免費模型）➔ 選 `OpenRouter API`
   - `Embeddings Google Gemini` ➔ 選 `Google Gemini`
4. **測試**：按下畫布下方的 **Execute workflow**，流程會依序完成寫入與查詢。
5. **核對答案**：打開「整理與輸出政策解答」節點，把 `rag_answer` 和下方預設題的標準答案比對。

---

## 🚀 工作流程架構

問答流程分成 **寫入端（建立知識庫）** 與 **查詢端（檢索與回答）** 兩條路線，透過同一個記憶體鍵（`Memory Key`）串接：

![範例 6：Question and Answer Chain 記憶體向量庫架構](./images/Question_and_Answer_Chain_architecture.svg)

### 節點說明

#### 1. **寫入向量資料庫**（Simple Vector Store：Insert）

讀取手冊全文，用 `Recursive Character Text Splitter`（`Chunk Size: 600`、`Chunk Overlap: 120`）切成片段，再用 Gemini 生成嵌入向量，存進 n8n 記憶體。

#### 2. **記憶體向量庫**（Simple Vector Store：Retrieve）

使用和寫入端相同的 `Memory Key` 找到剛寫入的資料，透過 `Vector Store Retriever`（`topK: 5`）把最相關的片段交給問答鏈。

#### 3. **OpenAI Chat Model**（OpenRouter 免費模型）

| 設定 | 值 |
| :--- | :--- |
| **Model ID** | `meta-llama/llama-3.3-70b-instruct:free` |
| **Base URL** | `https://openrouter.ai/api/v1` |
| **Temperature** | `0.1`（降低隨機性，讓金額與天數更精準） |

#### 4. **Embeddings Google Gemini**（嵌入模型）

使用 `models/gemini-embedding-001`，輸出 `3072` 維向量。

> ⚠️ **寫入端與查詢端必須連接同一個嵌入模型節點**，向量的維度與空間才會一致。

---

<a name="六測試題庫對應信用卡權益說明txt防幻覺驗證"></a>

## 🧪 測試題庫

工作流已預設帶入第一題，也可以把下列題目貼到「模擬卡友提問」節點的 `user_question` 欄位測試。

**🌟 預設測試題**

- 💬 **提問**：`尊榮現金回饋卡的年費是多少？次年刷多少可以免年費？海外消費現金回饋有幾趴，每月上限是多少？`
- 🎯 **標準答案**：
  - 年費：正卡 **3,000 元**、附卡 **1,500 元**；首年免年費，次年刷滿 **12 萬** 免年費（第 1.1 節）
  - 海外消費回饋：**2.5%**（含 1.5% 國外交易手續費），海外每月最高回饋 **2,000 元**（第 3.1 節）

<details>
<summary>🧪 <strong>延伸 5 道防幻覺測試題</strong></summary>

| 題號 | 測試問題（`user_question`） | 標準答案與規章依據 |
| :---: | :--- | :--- |
| 1 | `紅利點數卡的點數會過期嗎？如果想把點數換成星宇航空哩程，幾點可以換 1 哩？` | **永久有效**；星宇航空 **2.5 點 ＝ 1 哩**（長榮與華航為 3 點 ＝ 1 哩）（第 2.3～2.4 節） |
| 2 | `請問用信用卡分 12 期買手機，一般分期手續費率是多少？如果我提前還清，未到期的手續費會退還嗎？` | 一般分 12 期手續費率為 **7.5%**（每期 0.63%）；提前還清 **未到期手續費不退還**（第 4.1、4.3 節） |
| 3 | `出國刷這張卡買機票，如果班機延誤 8 小時可以理賠多少？行李延誤幾小時才有賠？` | 延誤 8 小時理賠 **6,000 元**（每 4 小時 3,000 元，上限 9,000 元）；行李抵達後延誤 **6 小時** 未送達理賠 **5,000 元**（第 5.1～5.2 節） |
| 4 | `在桃園機場使用機場貴賓室有限制次數嗎？機場接送一年有幾次，最晚要幾天前預約？` | 桃園／松山／小港機場貴賓室 **不限次數**（全球 1,000+ 貴賓室每年 8 次）；尊榮卡機場接送每年 **4 次**，須於出發前 **3 天** 預約（第 6.1 節） |
| 5 | `（🔥 防幻覺考驗）請問這張信用卡刷卡可以累積比特幣回饋嗎？另外在北極圈有沒有免費極光接送服務？` | **均未載明**：AI 必須誠實回答「目前信用卡權益說明中未載明這項資訊，建議撥打 24 小時客服專線 `02-8888-9999` 洽詢」 |

</details>

---

## 🛠️ 常見問題排錯

| 錯誤訊息／狀況 | 原因 | 解決方式 |
| :--- | :--- | :--- |
| 🔴 問答鏈底部 `Retriever *` 亮紅燈 | 問答鏈需要檢索器 | 先接 `Vector Store Retriever`（`topK: 5`），再從它底部連到 `In-Memory Vector Store`（節點類型為 `Simple Vector Store`） |
| 查詢時沒有可用的知識片段 | 寫入端還沒執行，或兩端的記憶體鍵不同 | 從起點執行完整工作流程，確認兩個向量庫節點使用相同的 `Memory Key` |
| 🔴 資料載入器底部 `Text Splitter *` 亮紅燈 | 長文必須先切片才能計算向量 | 接上 `Recursive Character Text Splitter`（`Chunk Size: 600`、`Chunk Overlap: 120`） |
| 🔴 模型或嵌入節點亮紅燈 | 尚未選取憑證 | 聊天模型選 `OpenRouter API`；嵌入模型選 `Google Gemini` |
| 🔴 `The value "string" is not supported!` | 資料載入器型別誤選為 `string` | `Type of Data` 改為 `JSON`，`JSON Mode` 選 `Expression` 並填入 `={{ $json.policy_text }}` |
| 重新啟動 n8n 後問答沒有資料 | 記憶體向量庫重啟後清空 | 再按一次 **Execute workflow** 重建知識庫 |

---

## 🧠 學習重點

- **檢索增強生成（RAG）觀念**：先檢索相關條文，再讓模型根據條文回答
- **寫入端與查詢端**：兩條路線透過同一個 `Memory Key` 與同一個嵌入模型對齊
- **防幻覺驗證**：用手冊沒寫的問題，確認模型不會編造答案

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：手冊沒有答案時，自動通知人工客服。

```text
請幫我擴充目前的「Question_and_Answer_Chain」工作流程：
1. 在「整理與輸出政策解答」後方新增一個 IF 條件判斷節點。
2. 判斷條件：若 {{ $json.rag_answer }} 包含「未載明」或「02-8888-9999」，代表規章沒有涵蓋卡友問題。
3. 走 True 分支時，串接 Gmail 節點寄送一封「需要人工確認之卡友疑問」通知給客服主管，內文附上卡友提問 {{ $('模擬卡友提問').item.json.user_question }}。
請幫我建立節點並完成連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Question_and_Answer_Chain.json)
- [📄 信用卡權益說明（測試文件）](./信用卡權益說明.txt)
- [🔑 OpenRouter 整合與設定指南](../../../openrouter/README.md)
- [🔑 Google Gemini 憑證設定](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md)
- [📚 n8n 官方說明：記憶體向量庫的資料不會保存](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstoreinmemory#vector-store-data-isnt-persistent)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 5 長文摘要](../Summarization_Chain/README.md) | [🏠 基礎 AI 節點總覽](../README.md) | [選做 1 LINE 智慧客服](../Question_and_Answer_Chain_應用1/README.md) ➔<br>或 [範例 1 信用卡知識庫問答](../../向量資料庫與RAG/01_信用卡知識庫問答/README.md) ➔ |
