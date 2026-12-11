📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [01 基礎 AI 節點](../README.md) › **Qdrant 延伸 4／5 · 意圖分類＋客服草稿**<br>
⬅️ **上一步**：[延伸 3 情緒分流＋保固條文](../Sentiment_Analysis/RAG整合版.md)

---

# Qdrant 延伸 4：依意圖分派專員起草客服回覆（Text Classifier）

基礎範例 4 會把信件分給不同部門，但每個部門只回一句固定文字。真實的客服系統裡，分類完之後應該由各部門依知識庫直接起草專業回覆。

本範例示範 **意圖分類 ➔ 查詢詞強化（Query Enrichment）＋ 專員角色設定 ➔ 共用 Qdrant 檢索** 的設計，直接使用延伸 3 與 Qdrant 範例 4 的 `repair-faq` 集合，**不用重複上傳文件**。

### 🎯 本範例功能

- ✅ **四種維修諮詢意圖**：保固、報價與交期、送修流程、其他
- ✅ **專員角色**：每個分類設定專屬的 `department_role`，回覆語氣更專業
- ✅ **查詢詞強化**：在問題前加上主題關鍵字，提高檢索命中率
- ✅ **匯流到同一個 Qdrant 節點**：三條分支共用一個檢索節點，畫布更好維護

---

## ⚙️ 使用前準備

1. **確認 `repair-faq` 已有資料**：若已在 [延伸 3](../Sentiment_Analysis/RAG整合版.md) 或 [Qdrant 範例 4](../../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md) 上傳過 [`快修通維修服務FAQ.md`](../../向量資料庫與RAG/07_維修中心客服信自動回覆/快修通維修服務FAQ.md)，就可以直接測試。
2. **建立憑證**：[OpenRouter API](../../../openrouter/README.md)（`meta-llama/llama-3.3-70b-instruct:free`）與 [Google Gemini](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)（`models/gemini-embedding-001`）。
3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`Text_Classifier_RAG.json`](./Text_Classifier_RAG.json)，並為各節點選好憑證。
4. **測試**：按下 **Execute Workflow**，預設問題會走 `pricing_and_time` 分支。

---

## 🚀 工作流程架構

![Qdrant 延伸 4：Text Classifier ＋ 專員角色 Qdrant FAQ 檢索](./images/Text_Classifier_RAG.svg)

### 節點說明（分類與專員角色）

| 分類（Category） | 專員角色（`department_role`） | 查詢詞強化（`rag_query`） | 後續處理 |
| :--- | :--- | :--- | :--- |
| `warranty_inquiry` | 保固服務專員 | `'保固規定與除外條款 ' + inquiry_message` | 匯流查詢 `repair-faq` ➔ 產出回覆 |
| `pricing_and_time` | 維修報價與交期專員 | `'維修價格與所需時間 ' + inquiry_message` | 匯流查詢 `repair-faq` ➔ 產出回覆 |
| `shipping_and_process` | 送修收件流程專員 | `'送修流程與寄送備份 ' + inquiry_message` | 匯流查詢 `repair-faq` ➔ 產出回覆 |
| `other_inquiry` | — | — | 不做向量查詢，直接寫入「轉人工客服待辦」 |

> 💡 **為什麼要多一層「設定專員角色」再匯流？** 畫布上不必複製 3 個一模一樣的 Qdrant 節點。三個前處理節點整理好角色與查詢詞後，**匯流到同一個 Qdrant 節點**，之後要調整檢索設定只需改一個地方。

---

## 🧪 測試題庫

替換「模擬進線維修諮詢」節點的 `inquiry_message` 驗證：

| 預期分類 | 測試問題（`inquiry_message`） | 預期回覆重點 |
| :--- | :--- | :--- |
| `pricing_and_time`（預設） | `請問我的 iPhone 14 螢幕摔裂了，送修換螢幕大概要多少錢？需要留機幾天？現場等來得及嗎？` | 報出價格範圍，說明手機螢幕更換約 **1 小時**，可現場等候 |
| `warranty_inquiry` | `上個月換過零件，最近同一顆零件又怪怪的，這樣修有保固嗎？` | 更換零件享 **90 天保固**（限同一故障原因、非人為損壞），帶單據或報手機號碼即可免費複修 |
| `shipping_and_process` | `我在高雄想用宅配寄修手機，寄出前要注意什麼？` | 氣泡紙包裝、附紙條寫姓名電話與故障狀況、**備份並關閉尋找裝置**；修完寄回免運 |
| `other_inquiry` | `我們公司想談 200 台公務機的年度維修外包合約，請提供窗口聯繫。` | 走第 4 個輸出端，轉入人工客服待辦清單 |

<details>
<summary>🤖 <strong>AI 賦能延伸實作（附提詞）</strong></summary>

> 💡 **任務目標**：依分類自動建立 Gmail 回覆草稿，並把 `other_inquiry` 通知給內部窗口。

```text
請幫我擴充「Text_Classifier_RAG」工作流程：
1. 在「Basic LLM Chain（依專員角色產出回覆）」之後，新增 Gmail 節點（Draft ➔ Create），收件人填入 {{ $json.sender_email }}，主旨為「Re: 快修通 3C 維修諮詢回覆（{{ $json.department_role }}）」。
2. 在「轉人工客服待辦」之後，新增 Gmail 節點（Send a message），寄給內部客服主管通知有特殊合作洽詢需人工處理。
請幫我建立節點並完成連線！
```
</details>

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./Text_Classifier_RAG.json)
- [📄 快修通維修服務 FAQ（知識文件）](../../向量資料庫與RAG/07_維修中心客服信自動回覆/快修通維修服務FAQ.md)
- [📘 基礎版：Text Classifier](./README.md)
- [🔧 Qdrant 範例 4：維修中心客服信自動回覆](../../向量資料庫與RAG/07_維修中心客服信自動回覆/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [延伸 3 情緒分流＋保固條文](../Sentiment_Analysis/RAG整合版.md) | [🏠 基礎 AI 節點總覽](../README.md) | [延伸 5 信用卡主題摘要](../Summarization_Chain/RAG整合版.md) ➔ |
