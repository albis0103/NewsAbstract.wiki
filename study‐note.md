# 🐍 Python Requests Library負責與外部 API（如 n8n 或後端服務）進行溝通。
## 1. 發送請求與錯誤處理
在發送請求後，建議使用 raise_for_status() 來捕捉 HTTP 錯誤（狀態碼非 2xx），以確保程式不會在錯誤的數據上繼續執行。Python
```
import requests
url = "https://api.example.com"
data = {"key": "value"}
headers = {"Content-Type": "application/json"}

try:
    response = requests.post(url, json=data, headers=headers)
    # 若回應狀態碼非 200~299，將拋出 HTTPError
    response.raise_for_status() 
    print("請求成功！")
except requests.exceptions.HTTPError as httperr:
    print(f"HTTP 錯誤：{httperr}")
except Exception as err:
    print(f"發生其他錯誤：{err}")
```
# 🍃 Spring Boot 架構組件
根據你目前的 SecOps 專案架構，各層級的職責劃分如下：
### 1. 核心開發階層 (Layers)

層級 | 職責 (Responsibilities) | 實作細節
-- | -- | --
Controller | API 入口 | 接收來自 n8n 的 HTTP 請求，驗證格式並轉交任務給 Service。
Service | 業務邏輯中心 | 處理派發流程（如：調用 Repository 獲取名單、處理發信循環）。
Repository | 資料存取 (DAO) | 負責與 MongoDB 進行 CRUD 操作（如 findAll()），不包含邏輯。
Model | 數據模板 (Entity) | 定義數據結構（如 Customer 的 Email、Name 欄位），對應資料庫 Document。

2. 郵件發送工具
* JavaMailSender (介面)
：負責執行「發送」動作。它連線至 SMTP 伺服器（如 Gmail/Mailtrap），是真正把信射出去的組件。
* SimpleMailMessage (資料物件)：負責「封裝」信件內容（收件人、主旨、內文）。它本身不具備發送能力，僅作為資料載體。
# Spring Stereotype Annotations
這些註解（Annotations）位於 org.springframework.stereotype，用於定義類別在 Spring Container 中的角色。
### 1. 基礎標註@Component (通用組件)
* 定義：最基礎的註解，標示該類別受 Spring 管理。
* 時機：非屬於以下三層的工具類別或自定義組件（例如：加密工具、自訂排程器）。
### 2. 特定職責標註
* @Controller (表現層)時機：處理 HTTP 請求、參數接收，並回傳 API 回應或 View。
* @Service (業務邏輯層)時機：協調多個 Repository、執行核心演算法、呼叫外部服務邏輯。
* @Repository (資料存取層)時機：處理資料庫互動，Spring 會自動將資料庫異常轉換為統一的 DataAccessException。

當你的介面繼承了 MongoRepository<T, ID> 時，Spring 會在應用程式啟動時，利用 動態代理（Dynamic Proxy） 技術，自動為這個介面產生實作類的實體（Bean）。<br>
### 底層實作
：Spring 已經幫你寫好了所有的 CRUD（增刪查改）邏輯。雖然你沒寫 Code，但你的 Repository 已經具備了以下方法：
* save(entity)：儲存或更新 Document。
* findAll()：撈出該 Collection 的所有資料。
* findById(id)：根據 ID 查詢。
* deleteById(id)：刪除資料。

### 「方法名稱即查詢」（Query Derivation）
這是 Repository 最強大的地方。如果你需要更複雜的查詢，你依然不需要寫實作邏輯（SQL 或 MongoDB Query），只需要按照規範命名方法：

Java
```
public interface CustomerRepository extends MongoRepository<Customer, String> {
    // Spring 會自動解析成：db.customer.find({ "email": email })
    List<Customer> findByEmail(String email);

    // 自動解析成：db.customer.find({ "name": name }).count()
    Long countByName(String name);
}
```

