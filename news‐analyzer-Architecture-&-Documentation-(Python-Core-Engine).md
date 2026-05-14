# news-analyzer Architecture & Documentation (Python Core Engine)
## Module Responsibilities
The news-analyzer serves as the "AI Computing Brain" of the system, primarily responsible for semantic analysis and summary generation. It        is invoked by n8n via REST API(HTTP POST) and returns comprehensive data in JSON format.

## Sequence Diagram
The following diagram illustrates the internal process when n8n triggers the Python analysis engine:

```mermaid
sequenceDiagram
    autonumber
    participant UI as Frontend UI
    participant n8n as n8n Engine
    participant Py as NLP API Service (Python :8000)
    participant DB as MongoDB Atlas

    UI->>n8n: Trigger Webhook (News URL)
    n8n->>Py: HTTP POST /analyze

    activate Py
    Py->>Py: 1. Fetch Content (Jina Reader)
    Py->>Py: 2. Generate Summary (Gemini API)
    Py->>DB: 3. Fetch Client Tech Features
    Py->>Py: 4. Semantic Match (Word2Vec)
    Py-->>n8n: Return JSON Payload
    deactivate Py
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