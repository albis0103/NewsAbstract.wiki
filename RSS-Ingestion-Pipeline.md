# RSS Ingestion Pipeline
## Module Responsibilities
The RSS Ingestion Pipeline serves as the "Front Gate" of the SecOps Intelligence platform. It is a decoupled, asynchronous data supply chain responsible for continuous threat intelligence gathering, message buffering, and serving real-time alerts to the frontend dashboard.<br><br>

This pipeline ensures that security analysts see the latest threats the moment they are published, without needing to manually refresh or submit URLs.<br><br>

## Pipeline Architecture & Data Flow
The pipeline follows a Producer-Consumer pattern mediated by a message broker to ensure high availability and system resilience.<br>

```mermaid
graph LR
    %% External Input
    RSS(("External RSS Feeds <br/> (XML)"))

    subgraph Ingestion_Pipeline ["RSS Ingestion Pipeline (Docker)"]
        CRAW["news-crawler <br/> (Python / requests)"]
        KAFKA(("Kafka Broker <br/> (KRaft Mode)"))
        API["dashboard-api <br/> (FastAPI / BFF)"]
    end

    subgraph Storage_Presentation ["Storage & Presentation"]
        DB[("MongoDB Atlas")]
        UI["Analyzer UI <br/> (HTML/JS)"]
    end

    %% Flow Connections
    RSS -.->|"1. Fetch XML"| CRAW
    CRAW -->|"2. Produce JSON <br/> (raw-security-news)"| KAFKA
    KAFKA -->|"3. Consume Stream"| API
    
    API <-->|"4. Sync Configs"| DB
    UI <-->|"5. REST /api/news"| API

    %% Styling
    style KAFKA fill:#231f20,color:#fff
    style CRAW fill:#3776ab,color:#fff
    style API fill:#009688,color:#fff
    style DB fill:#47A248,color:#fff
```

## Component Descriptions
### 1. news-crawler (The Producer)

A lightweight Python service that acts as the data harvester.

- Asynchronous Polling: Periodically checks the RSS URLs stored in MongoDB Atlas.

- Resilience Logic: Implements connection retry loops to ensure it waits for the Kafka Broker to be fully ready before sending data.

- Data Transformation: Parses raw RSS XML into structured JSON objects (Title, Link, Summary, Categories).

### 2. Kafka Broker (The Backbone)

A high-performance message queue that decouples data ingestion from application logic.<br>

- Topic: raw-security-news.

- Mode: Runs in KRaft Mode (Zookeeper-less) for simplified container orchestration.

- Persistence: Acts as a buffer, allowing the API to go offline without losing incoming threat events.

### 3. dashboard-api (The BFF / Consumer)

A FastAPI-based Backend-for-Frontend that bridges the streaming data to the web interface.
<br>
- Background Consumer: Runs a dedicated thread to consume messages from Kafka using the earliest offset policy to avoid data loss.

- In-Memory Cache: Maintains the latest_news queue (limited to 50 items) for rapid frontend rendering.

- Source Management: Provides RESTful endpoints (POST/DELETE) for managing RSS sources in MongoDB.



```mermaid
sequenceDiagram
    autonumber
    participant RSS as Security Feed
    participant Craw as news-crawler
    participant Kaf as Kafka Broker
    participant API as dashboard-api
    participant UI as Analyzer UI

    Craw->>RSS: Request RSS XML
    RSS-->>Craw: Return XML Content
    Craw->>Kaf: Produce(JSON Payload)
    
    Note over API: Background Thread Active
    Kaf->>API: Consume(New Message)
    API->>API: Update latest_news[] (Memory)
    
    UI->>API: GET /api/news (Polling)
    API-->>UI: Return latest_news (JSON)
    Note over UI: Render Grid Cards
```