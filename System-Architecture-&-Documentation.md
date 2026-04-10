# System Architecture & Documentation
## Overview
In a modern Security Operations Center (SOC), analysts are overwhelmed daily by a massive influx of security news and threat intelligence. This project is designed to fully automate the "News-to-Impact" workflow.<br><br>
By integrating a frontend UI, intermediary workflows, a Python-based AI analysis engine, and a Java backend dispatch system, we enable:
1.  **Automated Summarization** : Extracting core technical value from news articles.

2. **Semantic Correlation** : Mapping news keywords against customer technical profiles to identify affected entities.

3. **Prioritized Notification** : Generating lists of impacted customers and automatically dispatching alerts, significantly reducing the Mean Time to Acknowledge (MTTA).
## Core System Architecture
The system is divided into three major subsystems, with n8n acting as the "central brain" for process orchestration.
```mermaid
graph TB
    subgraph Client_Interface [Client View]
        UI[Analyzer UI - HTML/JS]
        N8N{n8n Workflow Engine}
    end

    subgraph Python_Analyzer [news-analyzer: python]
        PY_EXE[newsabstract.py]
        SUM[news_summary.py - Gemini API]
        SIM[similarity.py - Word2vec]
        
        PY_EXE --> SUM
        PY_EXE --> SIM
    end

    subgraph Java_Dispatcher [news-dispatcher: Spring Boot]
        JAR[Executable JAR <br>- Tomcat :8081]
        SVC[Dispatcher<br>Service]
        RP[CustomerRepository]


        CTL[Dispatcher<br>Controller]
        CTL --> SVC
        SVC --> RP
    end

    %% Data & External Services
    JINA((Jina Reader API))
    DB[(MongoDB Atlas)]
    SMTP[SMTP Service - Outlook]
    GEMINI((Gemini<br>LLM))

    %% Main Logic Flow
    UI -->|POST URL| N8N
    N8N <-->|Execute & Return JSON| PY_EXE
    PY_EXE -.->|Fetch Content| JINA
    SUM -.-> GEMINI
    N8N -->|1. java -jar| JAR
    N8N -->|2. POST /app/v1| CTL
    
    RP <-->|Query Customers| DB
    SVC -->|Send Alerts| SMTP

    %% Styling
    style N8N fill:#ff6600,color:#fff
    style Python_Analyzer fill:#3776ab,color:#fff
    style Java_Dispatcher fill:#6db33f,color:#fff
    style DB fill:#47A248,color:#fff
    style SMTP fill:#0078d4,color:#fff
```
## Component Descriptions
1. **Client View (Frontend & Trigger)** <br>
Users interact with a lightweight HTML/JS interface to submit news URLs. This interface sends a POST request to an n8n Webhook, which initiates the entire automation sequence.<br>

2. **Python Analyzer (AI Computation Core)** <br>
This subsystem handles the heavy lifting of data processing:<br>

- Content Scraping: Utilizes the Jina Reader API to clean and fetch web content.<br>
- LLM Summarization: Uses the Gemini API to generate concise, actionable summaries.<br>
- Similarity Analysis: Employs Word2Vec to calculate the semantic relationship between the news content and specific customer infrastructure keywords.<br>

3.  **Java Dispatcher (Backend & Notification)** <br>
A Spring Boot application responsible for the final delivery:<br>
Data Management: Queries MongoDB Atlas to retrieve relevant customer contact information and tech stacks.<br>
Alert Dispatch: Sends real-time notifications via SMTP (Outlook) or Teams Webhooks based on the impact analysis results.
