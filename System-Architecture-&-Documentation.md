# System Architecture & Documentation
## Overview
In a modern Security Operations Center (SOC), analysts are overwhelmed daily by a massive influx of security news and threat intelligence. This project is designed to fully automate the "News-to-Impact" workflow.<br><br>
By integrating a frontend UI,Kafka,  intermediary workflows, a Python-based AI analysis engine, and a Java backend dispatch system, we enable:
1.  **Real-Time RSS Feed** : Continuous monitoring multiple RSS security feeds via asynchronuous crawler and message queue.
2.  **Automated Summarization** : Extracting core technical value from news articles.

3.  **Semantic Correlation** : Mapping news keywords against customer technical profiles to identify affected entities.

4. **Prioritized Notification**  : Generating lists of impacted customers and automatically dispatching alerts, significantly reducing the Mean Time to Acknowledge (MTTA).
## Core System Architecture
The system is divided into three major subsystems, with n8n acting as the "central brain" for process orchestration.
```mermaid
graph TD
    %% ==========================================
    %% 1. Frontend & Orchestration Layer
    %% ==========================================
    subgraph Frontend_Orchestration ["Frontend & Orchestration Layer"]
        UI["Analyzer UI <br> (HTML / JS)"]
        N8N{"n8n Workflow Engine"}
    end

    %% ==========================================
    %% 2. RSS Data Ingestion Pipeline (API 回歸這裡)
    %% ==========================================
    subgraph RSS_Ingestion ["RSS Data Ingestion Pipeline"]
        CRAWLER["News Crawler <br> (Python)"]
        KAFKA(("Kafka Broker"))
        DASH_API["Dashboard API <br> (FastAPI)"]
    end

    %% ==========================================
    %% 3. AI Analysis & Dispatch Layer
    %% ==========================================
    subgraph Processing ["AI Analysis & Dispatch Layer"]
        NLP["news-nlp-service <br> (Python)"]
        JAVA["news-dispatcher <br> (Spring Boot)"]
    end

    %% ==========================================
    %% 4. Data Storage
    %% ==========================================
    subgraph Infra ["Data Storage"]
        DB[("MongoDB Atlas")]
    end

    %% ==========================================
    %% External Inputs & Outputs
    %% ==========================================
    RSS(("External RSS Feeds"))
    GEMINI(("Gemini / Jina API"))
    NOTIFY["SMTP / Teams Alerts"]

    %% ==========================================
    %% Communication Flows
    %% ==========================================
    
    %% ================= RSS Ingestion Flow =================
    RSS -.->|"Fetch"| CRAWLER
    CRAWLER -->|"Produce"| KAFKA
    KAFKA -->|"Consume"| DASH_API
    DASH_API <-->|"Query/Save RSS Configs"| DB
    
    %% ================= Presentation Flow =================
    UI <-->|"REST (Read News / Manage RSS)"| DASH_API
    
    %% ================= Analysis & Dispatch Flow =================
    UI ==>|"Trigger Webhook"| N8N
    N8N <==>|"REST (Analyze)"| NLP
    NLP -.->|"AI Processing"| GEMINI
    NLP <-->|"Query Customer Features <br> Calculate Similarity"| DB
    
    N8N ==>|"Trigger Dispatch"| JAVA
    JAVA <-->|"Query Customers \n  mail addr"| DB
    JAVA -.->|"Send Alerts"| NOTIFY

    %% ==========================================
    %% Styling
    %% ==========================================
    style UI fill:#e34f26,color:#fff
    style N8N fill:#ff6600,color:#fff
    
    style CRAWLER fill:#3776ab,color:#fff
    style KAFKA fill:#231f20,color:#fff
    style DASH_API fill:#009688,color:#fff
    
    style NLP fill:#3776ab,color:#fff
    style JAVA fill:#6db33f,color:#fff
    
    style DB fill:#47A248,color:#fff
```

## Component Descriptions
1. **Real-Time Intelligence Feed**
- nwes-crawler:Kafka Producer role, async python service continuous fetches RSS feeds.<br>
- Kafka Broker: Act as the central message queue to ensure reliable.<br>
- dashboard-api: Kafka consumer role, maintains the latest news state, and provide UI display and manage RSS

2. **Client View (Frontend & Trigger)** <br>
monitor the real-time threat feed and submit specific news URLs. This interface sends a POST request to an n8n Webhook, which initiates the entire automation sequence.<br>

3. **Python Analyzer (AI Computation Core)** <br>
This subsystem handles the heavy lifting of data processing:<br>

- Content Scraping: Utilizes the Jina Reader API to clean and fetch web content.<br>
- LLM Summarization: Uses the Gemini API to generate concise, actionable summaries.<br>
- Similarity Analysis: Employs Word2Vec to calculate the semantic relationship between the news content and specific customer infrastructure keywords.<br>

4.  **Java Dispatcher (Backend & Notification)** <br>
A Spring Boot application responsible for the final delivery:<br>
Data Management: Queries MongoDB Atlas to retrieve relevant customer contact information and tech stacks.<br>
Alert Dispatch: Sends real-time notifications via SMTP (Outlook) or Teams Webhooks based on the impact analysis results.
