[AI 教學總覽](../../README.md) › [基礎 AI 節點總覽](../README.md) › **範例 6／6 · 記憶體知識庫問答**

# 基礎範例 6：Question &amp; Answer Chain（記憶體知識庫問答）

**檔案**　[工作流程](./Question_and_Answer_Chain.json) · [信用卡權益說明](./信用卡權益說明.txt)

本課用《信用卡權益說明.txt》練習 **檢索增強生成（RAG）**。工作流程先找出相關條文，再交給模型回答。

> **知識庫暫存在 n8n 記憶體。** 寫入和查詢都使用 **記憶體向量庫（Simple Vector Store）**。重新啟動 n8n 後，向量庫會清空。原始文字已預載於「載入信用卡權益說明」節點，再按一次 `Execute workflow` 就會重建向量庫並執行問答。這個範例只需 OpenRouter 和 Gemini 憑證，無須設定 Qdrant。

---

## 🧭 一、核心觀念：什麼是檢索增強生成（RAG）？

把檢索增強生成想成開書作答。問到「尊榮卡次年刷多少可以免年費？」時，流程先從手冊找出最多 5 個最相關的片段，再交給 **大型語言模型（LLM）** 組織答案。可以用本頁測試題核對免年費門檻、回饋上限，以及模型遇到手冊未載明的問題時怎麼回答。

---

## 🏗️ 二、工作流程架構（寫入與查詢）

在 n8n 中，標準問答鏈由 **「寫入端（建立知識庫）」** 與 **「查詢端（檢索與回答）」** 兩條路線組成：

![範例 6 基礎版：Question & Answer Chain（記憶體向量庫 RAG 入門）](./images/Question_and_Answer_Chain_architecture.svg)

| 畫布節點 | 在這份範例的工作 |
| :--- | :--- |
| 寫入向量資料庫（`Insert`） | 讀取手冊全文，切成片段，再用 Gemini 生成嵌入向量（Embeddings），存入 n8n 記憶體。 |
| 記憶體向量庫（`Retrieve`） | 使用同一個記憶體鍵（`Memory Key`）找到剛寫入的資料，透過檢索器（Vector Store Retriever）把最相關的片段交給問答鏈。 |

---

## 🔌 四、畫布插槽連線指南（常見紅燈與斷點排查）

| 斷點現象 | 原因說明 | 正確接法 |
| :--- | :--- | :--- |
| 🔴 **問答鏈底部 `Retriever *` 亮紅燈** | 問答鏈需要檢索器 | 先接 `Vector Store Retriever`（`topK: 5`），再從其底部連至 `In-Memory Vector Store`（節點類型為 `Simple Vector Store`）。 |
| 查詢時沒有可用的知識片段 | 寫入端尚未執行，或兩端使用了不同的記憶體鍵 | 從起點執行完整工作流程，確認兩個向量庫節點採用相同的 `Memory Key`。 |
| 🔴 **資料載入器底部 `Text Splitter *` 亮紅燈** | 長文本必須經過文本切片器分割才能計算向量 | 接上 **`Recursive Character Text Splitter`**（`Chunk Size: 600`、`Chunk Overlap: 120`） |
| 🔴 **模型或嵌入節點亮紅燈** | 尚未選取對應的 API 憑證 | 聊天模型選取 **`OpenRouter API`**；嵌入模型選取 **`Google Gemini`** |
| 🔴 **`The value "string" is not supported!`** | 預設資料載入器型別誤選為 `string` | 將 `Type of Data` 改選為 **`JSON`**，`JSON Mode` 選 `Expression` 並填入 `={{ $json.policy_text }}` |

---

## 🧩 五、模型與向量維度配置說明

本範例採用與全課程一致的免費免綁信用卡組合：

1. **聊天語言模型**：**OpenRouter 免費模型**（`OpenAI Chat Model` 節點）
   - **Model ID**：`meta-llama/llama-3.3-70b-instruct:free`
   - **Base URL**：`https://openrouter.ai/api/v1`
   - **Temperature**：`0.1`（降低隨機性，確保金額與天數精準）
2. **向量嵌入模型**：**`Embeddings Google Gemini`**
   - **Model Name**：`models/gemini-embedding-001`（原生輸出 **`3072` 維**向量）
   - **鐵則**：寫入端與查詢端必須連接**同一顆嵌入節點**，確保向量空間維度完全對齊。

> 本範例的嵌入模型輸出 3072 維向量。記憶體向量庫直接存入這些向量，匯入工作流程後即可練習。

---

<a name="六測試題庫對應信用卡權益說明txt防幻覺驗證"></a>

## 🎯 六、測試題庫（對應《信用卡權益說明.txt》防幻覺驗證）

