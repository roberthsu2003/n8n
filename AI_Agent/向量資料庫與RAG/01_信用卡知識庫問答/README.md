[AI 教學總覽](../../README.md) › [Qdrant 總覽](../README.md) › **範例 1／4 · 信用卡知識庫問答**

# Qdrant 範例 1：信用卡知識庫問答

**檔案**　[工作流程](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/Question_and_Answer_Chain_RAG.json) · [信用卡權益說明](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/信用卡權益說明.txt)

用表單上傳信用卡權益手冊，將文件片段與向量寫入 Qdrant 的 `credit-card` 集合（Collection），再從 n8n 聊天視窗查詢條文。

![範例 1 的寫入和查詢流程，共用 Qdrant 的 credit-card 集合](../../階段一_基礎專用AI節點/Question_and_Answer_Chain/images/Question_and_Answer_Chain_RAG.svg)

## 準備集合與檔案

1. 在 Qdrant 建立集合 `credit-card`。向量維度設為 `3072`，距離公式選 `Cosine`。
2. 從頁首下載工作流程與 `信用卡權益說明.txt`，再將流程匯入 n8n。
3. 為兩個 Qdrant 節點選取同一組憑證。兩個嵌入模型（Embedding Model）節點使用 Google Gemini 憑證，聊天模型節點使用 OpenRouter 憑證。

## 寫入知識庫

1. 打開 n8n 的「上傳信用卡權益說明」節點，按 `Test step` 開啟表單，上傳 `信用卡權益說明.txt`。
2. 工作流程會切分文件、生成嵌入向量並寫入 `credit-card`。執行完成後，在 Qdrant 的 `Collections → credit-card → Points` 確認能看到資料。

> 若集合已存有同一版手冊，可直接進行下一步。重複上傳會新增相同的文件片段。

## 測試問答

回到 n8n 畫布，按 `Open chat` 逐題測試。檢索器（Vector Store Retriever）會從 `credit-card` 取出相關片段，供問答鏈使用。

| 可輸入的問題 | 核對內容 |
| :--- | :--- |
| 尊榮現金回饋卡次年刷多少可免年費？ | 次年刷滿 **12 萬元**，見手冊第 1.1 節。 |
| 這張信用卡有比特幣回饋嗎？ | 手冊未載明。確認答案沒有編造回饋條件。 |

只要 Qdrant 集合可連線，n8n 重啟後仍可查詢已寫入的資料。

<details>
<summary>相關設定與文件</summary>

- [Qdrant Cloud 設定](../Qdrant設定/README.md)
- [Qdrant Docker 設定](../Qdrant_Docker設定/README.md)
- [n8n 連線與憑證設定](../Qdrant設定/03_n8n連線與憑證設定.md)

</details>

← [Qdrant 前置設定](../README.md#qdrant-setup) · [Qdrant 實作總覽](../README.md) · [範例 2 公司員工手冊問答機器人](../05_公司員工手冊問答機器人/README.md) →
