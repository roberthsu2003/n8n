📍 **學習進度**：[🏠 階段一總覽](../README.md) ➔ [基礎範例 3（情緒分流）](./README.md) ➔ **整合 Qdrant RAG 版** ➔ [範例 4（RAG 版）](../Text_Classifier/RAG整合版.md)

---

# 😊 範例 3（整合 Qdrant RAG 版）：Sentiment Analysis ＋ 客訴查條款安撫

在 [基礎版 Sentiment Analysis](./README.md) 中，負面客訴分支只是用固定字串發送警報，無法針對顧客抱怨的具體條款（例如保固期、進水收費）給出有憑有據的回應草稿。

本範例將 **Sentiment Analysis（情緒分析）** 的原生三路輸出直接接上 **向量資料庫（Qdrant）** 的 **`repair-faq` 集合**：正面留言快速致謝、中立詢問自動查常見問答（FAQ）解答、負面客訴則自動撈出真實保固條款，同時產出「主管緊急告警」與「同理心安撫草稿」。

![範例 3（RAG 整合版）：Sentiment Analysis ＋ Qdrant 保固條款客訴處理](./images/Sentiment_Analysis_RAG.svg)

---

## 📦 一、前置資料與共用知識庫準備

本工作流直接共用 **`repair-faq`** 集合（與進階實戰的「維修中心客服信自動回覆」同一份 FAQ 資料，**上傳一次，範例 3、範例 4 與範例 07 全部共用**）：

1. 在 Qdrant 建立 `repair-faq` 集合（`size: 3072`、`distance: "Cosine"`）。
2. 前往 [**範例 07：維修中心客服信自動回覆**](../../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md)，執行流程 A 的上傳表單，將 [`快修通維修服務FAQ.md`](../../向量資料庫與RAG/07_維修中心客服信自動回覆/快修通維修服務FAQ.md) 寫入 `repair-faq` 集合。
3. 設定 **OpenRouter API**（`meta-llama/llama-3.3-70b-instruct:free`）與 **Google Gemini**（`models/gemini-embedding-001`）憑證。

---

## 📥 二、下載工作流程

- 🚀 [**下載整合版工作流：Sentiment_Analysis_RAG.json**](./Sentiment_Analysis_RAG.json)

---

## 🧩 三、三路分流與 RAG 資源最佳化設計

| 情緒分支 | 輸出端口 | 是否查詢 Qdrant | 處理邏輯與商業價值 |
| :--- | :---: | :---: | :--- |
| 🟢 **正面（Positive）** | Output 0 | ❌ 省下額度 | 顧客滿意度高，不需查條款，直接發放感謝訊息與配件 9 折券 |
| ⚪ **中立（Neutral）** | Output 1 | ✅ 查 `repair-faq` | 常見於價格與營業時間詢問，撈出對應 FAQ 後由模型直接生成標準回覆 |
| 🔴 **負面（Negative）** | Output 2 | ✅ 查 `repair-faq` | 撈出「90 天保固範圍」與「人為進水除外」等條文，產出**主管內部告警摘要**＋**同理心安撫草稿**，避免客服亂承諾免費維修 |

---

## 🧪 四、測試題庫（請替換「模擬維修顧客來信」的 `review_text` 體驗三路分流）

| 測試情緒 | 測試文字（`review_text`） | 預期走入分支與輸出 |
| :---: | :--- | :--- |
| 🔴 **Negative**（預設） | `上個月才在你們這邊換完手機螢幕，結果這禮拜觸控又失靈！而且昨天不小心碰到一點水，聽朋友說進水還要額外收費，品質也太差了吧，請立刻給我交代！` | Output 2：引用「更換零件享 **90 天**保固，但**進水屬人為損壞不在保固內**」條款，同時產出安撫回覆與主管告警 |
| ⚪ **Neutral** | `請問送修前需要先把手機資料備份嗎？台北市有提供到府收送服務嗎？` | Output 1：引用 FAQ 回答「須備份並關閉尋找裝置；雙北筆電平板免費到府收送，手機可超商寄件」 |
| 🟢 **Positive** | `今天現場換電池只花一小時就修好了，工程師解說超仔細，大推！` | Output 0：立即產出好評感謝訊息，不消耗 Embedding 與生成模型額度 |

---

## 🤖 五、AI 賦能延伸實作（附提詞）

<details>
<summary>👉 點擊展開可直接複製給 AI 助理的提詞</summary>

> 💡 **任務目標**：負面客訴產出主管告警後，自動透過 Telegram 通知店長，並在 Gmail 建立待審核的安撫回覆草稿。

```text
請幫我擴充「Sentiment_Analysis_RAG」工作流程的 Negative 分支：
1. 在「Basic LLM Chain（客訴安撫草稿與主管告警）」之後：
   - 串接 Telegram 節點，立即將 AI 產出的「主管內部告警摘要」推播給客服主管。
   - 同時串接 Gmail 節點（Draft ➔ Create），將安撫回覆草稿存成寄給 {{ $('模擬維修顧客來信').item.json.customer_email }} 的草稿信件，由真人確認後寄出。
請幫我建立節點並完成連線！
```
</details>

---

| ⬅️ 上一頁 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [📄 範例 3 基礎版（情緒分流）](./README.md) | [🟢 階段一總覽](../README.md) | [📄 範例 4（RAG 版）：Text Classifier ＋ 多部門派工查 FAQ](../Text_Classifier/RAG整合版.md) |
