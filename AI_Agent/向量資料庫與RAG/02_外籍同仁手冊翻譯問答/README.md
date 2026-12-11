📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [02 向量資料庫實作](../README.md) › **範例 2／6 · 翻譯：外籍同仁手冊問答**<br>
⬅️ **上一步**：[範例 1 信用卡知識庫問答](../01_信用卡知識庫問答/README.md)

---

# Qdrant 範例 2：外籍同仁用母語查員工手冊（Basic LLM Chain 翻譯）

「星橋數位科技」開始聘請外籍工程師，但員工手冊只有繁體中文版。同仁用英文、日文或越南文發問時，HR 要先翻譯問題、翻手冊、再把答案翻回去。

本範例用兩個 **基礎語言模型鏈（Basic LLM Chain）** 負責翻譯：第一個把問題翻成中文查詢句，交給 **向量資料庫（Qdrant）** 檢索手冊；第二個依手冊內容回答，並翻回同仁使用的語言。

### 🎯 本範例功能

- ✅ **翻譯後再檢索**：先把外語問題改寫成中文查詢句，讓搜尋用詞和手冊一致
- ✅ **自動回到原語言**：同仁用哪種語言問，就用哪種語言回答
- ✅ **附上中文原文依據**：回答最後列出引用的章節，方便拿給主管或 HR 核對
- ✅ **只根據手冊回答**：手冊沒寫的規定，引導同仁寄信給 HR

---

## ⚙️ 使用前準備

1. **建立 Qdrant 集合**：在 Qdrant 建立 `handbook`（`size: 3072`、`distance: Cosine`），並在 n8n 設定 [Qdrant 連線憑證](../Qdrant設定/03_n8n連線與憑證設定.md)。
2. **建立 Google Gemini 憑證**：參考 [Gemini 與 Gmail 憑證設定](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。聊天模型與嵌入模型共用這組憑證。
3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`外籍同仁手冊翻譯問答.json`](./外籍同仁手冊翻譯問答.json)。Qdrant 節點選 **Qdrant** 憑證，Gemini 相關節點選 **Google Gemini** 憑證。
4. **建立知識庫**：點兩下「上傳員工手冊」➔ **Test step**，在表單上傳 [`星橋數位員工手冊.md`](./星橋數位員工手冊.md)。完成後到 Qdrant 的 **Collections** ➔ `handbook`，應該看到十多筆資料點（Point）。
5. **開始提問**：按 **Open chat**，用下方測試題庫提問。

---

## 📄 知識文件

[`星橋數位員工手冊.md`](./星橋數位員工手冊.md)：虛構的「星橋數位科技」員工手冊，涵蓋出勤、請假、加班、出差報帳、薪資福利與資訊安全。

> 💡 外語和手冊用詞常常對不上：英文說 annual leave，手冊寫「特別休假」；日文說「夕食代」，手冊寫「誤餐費」。先翻譯成手冊慣用的中文說法，檢索結果會更穩定。

---

## 🚀 工作流程架構

![流程 A 寫入員工手冊；流程 B 先翻譯問題、檢索手冊，再用原語言回答](./images/workflow.svg)

### 節點說明

**🅰️ 流程 A：建立知識庫**

| 節點 | 設定重點 |
| :--- | :--- |
| **上傳員工手冊**（Form Trigger） | 一個檔案欄位，接受 `.md`、`.txt` |
| **寫入 Qdrant（handbook）**（Insert Documents） | Options ➔ Collection Config 設 `size: 3072`、`distance: Cosine` |
| **讀取上傳檔案**（Default Data Loader） | Type of Data 選 `Binary`；Text Splitting 選 `Custom`；Metadata 加上 `來源` |
| **切成小段**（Recursive Character Text Splitter） | `800`／`150`；Split Code 選 `markdown`，優先在 `##` 標題切開 |
| **Embeddings Google Gemini** | `models/gemini-embedding-001`，輸出 3072 維 |

**🅱️ 流程 B：外籍同仁提問**

#### 1. **外籍同仁提問**（Chat Trigger）

同仁在聊天視窗用任何語言輸入問題，內容放在 `chatInput`。

#### 2. **① 翻譯成中文查詢句**（Basic LLM Chain）

