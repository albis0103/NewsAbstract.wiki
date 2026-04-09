## python request library
requests.post(url, json = data, headers = headers)#發送post request<br>
response.raise_for_status()#if 失敗(非200)拋出http error <br><br>
response = requests.post(url, json = data, headers = headers)<br>
try:response.raise_for_status()<br>
except requests.exceptions.HTTPError as httperr:<br>
print(f"httperror:{httperr}")<br>
## Mail library
-JavaMailSender<br>
:負責連線 SMTP 伺服器（如 Mailtrap/Gmail），把信「射」出去。它是一個介面，底層由 Spring 實作。<br>
-SimpleMailSender<br>
:負責存儲信件的基本資料：收件人、主旨、內文。只是一個「資料物件」，本身沒有發信能力。<br>
## spring architecture
-Controller <br>
:API 的路口。負責接收來自 n8n 的 HTTP 請求 (cURL)，驗證輸入格式，然後把任務交給 Service。<br>
-Service<br>
:核心邏輯所在。處理「怎麼派發」的流程：叫 Repository 撈客戶名單 -> 跑迴圈 -> 呼叫郵件發送邏輯。<br>
-Repository <br>
:與資料庫 (MongoDB) 通訊。它不處理邏輯，只負責執行 CRUD（增刪查改），例如 findAll() 客戶。<br>
-Model <br>
:數據的模板。定義「客戶」長什麼樣子（例如：Email、Name 欄位），對應資料庫裡的 Document。 <br>

## spring stereotype
```org.springframework.stereotype``` 
Java Spring 框架中的一個核心套件（Package）。它提供了一組標註（Annotations），用來明確標示類別（Class）在應用程式架構中所扮演的「角色」或「職責」。<br>
```@component```（通用組件）
:一個受 Spring 管理的通用組件。<br>
使用時機： 當一個類別不屬於下面三種特定的層級（控制器、服務、資料存取），但你又希望它被 Spring 管理時使用（例如：某些工具類別、自定義的工具組件）。<br>
```@Controller```（表現層 / 介面層）:負責處理使用者請求（Requests）的控制器。<br>
使用時機： 在 Spring MVC 架構中，用來接收 HTTP 請求、處理輸入參數，並決定要回傳哪個視圖（View）或 API 回應。<br>

```@Service```（業務邏輯層）:標示這個類別負責處理系統的核心業務邏輯（Business Logic）。<br>
使用時機： 當類別負責協調多個資料存取物件（DAO）、進行商業規則運算、或是呼叫外部 API 時。<br>
```@Respository```（資料存取層）
:標示這個類別是資料存取物件（DAO - Data Access Object），負責與資料庫（如 MySQL, PostgreSQL, MongoDB 等）進行互動。
使用時機： 撰寫 CRUD（新增、讀取、修改、刪除）操作的類別