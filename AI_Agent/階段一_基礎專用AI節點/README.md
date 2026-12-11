[🏠 AI 教學總覽](../README.md) · **01 基礎 AI 節點** · [02 向量資料庫實作](../向量資料庫與RAG/README.md)

# 基礎 AI 節點

從一則留言開始，先觀察模型如何產生文字、整理欄位，再看它如何把資料送到不同分支。最後把整份信用卡手冊放進知識庫，讓回答有條文可查。

## 🔑 前置準備

- 開啟 n8n 畫布，先完成 [OpenRouter 憑證設定](../../openrouter/README.md)。範例 6 還會用 [Google Gemini 憑證](../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)將文件轉成向量。
- 每個範例頁首都有工作流程檔。匯入後先用預載資料跑一次，再改一筆輸入，比對節點輸出。

![從文字生成與資料抽取開始，接著練習情緒與意圖分流，最後處理長文摘要和記憶體知識庫問答。](./images/stage1_overview.svg)

## 📚 六個基礎範例

| 範例 | 使用的 n8n 節點 | 跑完可以檢查什麼 |
| :--- | :--- | :--- |
| [1　基礎提示詞](./Basic_LLM_Chain/README.md) | `Basic LLM Chain` | 英文留言產出繁體中文翻譯和回覆草稿。 |
| [2　資料抽取](./Information_Extractor/README.md) | `Information Extractor` | 訂購留言被整理成姓名、電話、地址和商品明細等欄位。 |
| [3　情緒分流](./Sentiment_Analysis/README.md) | `Sentiment Analysis` | 預載客訴走負面分支。換成稱讚留言後，比對亮起的路徑。 |
| [4　意圖分類](./Text_Classifier/README.md) | `Text Classifier` | 預載的企業採購詢問進入業務商機分支 `sales_lead`。 |
| [5　長文摘要](./Summarization_Chain/README.md) | `Summarization Chain` | 摘要能帶出原報告的核心發現。挑一項回頭和原文核對。 |
| [6　記憶體知識庫問答](./Question_and_Answer_Chain/README.md) | `Question and Answer Chain` | 對照信用卡手冊，核對回答中的次年免年費門檻。 |

> **情緒和意圖怎麼分？** 情緒問的是「客人對服務滿不滿意？」意圖問的是「客人想請哪個部門處理什麼事？」同一封信可能帶著負面情緒，意圖則是詢問帳務。

## 💬 完成信用卡問答後

| 選做練習 | 新增的能力 |
| :--- | :--- |
| [應用 1　LINE 智慧客服](./Question_and_Answer_Chain_應用1/README.md) | 從 LINE 收到問題，用同一份信用卡手冊回覆。 |
| [應用 2　Google Drive 規章同步](./Question_and_Answer_Chain_應用2/README.md) | 從 Google 雲端硬碟載入最新規章，重新建立 LINE 客服使用的知識庫。 |
| [Qdrant 版信用卡知識庫](../向量資料庫與RAG/01_信用卡知識庫問答/README.md) | 將向量改存到 Qdrant。可在 n8n 重啟後查詢同一份已寫入的手冊。 |

<details>
<summary>已建立 Qdrant 知識庫？回來練習把檢索接到基礎節點</summary>

先完成對應的 Qdrant 範例並匯入文件。下列練習會直接讀取已建立的集合（Collection）。

- [基礎提示詞＋員工手冊檢索](./Basic_LLM_Chain/RAG整合版.md)使用 `handbook`。
- [資料抽取＋菜單篩選](./Information_Extractor/RAG整合版.md)使用 `menu`。
- [情緒分流＋客訴回覆](./Sentiment_Analysis/RAG整合版.md)與 [意圖分類＋客服草稿](./Text_Classifier/RAG整合版.md)使用 `repair-faq`。
- [長文摘要＋信用卡主題檢索](./Summarization_Chain/RAG整合版.md)使用 `credit-card`。

</details>

---

[🏠 回 AI 教學總覽](../README.md) · [開始範例 1 ➔](./Basic_LLM_Chain/README.md) · [前往 02 向量資料庫實作 ➔](../向量資料庫與RAG/README.md)