它只有一行繼承，但它在開發上有三個關鍵職責：
* 隔離資料來源：你的 Service 層只需要呼叫 repository.findAll()，它不需要知道資料是存在 MongoDB、MySQL 還是檔案裡。未來如果要換資料庫，通常只需更換繼承的父類別。
* 型別安全：透過泛型 <Customer, String>，確保你從資料庫拿出來的東西一定是 Customer 物件，而不是雜亂的 JSON 或 Bson Document。
* 依賴注入 (DI) 的掛載點：因為標註了 @Repository，Spring Container 才知道要把這個自動產生的「發電廠」注入到你的 Service 裡面使用。

常用字元群組<br>
* \d：匹配數字 (0-9)。
* \w：匹配字母、數字或下劃線 (A-Z, a-z, 0-9, _)。
* \s：匹配任何空白字元（包含空格、Tab、換行）。
* .：匹配除換行符號以外的任意單一字元。數量限定符
* *：出現 0 次或多次。
* +：出現 1 次或多次。
* ?：出現 0 次或 1 次（選填）。
* {n}：精確出現 $n$ 次。
* {n,}：至少出現 $n$ 次。

## 1. 定位與邊界 (Anchors)
這類符號不代表具體字元，而是用來指定「位置」。

符號 | 名稱 | 說明 | 範例
-- | -- | -- | --
^ | 開頭 | 匹配字串的開始位置。 | ^A 匹配 "Apple" 中的 A。
$ | 結尾 | 匹配字串的結束位置。 | t$ 匹配 "cat" 中的 t。
\b | 單字邊界 | 匹配單字的開頭或結尾。 | \bcar\b 只匹配獨立的 "car"，不匹配 "cartoon"。
\B | 非邊界 | 與 \b 相反。 | \Bcar 匹配 "scar" 中的 car。

## 2. 字元集合與排除 (Character Classes)
這是你提到的 [] 系列，用來定義「哪一類」字元可以通過。

符號 | 名稱 | 說明 | 範例
-- | -- | -- | --
[abc] | 列舉 | 匹配括號內的任一字元。 | [aeiou] 匹配任何英文母音。
[^abc] | 排除 | 匹配不在括號內的任一字元。 | [^0-9] 匹配任何非數字字元。
[a-z] | 範圍 | 匹配指定範圍內的字元。 | [a-zA-Z] 匹配所有英文字母。
. | 通配符 | 匹配除換行符以外的任何單一字元。 | a.c 匹配 "abc", "axc" 等。


## 3. 分組、選擇與轉義
處理複雜邏輯時必備的結構化符號。


符號 | 名稱 | 說明 | 範例
-- | -- | -- | --
( ) | 分組 | 將多個符號組成一個單元，或供後續提取。 | (abc)+ 匹配 "abcabc"。
\| | 選擇 (OR) | 匹配左側或右側的運算式。 | cat\|dog 匹配 "cat" 或 "dog"。
\ | 轉義 | 將特殊符號轉為一般字元。 | \. 匹配點號本身，而非通配符。
/ / | 分隔符 | 在許多語言（如 JS）中標記 Regex 的開始與結束。 | /^\d+$/

## 4. 懶惰與貪婪 (Greedy vs Lazy)
這是一個進階但很重要的觀念。

* 貪婪模式 (預設)：會盡可能匹配最多的字元。例如 a.*b 在 "axbxb" 中會匹配整個 "axbxb"。
* 懶惰模式 (?)：在量詞後加上 ?，會匹配最少的字元。例如 a.*?b 在 "axbxb" 中只會匹配 "axb"。

## 常見
<html>
<body>

項目 | 正規表達式 | 說明
-- | -- | --
電子郵件 | ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ | 檢查基本的郵件結構。
手機號碼 (台灣) | ^09\d{8}$ | 以 09 開頭，後面接著 8 位數字。
身分證字號 (台灣) | ^[A-Z][12]\d{8}$ | 首字大寫字母，第二碼為 1 或 2，後接 8 碼數字。
中文字 | [\u4e00-\u9fa5] | 匹配 Unicode 編碼範圍內的所有常用漢字。
IPv4 地址 | ^(?:[0-9]{1,3}\.){3}[0-9]{1,3}$ | 檢查四組由句點隔開的數字（未精確限制 0-255）。
