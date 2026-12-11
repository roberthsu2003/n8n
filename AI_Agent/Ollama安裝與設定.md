📍 **目前位置**：[🏠 AI Agent 與 LLM 模型整合](./README.md) › **Ollama 安裝與設定**<br>
⬅️ **上一步**：[AI Agent 與 LLM 模型整合](./README.md)

---

# 🦙 Ollama：在本機免費執行語言模型

想先用本機模型練習，不申請任何 API 金鑰？可以安裝 **Ollama**，在自己的電腦上執行 **大型語言模型（LLM）**，再接到 n8n 的聊天模型節點。

> 🎯 **本章學習目標**
> - 在 macOS、Linux 或 Windows 安裝 Ollama 並啟動服務
> - 依電腦記憶體挑選並下載合適的模型
> - 在 n8n 建立 `Ollama API` 憑證，並用 `Ollama Chat Model` 節點取代雲端模型

---

## 🌟 為什麼選擇 Ollama？

- ✅ **完全免費**：不用支付 API 使用費
- ✅ **隱私保護**：資料不會傳送到外部伺服器
- ✅ **離線運作**：模型下載後不需要網路
- ✅ **簡單易用**：幾個指令就能完成安裝

| 項目 | 建議規格 |
| :--- | :--- |
| **作業系統** | macOS、Linux 或 Windows |
| **記憶體** | 至少 8 GB RAM（16 GB 更佳） |
| **硬碟空間** | 至少 10 GB 可用空間 |

> 💡 電腦配置較低時可以跳過本章，直接使用 [OpenRouter](../openrouter/README.md) 等雲端 API。之後隨時都能切換，只要更換聊天模型節點即可。

---

## 🚀 第一步：安裝 Ollama

| 作業系統 | 安裝方式 |
| :--- | :--- |
| **macOS** | 使用 Homebrew：`brew install ollama`；或到 [Ollama 官網](https://ollama.ai) 下載安裝程式 |
| **Linux** | 執行 `curl -fsSL https://ollama.ai/install.sh \| sh` |
| **Windows** | 到 [Ollama 官網](https://ollama.ai) 下載 Windows 安裝程式並依指示完成 |

安裝完成後啟動服務：

```bash
ollama serve
```

服務會在 `http://localhost:11434` 執行。

---

## 📦 第二步：下載模型

依電腦記憶體挑選一個模型：

| 模型 | 下載指令 | 模型大小 | 需要記憶體 | 適合 |
| :--- | :--- | :---: | :---: | :--- |
| `gpt-oss:20b` | `ollama pull gpt-oss:20b` | 約 12 GB | 約 16 GB | 一般對話與工具呼叫（教學範例使用） |
| `mistral:7b` | `ollama pull mistral:7b` | 約 4 GB | 約 8 GB | 效能與品質平衡（推薦） |
| `llama2:7b` | `ollama pull llama2:7b` | 約 4 GB | 約 8 GB | 記憶體較少的電腦 |

下載完成後確認模型可用：

```bash
# 列出已安裝的模型
ollama list

# 測試模型（以 llama2:7b 為例）
ollama run llama2:7b "你好，請自我介紹"
```

---

## 🔐 第三步：在 n8n 設定 Ollama

1. **新增憑證**：n8n **Credentials** ➔ 選擇 **Ollama API** ➔ Base URL 填 `http://localhost:11434` ➔ 儲存。
2. **選擇模型**：在工作流程加入 `Ollama Chat Model` 節點，選擇剛下載的模型名稱，再連接到 AI 代理（AI Agent）或 Chain 節點的 `Model` 插槽。

> ⚠️ **n8n 跑在 Docker 容器裡時**，`localhost` 指的是容器本身。請把 Base URL 改成 `http://host.docker.internal:11434`。

---

## 🛠️ 常見問題排錯

| 狀況 | 解決方式 |
| :--- | :--- |
| Ollama 無法啟動 | 檢查 `11434` 連接埠是否被其他程式佔用、防火牆是否允許本機連線，必要時重新安裝 |
| 模型下載很慢 | 模型檔案較大，請確認網路穩定，或改用較小的 7b 模型 |
| 記憶體不足 | 改用 7b 參數版本、關閉其他應用程式，或改用雲端 API（OpenRouter、Gemini） |
| 回答品質不穩定 | Ollama 適合學習與開發；正式上線建議使用雲端 API 以獲得更穩定的效能 |

---

## 🔗 相關設定與文件

- [Ollama 官網](https://ollama.ai)
- [OpenRouter 多模型聚合平台設定](../openrouter/README.md)
- [繁體中文嵌入模型推薦（含 Ollama `bge-m3`）](./向量資料庫與RAG/Qdrant設定/04_繁體中文Embedding模型推薦指南.md)

---

| ⬅️ 上一步 | 🏠 回總覽 | 下一步 ➔ |
| :--- | :---: | ---: |
| ⬅️ [AI Agent 與 LLM 模型整合](./README.md) | [🏠 AI Agent 與 LLM 模型整合](./README.md) | [範例 1 基礎提示詞](./階段一_基礎專用AI節點/Basic_LLM_Chain/README.md) ➔ |
