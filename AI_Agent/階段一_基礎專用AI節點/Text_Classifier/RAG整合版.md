📍 **學習進度**：[🏠 階段一總覽](../README.md) ➔ [基礎範例 4（意圖分類）](./README.md) ➔ **整合 Qdrant RAG 版** ➔ [範例 5（RAG 版）](../Summarization_Chain/RAG整合版.md)

---

# 🏷️ 範例 4（整合 Qdrant RAG 版）：Text Classifier ＋ 專員角色 Qdrant FAQ 檢索

在 [基礎版 Text Classifier](./README.md) 中，我們學會利用 AI 動態路由把進線郵件分給不同部門，但每個部門只做了一句靜態文字回應。在真實客服系統裡，分類完意圖後，應由各部門依專屬知識庫直接起草專業回覆。

本範例示範「**意圖分類 ➔ 查詢詞強化（Query Enrichment）＋ 專員角色設定 ➔ 共用 Qdrant 知識庫檢索**」的優雅設計，且直接共用範例 3 與範例 07 的 **`repair-faq` 集合**，**不需重複上傳任何文件**！

![範例 4（RAG 整合版）：Text Classifier ＋ 專員角色 Qdrant FAQ 檢索](./images/Text_Classifier_RAG.svg)

---

## 📦 一、前置資料與共用知識庫準備

本工作流直接共用 **`repair-faq`** 集合：

1. 若您已在 [範例 3（RAG 版）](../Sentiment_Analysis/RAG整合版.md) 或 [範例 07：維修中心客服信自動回覆](../../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md) 上傳過 [`快修通維修服務FAQ.md`](../../向量資料庫與RAG/07_維修中心客服信自動回覆/快修通維修服務FAQ.md) 至 `repair-faq` 集合，即可**直接匯入測試，免再建庫**！
2. 準備 **OpenRouter API**（`meta-llama/llama-3.3-70b-instruct:free`）與 **Google Gemini**（`models/gemini-embedding-001`）憑證。

---

## 📥 二、下載工作流程

- 🚀 [**下載整合版工作流：Text_Classifier_RAG.json**](./Text_Classifier_RAG.json)

---

## 🧩 三、工作流程亮點：為什麼要多一層「設定專員角色」再匯流？

| 分類端口（Categories） | 設定專員角色 (`department_role`) | 查詢詞強化 (`rag_query`) | 後續處理 |
| :--- | :--- | :--- | :--- |
| **`warranty_inquiry`** | 保固服務專員 | `'保固規定與除外條款 ' + inquiry_message` | 匯流查詢 `repair-faq` ➔ 產出專業回覆 |
| **`pricing_and_time`** | 維修報價與交期專員 | `'維修價格與所需時間 ' + inquiry_message` | 匯流查詢 `repair-faq` ➔ 產出專業回覆 |
| **`shipping_and_process`** | 送修收件流程專員 | `'送修流程與寄送備份 ' + inquiry_message` | 匯流查詢 `repair-faq` ➔ 產出專業回覆 |
| **`other_inquiry`** | — | — | 不浪費向量查詢，直接寫入「轉人工客服待辦」 |

> 💡 **設計巧思**：畫布上不需要複製 3 顆一模一樣的 Qdrant 節點！只要讓 3 個前處理節點在整理好角色名稱與強化關鍵字後**匯流至同一顆 Qdrant 節點**，就能大幅簡化工作流維護成本。

---

## 🧪 四、測試題庫（請替換「模擬進線維修諮詢」的 `inquiry_message` 驗證）

| 預期分類端口 | 測試問題（`inquiry_message`） | 預期回覆重點 |
| :--- | :--- | :--- |
| `pricing_and_time` *(預設)* | `請問我的 iPhone 14 螢幕摔裂了，送修換螢幕大概要多少錢？需要留機幾天？現場等來得及嗎？` | 報出對應價格範圍，並說明手機螢幕更換約 **1 小時**可現場等候 |
| `warranty_inquiry` | `上個月換過零件，最近同一顆零件又怪怪的，這樣修有保固嗎？` | 說明更換零件享 **90 天保固**（限同一故障原因、非人為損壞），帶單據或報手機號碼即可免費複修 |
| `shipping_and_process` | `我在高雄想用宅配寄修手機，寄出前要注意什麼？` | 提醒氣泡紙包裝、附紙條寫姓名電話故障狀況、**備份並關閉尋找裝置**，修完寄回免運費 |
| `other_inquiry` | `我們公司想談 200 台公務機的年度維修外包合約，請提供窗口聯繫。` | 走第 4 路輸出，直接轉入人工客服待辦清單 |

---

## 🤖 五、AI 賦能延伸實作（附提詞）

<details>
<summary>👉 點擊展開可直接複製給 AI 助理的提詞</summary>

> 💡 **任務目標**：依分類自動建立對應的企業客服草稿，並為 `other_inquiry` 寄出內部通知給商務開發窗口。

```text
請幫我擴充「Text_Classifier_RAG」工作流程：
1. 在「Basic LLM Chain（依專員角色產出回覆）」之後，新增 Gmail 節點（Draft ➔ Create），收件人填入 {{ $json.sender_email }}，主旨為「Re: 快修通 3C 維修諮詢回覆（{{ $json.department_role }}）」。
2. 在「轉人工客服待辦」之後，新增 Gmail 節點（Send a message），寄給內部客服主管通知有特殊合作洽詢需人工處理。
請幫我建立節點並完成連線！
```
</details>

---

| ⬅️ 上一頁 | 🏠 回總覽 | 下一章 ➔ |
| :--- | :---: | ---: |
| [📄 範例 4 基礎版（意圖分類）](./README.md) | [🟢 階段一總覽](../README.md) | [📄 範例 5（RAG 版）：Summarization Chain ＋ 主題懶人包](../Summarization_Chain/RAG整合版.md) |
