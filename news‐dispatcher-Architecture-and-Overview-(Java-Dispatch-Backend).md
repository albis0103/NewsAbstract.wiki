# news-dispatcher Architecture and Overview (Java Dispatch Backend)
## Module Responsibilities
news-dispatcher is a B2B automated cybersecurity news dispatch system built on Spring Boot 3.x. Acting as the "last mile" of the entire pipeline, it is responsible for receiving analysis results, querying the customer database, and executing notifications.

## Internal Architecture and Data Flow
This module utilizes a standard MVC architecture to interact with MongoDB and trigger SMTP services:
```mermaid
graph TD
    %% External Trigger
    n8n[n8n input \n news summary] -->|1. Execute Command| JAR[Execute Java JAR <br>JVM Starts<br/>Tomcat listens on :8081]
    n8n -->|2. HTTP POST /app/v1| Controller

    subgraph Spring_Boo [Spring Boot backend]
        Controller[Controller] -->|Call dispatcherService.sendToAllCustomer| Service[Service]
        Service -->|CRUD Request<br>customerRepository.findAll| Repo[CustomerRepository]
        Repo -.->|Mapping| Entity[Customer Model]
    end
    
    %% External Integrations
    Repo <-->|Return List<br>list customers| MongoDB[(MongoDB Atlas)]
    Service -->|Dispatch Mail<br>Inital SimpleMailMessage<br>mail.Sender.send message| SMTP[SMTP]
    %% Styling
    style MongoDB fill:#47A248,color:#fff
    style SMTP fill:#150E56,color:#fff
    
```
## Configuration Reference (application.properties)
Before launching the project, ensure the resources are correctly configured:<br>
Properties
```
server.port=8081
# --- MongoDB Settings ---
# Note: Spring Boot 3.x must use spring.data.mongodb.uri
spring.mongodb.uri=mongodb+srv://<Your_Account>:<Your_Password>@cluster0.xxxx.mongodb.net/newsdb?retryWrites=true&w=majority
# --- Email (SMTP) Settings (Using Mailtrap as an example) ---
spring.mail.host=sandbox.smtp.mailtrap.io
spring.mail.port=2525
spring.mail.username=<Mailtrap Username>
spring.mail.password=<Mailtrap Password>
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```
## Database Setup and Testing
1. **Create Test Data** 
Please create a collection named webhooks in MongoDB and execute the following via MongoDB Compass _MONGOSH:<br>
mongo compass shell:
```
use newsdb;
db.webhooks.insertOne({
    "name": "Test Client A",
    "email": "your_test_email@gmail.com",
    "webhookUrl": "https://Your_Teams_Webhook_URL"
});
```
2. **API Testing Command** 
Once Spring Boot is running on port 8081, use curl to simulate a POST request sent by n8n:
```PowerShell
curl.exe -X POST "http://localhost:8081/app/v1" -H "Content-Type: text/plain;charset=UTF-8"
```