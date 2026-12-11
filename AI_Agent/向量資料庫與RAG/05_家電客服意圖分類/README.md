📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](../../README.md) › [02 向量資料庫實作](../README.md) › **範例 5／6 · 意圖分類：家電客服**<br>
⬅️ **上一步**：[範例 4 顧客留言情緒分流](../04_顧客留言情緒分流/README.md)

---

# Qdrant 範例 5：先分類問題再查對應的產品手冊（Text Classifier）

「樂居家電」的售後客服要回答冷氣機、洗衣機、無線路由器三種產品的問題。三本手冊放在同一個知識庫時，問「顯示 E3 怎麼辦」可能同時找到冷氣機和洗衣機的錯誤代碼，答案就混在一起了。

本範例先用 **文字分類器（Text Classifier）** 判斷顧客問的是哪一種產品，再用 **中繼資料（Metadata）** 過濾，只在那本手冊裡檢索。分類不到的問題則轉給真人客服。

### 🎯 本範例功能

- ✅ **一個集合放三本手冊**：每一段都標上 `metadata.產品`
- ✅ **意圖決定檢索範圍**：分類結果直接變成 Qdrant 的過濾條件
- ✅ **分支匯流**：三條產品分支共用同一個 Qdrant 節點，之後調整檢索設定只要改一個地方
- ✅ **其他問題轉人工**：不屬於三種產品的問題走 Other，不浪費檢索額度

---

## ⚙️ 使用前準備

