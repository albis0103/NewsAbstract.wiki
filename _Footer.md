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