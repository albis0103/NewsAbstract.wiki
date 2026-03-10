

本專案的 Python 腳本由 n8n 的 `Execute Command` 節點觸發。基於資安考量，API 金鑰**不使用**實體 `.env` 檔案，而是透過 n8n 啟動時的主行程 (Parent Process) 注入環境變數。

## 🔑 必需的環境變數
- `GEMINI_API_KEY`: Google Gemini API 金鑰
- `JINA_API_KEY`: Jina AI 爬蟲 API 金鑰
- `NODES_EXCLUDE`: 必須設為 `[]` 以解鎖 Execute Command 等進階節點
`$env:PYTHONIOENCODING="utf-8"; $env:NODES_EXCLUDE="[]"; npx n8n`
## 💻 啟動指令 (依作業系統區分)

### 🪟 Windows 環境 (使用 PowerShell)
請在 PowerShell 中執行以下指令啟動 n8n：
```powershell
$env:GEMINI_API_KEY="你的_Gemini_金鑰"; $env:JINA_API_KEY="你的_Jina_金鑰"; $env:NODES_EXCLUDE="[]"; npx n8n