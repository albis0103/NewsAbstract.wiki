JavaMailSender:負責連線 SMTP 伺服器（如 Mailtrap/Gmail），把信「射」出去。它是一個介面，底層由 Spring 實作。
SimpleMailSender:負責存儲信件的基本資料：收件人、主旨、內文。它只是一個「資料物件」，本身沒有發信能力。
<html>
<body>
<!--StartFragment--><html><head></head><body>
模組 (Package) | 角色名稱 | 職責說明 (資安新聞派發情境)
-- | -- | --
Controller | 門戶 (Entry Point) | API 的路口。負責接收來自 n8n 的 HTTP 請求 (cURL)，驗證輸入格式，然後把任務交給 Service。
Service | 大腦 (Business Logic) | 核心邏輯所在。處理「怎麼派發」的流程：叫 Repository 撈客戶名單 -> 跑迴圈 -> 呼叫郵件發送邏輯。
Repository | 橋樑 (Data Access) | 與資料庫 (MongoDB) 通訊。它不處理邏輯，只負責執行 CRUD（增刪查改），例如 findAll() 客戶。
Model | 實體 (Entity/POJO) | 數據的模板。定義「客戶」長什麼樣子（例如：Email、Name 欄位），對應資料庫裡的 Document。

</body></html><!--EndFragment-->
</body>
</html>