1. **設定憑證**：在 n8n 建立 [Qdrant 憑證](../Qdrant設定/03_n8n連線與憑證設定.md) 與 [Google Gemini 憑證](../../../雲端資料庫整合/Gemini與Gmail憑證/README.md#-google-gemini-憑證)。
2. **建立 `appliance-manuals` 集合與附加資料索引（Payload Index，必做）**：在 Qdrant 的 **Console** 執行：

   ```http
   PUT collections/appliance-manuals
   {
     "vectors": {
       "size": 3072,
       "distance": "Cosine"
     }
   }

   PUT collections/appliance-manuals/index
   {
     "field_name": "metadata.產品",
     "field_schema": "keyword"
   }
   ```

   > ⚠️ 沒有建立 `metadata.產品` 索引時，Qdrant Cloud 的嚴格模式（Strict Mode）會在查詢時出現 `Index required but not found`。

3. **匯入工作流**：n8n 右上角 **⋯** ➔ **Import from File**，選擇 [`家電客服意圖分類.json`](./家電客服意圖分類.json)，並為各節點選好憑證。
4. **上傳三本手冊**：點兩下「上傳產品手冊」➔ **Test step**，**每次選一個產品類別並上傳對應手冊，共上傳三次**：

   | 產品類別 | 手冊檔案 |
   | :--- | :--- |
   | 冷氣機 | [`冷氣機安裝維護手冊.txt`](../共用知識庫文件/中文文件/冷氣機安裝維護手冊.txt) |
   | 洗衣機 | [`洗衣機使用說明.txt`](../共用知識庫文件/中文文件/洗衣機使用說明.txt) |
   | 路由器 | [`路由器設定手冊.txt`](../共用知識庫文件/中文文件/路由器設定手冊.txt) |

5. **確認資料**：到 Qdrant 的 **Collections** ➔ `appliance-manuals` 點開任一筆資料點（Point），`metadata` 裡應該有 `產品` 欄位。
6. **開始測試**：按 **Open chat**，用下方測試題庫提問。

> ⚠️ 產品類別選錯時，那本手冊的段落會被標上錯的 `產品`，查詢就會找錯手冊。選錯請先清空集合再重新上傳。

---

## 🚀 工作流程架構

![流程 A 上傳三本手冊並標上產品；流程 B 先分類，再依產品過濾檢索](./images/workflow.svg)

### 節點說明

**🅰️ 流程 A：建立產品手冊知識庫**

| 節點 | 設定重點 |
| :--- | :--- |
| **上傳產品手冊**（Form Trigger） | 一個下拉選單 `產品`（冷氣機／洗衣機／路由器）＋一個檔案欄位 |
| **讀取上傳檔案**（Default Data Loader） | Metadata 設 `產品` = `{{ $json.產品 }}`，表單選的產品會寫進每一段 |
| **切成小段**（Recursive Character Text Splitter） | `800`／`150` |
| **寫入 Qdrant（appliance-manuals）** | Collection Config 設 `size: 3072`、`distance: Cosine` |

**🅱️ 流程 B：客服問答**

#### 1. **Text Classifier（判斷產品）**

| 類別（Category） | 描述（Description，給模型判斷用） |
| :--- | :--- |
| `air_conditioner` | 冷氣機：冷房與暖房、遙控器、濾網清潔、漏水、錯誤代碼 E1～E5、安裝與保固 |
| `washing_machine` | 洗衣機：洗衣程式、排水、異味、滾筒清潔、錯誤代碼 E01～E05 |
| `router` | 無線路由器：WiFi 設定、斷線、訊號強度、管理員密碼、恢復原廠設定 |

`Options` ➔ `When No Clear Match` 選 `Output on Extra, 'Other' Branch`，分類不到的問題會從第 4 個輸出端出去。

> 💡 **描述要寫得具體**：冷氣機和洗衣機都有「E 開頭的錯誤代碼」，在描述裡寫清楚「E1～E5」和「E01～E05」，模型才分得出來。

#### 2. **設定產品：冷氣機／洗衣機／路由器**（Edit Fields）

三個節點各自設定 `產品`（例如 `冷氣機`）和 `問題`（顧客原話），然後 **匯流到同一個 Qdrant 節點**。

#### 3. **依產品檢索手冊（metadata 過濾）**（Qdrant Vector Store：Get Many）

`Prompt` 填 `{{ $json.問題 }}`，`Limit` 設 `4`，Options ➔ Search Filter 使用運算式，把分類結果放進過濾條件：

```json
{
  "must": [
    {
      "key": "metadata.產品",
      "match": { "value": "{{ $json.產品 }}" }
    }
  ]
}
```

#### 4. **合併手冊段落**（Code）＋ **依手冊產生客服回覆**（Basic LLM Chain）

Code 節點從段落的 `metadata.產品` 取出產品名稱，和手冊段落一起交給語言模型鏈。回覆會先說明可能原因，再列出顧客可以自己處理的步驟。

#### 5. **其他問題：轉真人客服**（Edit Fields）

直接寫好 `output`，聊天視窗顯示「已轉給真人客服」，不查詢資料庫。

---

## 🧪 測試題庫

| 顧客問題 | 預期分類 | 預期回覆重點 |
| :--- | :--- | :--- |
| `冷氣遙控器一直顯示 E3 是什麼意思？` | `air_conditioner` | E3 是壓縮機過載保護：關閉 30 分鐘後再試，並檢查室外機散熱 |
| `洗衣機顯示 E03，水一直排不掉` | `washing_machine` | E03 是排水超時：清潔排水濾網、檢查排水管有沒有扭結或壓折 |
| `我忘記路由器的管理員密碼了怎麼辦？` | `router` | 只能恢復原廠設定：用迴紋針按住背面 Reset 孔 10 秒，指示燈全亮後放開，再用預設帳密登入 |
| `冷氣買兩年，壓縮機壞了還有保固嗎？` | `air_conditioner` | 壓縮機保固 **5 年**（主機 3 年），自購買日起算，仍在保固內 |
| `請問你們門市週末有營業嗎？` | Other | 顯示轉真人客服訊息，Qdrant 節點不會執行 |

> 💡 想看過濾的效果，可以暫時刪掉 Qdrant 節點的 Search Filter，再問一次「顯示 E3 怎麼辦」，比較找回的段落是不是混進了另一本手冊。

---

## 📥 相關檔案下載

- [🚀 下載完整工作流（JSON）](./家電客服意圖分類.json)
- [📄 冷氣機安裝維護手冊](../共用知識庫文件/中文文件/冷氣機安裝維護手冊.txt)／[洗衣機使用說明](../共用知識庫文件/中文文件/洗衣機使用說明.txt)／[路由器設定手冊](../共用知識庫文件/中文文件/路由器設定手冊.txt)
- [🧩 基礎範例 4：依信件意圖自動派工到各部門（Text Classifier）](../../階段一_基礎專用AI節點/Text_Classifier/README.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [範例 4 顧客留言情緒分流](../04_顧客留言情緒分流/README.md) | [🏠 向量資料庫實作總覽](../README.md) | [範例 6 租屋契約主題摘要](../06_租屋契約主題摘要/README.md) ➔ |
