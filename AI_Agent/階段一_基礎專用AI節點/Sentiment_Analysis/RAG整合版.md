📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **Qdrant 延伸 3／5 · 情緒分流＋保固條文**<br>
⬅️ **上一步**：[延伸 2 菜單素食篩選](../Information_Extractor/RAG整合版.md)

---

# Qdrant 延伸 3：依情緒分流並引用保固條文（Sentiment Analysis）

基礎範例 3 的負面分支只會送出固定的警報文字，沒辦法針對顧客抱怨的條款（例如保固期、進水收費）給出有根據的回覆。

本範例把 **Sentiment Analysis** 的三路輸出接上 **向量資料庫（Qdrant）** 的 `repair-faq` 集合：正面留言快速致謝；中立詢問自動查常見問答（FAQ）回答；負面客訴則撈出真實保固條文，同時產出「主管緊急告警」與「同理心安撫草稿」。

### 🎯 本範例功能

- ✅ **共用 `repair-faq` 集合**：上傳一次，延伸 3、延伸 4 與 Qdrant 範例 4 都能用
- ✅ **依情緒決定要不要檢索**：正面留言不查資料庫，省下模型額度
- ✅ **有憑有據的回覆**：負面客訴引用保固條文，避免客服亂承諾免費維修
- ✅ **雙重輸出**：主管內部告警摘要 ＋ 給顧客的安撫草稿

---

## ⚙️ 使用前準備

1. **建立 `repair-faq` 集合**：在 Qdrant 建立 `repair-faq`（`size: 3072`、`distance: Cosine`）。
2. **寫入維修常見問答**：到 [Qdrant 範例 4：維修中心客服信](../../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md) 執行流程 A 的上傳表單，把 [`快修通維修服務FAQ.md`](../../向量資料庫與RAG/07_維修中心客服信自動回覆/快修通維修服務FAQ.md) 寫入 `repair-faq`。
3. **建立憑證**：[OpenRouter API](../../../openrouter/README.md)（`meta-llama/llama-3.3-70b-instruct:free`）與 [Google Gemini](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)（`models/gemini-embedding-001`）。
4. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Sentiment_Analysis_RAG.json`](./Sentiment_Analysis_RAG.json)，並為各節點選好憑證。
5. **測試**：按下 **Execute Workflow**，預設的客訴會走 Negative 分支。

---

## 🚀 工作流程架構

![Qdrant 延伸 3：Sentiment Analysis ＋ Qdrant 保固條文客訴處理](./images/Sentiment_Analysis_RAG.svg)

### 節點說明（三路分流設計）

| 情緒分支 | 輸出端 | 查詢 Qdrant | 處理方式 |
| :--- | :---: | :---: | :--- |
| 🟢 **正面（Positive）** | 第 1 個 | ❌ 省下額度 | 不需要查條文，直接送出感謝訊息與配件 9 折券 |
| ⚪ **中立（Neutral）** | 第 2 個 | ✅ `repair-faq` | 多半是價格或營業時間詢問，撈出對應 FAQ 後產生標準回覆 |
| 🔴 **負面（Negative）** | 第 3 個 | ✅ `repair-faq` | 撈出「90 天保固範圍」「人為進水除外」等條文，產出 **主管內部告警摘要** 與 **同理心安撫草稿** |

---

## 🧪 測試題庫

替換「模擬維修顧客來信」節點的 `review_text`，體驗三路分流：

| 情緒 | 測試文字（`review_text`） | 預期分支與輸出 |
| :---: | :--- | :--- |
| 🔴 **Negative**（預設） | `上個月才在你們這邊換完手機螢幕，結果這禮拜觸控又失靈！而且昨天不小心碰到一點水，聽朋友說進水還要額外收費，品質也太差了吧，請立刻給我交代！` | 引用「更換零件享 **90 天** 保固，但 **進水屬人為損壞不在保固內**」，同時產出安撫回覆與主管告警 |
| ⚪ **Neutral** | `請問送修前需要先把手機資料備份嗎？台北市有提供到府收送服務嗎？` | 引用 FAQ：須備份並關閉尋找裝置；雙北筆電平板免費到府收送，手機可超商寄件 |
| 🟢 **Positive** | `今天現場換電池只花一小時就修好了，工程師解說超仔細，大推！` | 立即產出感謝訊息，不消耗嵌入與生成模型額度 |

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：負面客訴自動通知店長，並在 Gmail 建立待審核的安撫回覆草稿。

```text
請幫我擴充「Sentiment_Analysis_RAG」工作流程的 Negative 分支：
1. 在「Basic LLM Chain（客訴安撫草稿與主管告警）」之後：
   - 串接 Telegram 節點，立即將 AI 產出的「主管內部告警摘要」推播給客服主管。
   - 同時串接 Gmail 節點（Draft ➔ Create），將安撫回覆草稿存成寄給 {{ $('模擬維修顧客來信').item.json.customer_email }} 的草稿信件，由真人確認後寄出。
請幫我建立節點並完成連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Sentiment_Analysis_RAG.json)
- [📄 快修通維修服務 FAQ（知識文件）](../../向量資料庫與RAG/07_維修中心客服信自動回覆/快修通維修服務FAQ.md)
- [📘 基礎版：Sentiment Analysis](./README.md)
- [🔧 Qdrant 範例 4：維修中心客服信自動回覆](../../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [延伸 2 菜單素食篩選](../Information_Extractor/RAG整合版.md) | [🏠 基礎 AI 節點總覽](../README.md) | [延伸 4 意圖分類＋客服草稿](../Text_Classifier/RAG整合版.md) ➔ |