提示詞要求模型 **只輸出一句中文查詢句**，保留數字與年資，並改用手冊慣用說法。輸出放在 `text` 欄位。

> ⚠️ 如果模型多輸出「翻譯如下：」之類的前綴，會一起被拿去檢索。所以提示詞特別寫明「不要加任何說明或前綴」。

#### 3. **② 用中文檢索員工手冊**（Qdrant Vector Store：Get Many）

`Prompt` 填 `{{ $json.text }}`，也就是上一步翻好的中文查詢句；`Limit` 設 `5`，取回最相關的 5 段。

#### 4. **③ 合併手冊段落**（Code）

Qdrant 會回傳 5 個項目（Item）。直接接到下一個語言模型鏈會讓模型被呼叫 5 次，每次只看到一段。這裡把 5 段合併成一筆，同時帶上原始問題 `original_question` 和中文查詢句 `zh_query`。

#### 5. **④ 依手冊回答並翻回原語言**（Basic LLM Chain）

| 規則 | 目的 |
| :--- | :--- |
| 第一段用原始提問的語言回答 | 同仁不需要再自己翻譯 |
| 只能根據檢索段落回答 | 避免模型編造公司規定 |
| 第二段「📖 中文原文依據」 | 列出章節與條文重點，方便核對 |

#### 6. **Google Gemini Chat Model**

`models/gemini-3.8-flash`，Temperature `0.2`。兩個語言模型鏈共用同一個聊天模型節點。

---

## 🧪 測試題庫

| 題號 | 問題 | 預期回答重點 |
| :---: | :--- | :--- |
| 1 | `I've worked here for two and a half years. How many days of annual leave do I get?` | 英文回答：**10 天**（滿 2 年未滿 3 年）；中文依據為第三章 3.1 特別休假 |
| 2 | `平日に夜9時まで残業した場合、夕食代は請求できますか？` | 日文回答：20:00 後仍在加班可報支 **誤餐費 150 元**（第四章） |
| 3 | `Tôi đi công tác Đài Trung 2 ngày 1 đêm, được thanh toán tiền khách sạn bao nhiêu?` | 越南文回答：台北以外縣市住宿每晚上限 **2,400 元**，膳雜費每日 600 元（5.2） |
| 4 | `Can I work from home? How many days per week?` | 到職滿 3 個月後，每週最多 **2 天**，前一個工作天 17:00 前申請（2.3） |
| 5 | `What is the overtime pay rate on a weekday?` | 前 2 小時時薪 × **1.34**，第 3、4 小時 × **1.67**；需事先申請並經主管核准（第四章） |
| 6 | `誕生日休暇はありますか？` | 日文回答：生日當月可任選一天全薪 **生日假**，需 3 天前申請，當月未使用視同放棄（3.6） |
| 7 | `When is payday? What if it falls on a holiday?` | 每月 **5 日** 發放上個月薪資，遇假日提前一個工作天（6.1） |
| 8 | `Tôi làm mất laptop công ty, phải làm gì?` | 越南文回答：**1 小時內** 通報資訊部（分機 401，下班時間撥 0800-000-401），以便遠端鎖定（7.4） |
| 9 | `회사에서 건강검진 비용을 지원해 주나요?` | 韓文回答：健康檢查每年補助 **5,000 元**，可自選醫院，需在 HR App 上傳收據申請（6.3） |
| 10 | `Does the company provide a dormitory?` | 手冊沒有提到，請寄信到 hr@starbridge.example |

> 💡 打開執行紀錄（Executions），點「① 翻譯成中文查詢句」就能看到翻譯結果，再點「② 用中文檢索員工手冊」比對找回的段落。

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./外籍同仁手冊翻譯問答.json)
- [📄 星橋數位員工手冊（知識文件）](./星橋數位員工手冊.md)
- [🧩 基礎範例 1：翻譯顧客留言（Basic LLM Chain）](../../階段一_基礎專用AI節點/Basic_LLM_Chain/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 1 信用卡知識庫問答](../01_信用卡知識庫問答/README.md) | [🏠 向量資料庫實作總覽](../README.md) | [範例 3 點餐需求欄位抽取](../03_點餐需求欄位抽取/README.md) ➔ |
