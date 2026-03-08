Welcome to the NewsAbstract wiki!


**### 下載 Node.js：**
去官網下載 LTS 版本的安裝檔（.msi）。
一路按 Next 安裝到底即可。

**### 下載 Python (🚨 最容易踩雷的地方)：**
去 Python 官網下載安裝檔。
⚠️ 致命陷阱：安裝畫面的第一步，最下面會有一個選項叫做 「Add Python.exe to PATH」，這個打勾一定要勾起來！沒勾的話後面的終端機指令會全部找不到 Python。

**### 取得您的程式碼：**
如果您有把專案推上 GitHub，請用 git clone 把專案抓下來。

如果沒有，請用隨身碟或雲端硬碟，把包含 ai_service.py 和 requirements.txt 的專案資料夾完整複製到公司電腦裡（記得放在一個好找的地方，例如桌面）。

🐍 階段二：建置 Python 虛擬環境與金鑰

軟體裝好後，用 VS Code 打開您的專案資料夾，並開啟終端機（Windows 預設會是 PowerShell 或是 CMD）：

**### 建立虛擬環境 (venv)：**
PowerShell
python -m venv venv

**### 啟動虛擬環境 (🚨 這是 Windows 專屬寫法，跟 Mac 的 bin/activate 不同)：**
PowerShell
.\venv\Scripts\activate
(成功的話，前面會出現 (venv) 字樣)

**### 一鍵還原所有套件：**
PowerShell
pip install -r requirements.txt

**### 觸發防呆機制，生成 .env 檔案：**
隨便丟個網址給它測試：
PowerShell
python ai_service.py "https://test.com"
(程式會提示找不到 .env 並自動生成。接著請打開 .env 檔案，填入您新申請的 Gemini API Key。)

🚀 階段三：啟動 n8n 與設定節點
確認 Python 能跑之後，最後就是把網頁表單和自動化串起來！
**### 解除封印並啟動 n8n：**
請開一個全新的終端機（CMD 或 PowerShell），因為是 Windows，解除封印的寫法跟 Mac 稍微不同。
如果是 PowerShell 請輸入：
PowerShell
$env:NODES_EXCLUDE="[]"; npx n8n

如果是 CMD 請輸入：
DOS
set NODES_EXCLUDE=[] && npx n8n
進入畫布重拉三個節點：
打開瀏覽器進入 http://localhost:5678。

🟢 n8n Form Trigger：建一個 Text 欄位，命名為 news_url。

🔵 Execute Command：這裡要用 Windows 的絕對路徑寫法（反斜線 \ 且執行檔在 Scripts 裡）。請依您的實際路徑修改：

DOS
"C:\您的路徑\專案資料夾\venv\Scripts\python.exe" "C:\您的路徑\專案資料夾\ai_service.py" "{{ $json.news_url }}"
🟣 Microsoft Outlook：Resource 選 Message，Operation 選 Send。填入 Teams 信箱，主旨打上 🚨 最新資安情報，內文拉入 stdout 變數。