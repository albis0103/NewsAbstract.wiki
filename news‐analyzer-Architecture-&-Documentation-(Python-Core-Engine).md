# news-analyzer Architecture & Documentation (Python Core Engine)
## Module Responsibilities
The news-analyzer serves as the "AI Computing Brain" of the system, primarily responsible for semantic analysis and summary generation. It does not expose a direct API; instead, it is invoked by n8n via terminal commands (Execute Command) and returns comprehensive data in JSON format.

## Sequence Diagram
The following diagram illustrates the internal process when n8n triggers the Python analysis engine:

```mermaid
sequenceDiagram
    autonumber
    participant UI as Analyzer UI (HTML)
    participant n8n as n8n Webhook
    participant Py as SecOps Core Engine (Python)
    participant Res as Response Node (HTML)

    UI->>n8n: POST News URL
    n8n->>Py: Execute newsabstract.py --url [URL]
    
    activate Py
    Note over Py: (Internal Pipeline)
    Py->>Py: 1. Fetch Content (via Jina Reader API)
    Py->>Py: 2. Generate News Summary (news_summary.py, via Gemini API)
    Py->>Py: 3. Extract Keywords & Match (silimarity.py, via Word2vec and cosine similarity)
    Py-->>n8n: Return Integrated Analysis (Full JSON)
    deactivate Py

    n8n-->>Res: Pass Analysis Data
    Res-->>Res: Render Dashboard (Top 20 Customers)
```
## Core Script Descriptions
- newsabstract.py: The main entry point of the program. It coordinates other scripts and begins by fetching the news content through the Jina Reader API.
- news_summary.py: Sends the fetched content to the Gemini API, utilizing the LLM to extract key technical insights and generate a summary.
- similarity.py: Utilizes Word2Vec models and Cosine Similarity to perform semantic comparisons between threat keywords extracted from the news and customer profiles in the database. This identifies the customers most likely to be affected.

## Required Environment Variables
To ensure n8n can correctly drive the Python engine and access external APIs, the following environment variables must be configured:
- GEMINI_API_KEY: Used to access the Google Gemini LLM.
- JINA_API_KEY: Used to access Jina Reader for web scraping/parsing.
- PYTHONIOENCODING="utf-8": Ensures that no Chinese character encoding crashes (UnicodeEncodeError) occur when n8n cap