工作流已預設帶入第 1 題，您也可以將以下題目貼到「模擬卡友提問」節點的 `user_question` 欄位測試：

### 🌟 預設測試題（開箱即測）
- 💬 **提問**：`尊榮現金回饋卡的年費是多少？次年刷多少可以免年費？海外消費現金回饋有幾趴，每月上限是多少？`
- 🎯 **標準答案**：
  - 年費：正卡 **3,000 元**、附卡 **1,500 元**；首年免年費，次年刷滿 **12 萬**免年費（第 1.1 節）。
  - 海外消費回饋：**2.5%**（含 1.5% 國外交易手續費），海外每月最高回饋 **2,000 元**（第 3.1 節）。

### 🧪 延伸 5 道防幻覺測試題

| 題號 | 測試問題（`user_question`） | 標準答案與規章依據 |
| :---: | :--- | :--- |
| 1 | `紅利點數卡的點數會過期嗎？如果想把點數換成星宇航空哩程，幾點可以換 1 哩？` | **永久有效**；星宇航空 **2.5 點 ＝ 1 哩**（長榮與華航為 3 點 ＝ 1 哩）（第 2.3～2.4 節） |
| 2 | `請問用信用卡分 12 期買手機，一般分期手續費率是多少？如果我提前還清，未到期的手續費會退還嗎？` | 一般分 12 期手續費率為 **7.5%**（每期 0.63%）；提前還清**未到期手續費不退還**（第 4.1、4.3 節） |
| 3 | `出國刷這張卡買機票，如果班機延誤 8 小時可以理賠多少？行李延誤幾小時才有賠？` | 延誤 8 小時理賠 **6,000 元**（每 4 小時 3,000 元，上限 9,000 元）；行李抵達後延誤 **6 小時**未送達理賠 **5,000 元**（第 5.1～5.2 節） |
| 4 | `在桃園機場使用機場貴賓室有限制次數嗎？機場接送一年有幾次，最晚要幾天前預約？` | 桃園／松山／小港機場貴賓室**不限次數**（全球 1,000+ 貴賓室每年 8 次）；尊榮卡機場接送每年 **4 次**，須於出發前 **3 天**預約（第 6.1 節） |
| 5 | `（🔥 防幻覺考驗）請問這張信用卡刷卡可以累積比特幣回饋嗎？另外在北極圈有沒有免費極光接送服務？` | **均未載明**：AI 必須誠實回答「目前信用卡權益說明中未載明這項資訊，建議撥打 24 小時客服專線 `02-8888-9999` 洽詢」 |

---

<a name="run-workflow"></a>

## ⚙️ 七、設定與執行步驟

1. **匯入流程**：下載 `Question_and_Answer_Chain.json` 並匯入 n8n 畫布。
2. **綁定憑證**：
   - **OpenRouter 免費模型** ➔ 選取您的 `OpenRouter API` 憑證。
   - **Embeddings Google Gemini** ➔ 選取您的 `Google Gemini` 憑證。
3. 點擊畫布下方的 **Execute workflow**，讓流程依序完成寫入和查詢。重新啟動 n8n 後，再從起點執行一次。
4. 打開「整理與輸出政策解答」節點，將 `rag_answer` 與上方題庫的預設題答案核對。

---

## 🤖 八、AI 賦能延伸實作（附提詞）

<details>
<summary>👉 點擊展開可直接複製給 AI 助理的提詞</summary>

> 💡 **任務目標**：在現有問答流程後方加入未命中轉人工客服告警機制。

```text
請幫我擴充目前的「Question_and_Answer_Chain」工作流程：
1. 在「整理與輸出政策解答」後方新增一個 IF 條件判斷節點。
2. 判斷條件：若 {{ $json.rag_answer }} 包含「未載明」或「02-8888-9999」，代表規章沒有涵蓋卡友問題。
3. 走 True 分支時，串接 Gmail 節點寄送一封「需要人工確認之卡友疑問」通知給客服主管，內文附上卡友提問 {{ $('模擬卡友提問').item.json.user_question }}。
請幫我建立節點並完成連線！
```
</details>

<details>
<summary>相關設定與文件</summary>

- [n8n 節點說明](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstoreinmemory#vector-store-data-isnt-persistent)
- [OpenRouter 整合與設定指南](../../../openrouter/README.md)
- [Google Gemini 憑證設定](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md)

</details>

← [範例 5 長文摘要](../Summarization_Chain/README.md) · [基礎 AI 節點總覽](../README.md) · [選做 LINE 智慧客服](../Question_and_Answer_Chain_應用1/README.md) · [進入 Qdrant 版信用卡問答](../../向量資料庫與RAG/01_信用卡知識庫問答/README.md) →
