📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../README.md) › **01 基礎 AI 節點**<br>
⬅️ **上一步**：[AI Agent 與 LLM 模型整合](../README.md)

---

# 🧩 01 基礎 AI 節點：從提示詞到知識庫問答

本章從一則顧客留言開始，先觀察模型如何產生文字、整理欄位，再看它如何把資料送到不同分支，最後把整份信用卡手冊放進知識庫，讓回答有條文可查。每個範例都附可直接匯入的工作流程與預載資料，匯入即可動手練習。

---

## 🔑 前置準備

1. [🔑 OpenRouter 憑證設定](../../openrouter/README.md)（範例 1～6 的聊天模型）
2. [🤖 Google Gemini 憑證設定](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)（範例 6 將文件轉成向量）

> 💡 匯入範例後，先用預載資料跑一次，再改一筆輸入，比對節點輸出的差異。

![從文字生成與資料抽取開始，接著練習情緒與意圖分流，最後處理長文摘要和記憶體知識庫問答。](./images/stage1_overview.svg)

---

## 📚 六個基礎範例

### 1. [翻譯顧客留言並擬定回覆（Basic LLM Chain）](./Basic_LLM_Chain/README.md)

英文顧客留言一次產出繁體中文翻譯、需求歸納與客服回覆草稿。

**學習重點**：
- 單向提示詞鏈與 AI 代理（AI Agent）的差異
- 用表達式把 `$json.欄位名稱` 帶入提示詞

---

### 2. [把口語訂單整理成結構化資料（Information Extractor）](./Information_Extractor/README.md)

把口語訂購留言整理成姓名、電話、地址和商品明細等欄位。

**學習重點**：
- 用 JSON 結構規格（JSON Schema）定義欄位型別
- 一次抽出多筆商品明細（巢狀陣列）

---

### 3. [依顧客情緒自動分流客訴（Sentiment Analysis）](./Sentiment_Analysis/README.md)

預載客訴走負面分支；換成稱讚留言後，比對亮起的路徑。

**學習重點**：
- 原生三路輸出，不用另外接 IF 節點
- 負面留言即時通報、正面好評觸發獎勵

---

### 4. [依信件意圖自動派工到各部門（Text Classifier）](./Text_Classifier/README.md)

預載的企業採購詢問會進入業務商機分支 `sales_lead`。

**學習重點**：
- 定義幾個類別就自動產生幾個輸出端
- 用 Description 劃分類別邊界，提高分類準確度

> **情緒和意圖怎麼分？** 情緒問的是「客人滿不滿意？」，意圖問的是「客人想請哪個部門處理什麼事？」同一封信可能帶著負面情緒，意圖卻是詢問帳務。

---

### 5. [長篇報告自動分塊摘要（Summarization Chain）](./Summarization_Chain/README.md)

長篇產業報告自動分塊，濃縮成核心結論、三大趨勢與行動建議。挑一項回頭和原文核對。

**學習重點**：
- 分塊（Chunking）與重疊（Overlap）如何突破上下文視窗上限
- 用提示詞指定摘要格式

---

### 6. [信用卡手冊知識庫問答（Question and Answer Chain）](./Question_and_Answer_Chain/README.md)

把信用卡手冊放進記憶體向量庫，對照手冊核對回答中的次年免年費門檻。

**學習重點**：
- 檢索增強生成（RAG）的寫入端與查詢端
- 用手冊沒寫的問題驗證 AI 不會編造

---

## 💬 完成信用卡問答後

| 選做練習 | 新增的能力 |
| :--- | :--- |
| [選做 1　LINE 信用卡智慧客服](./Question_and_Answer_Chain_應用1/README.md) | 從 LINE 收到問題，用同一份信用卡手冊回覆 |
| [選做 2　Google 雲端硬碟規章同步](./Question_and_Answer_Chain_應用2/README.md) | 從 Google 雲端硬碟載入最新規章，重建 LINE 客服使用的知識庫 |
| [Qdrant 版信用卡知識庫](../向量資料庫與RAG/01_信用卡知識庫問答/README.md) | 把向量改存到 Qdrant，n8n 重啟後仍可查詢 |

<details>
<summary>🔎 <strong>已建立 Qdrant 知識庫？回來練習把檢索接到基礎節點</strong></summary>

先完成對應的 Qdrant 範例並寫入文件，下列練習會直接讀取已建立的集合（Collection）：

| 延伸練習 | 使用的集合 |
| :--- | :--- |
| [延伸 1　檢索員工手冊並以雙語回答](./Basic_LLM_Chain/RAG整合版.md) | `handbook` |
| [延伸 2　抽取飲食條件後過濾菜單](./Information_Extractor/RAG整合版.md) | `menu` |
| [延伸 3　依情緒分流並引用保固條文](./Sentiment_Analysis/RAG整合版.md) | `repair-faq` |
| [延伸 4　依意圖分派專員起草客服回覆](./Text_Classifier/RAG整合版.md) | `repair-faq` |
| [延伸 5　依主題檢索並產生信用卡懶人包](./Summarization_Chain/RAG整合版.md) | `credit-card` |

</details>

---

## 🚀 快速開始

- 👉 **第一次練習**：[進入範例 1：翻譯顧客留言並擬定回覆 ➔](./Basic_LLM_Chain/README.md)
- 👉 **已會基本節點，想做知識庫問答**：[進入範例 6：信用卡手冊知識庫問答 ➔](./Question_and_Answer_Chain/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [AI Agent 與 LLM 模型整合](../README.md) | [🏠 AI Agent 與 LLM 模型整合](../README.md) | [範例 1 基礎提示詞](./Basic_LLM_Chain/README.md) ➔ |
