# 🛡️ Brand Guardian: Compliance QA Pipeline

## 🚀 Overview
**Brand Guardian** is an automated Video Compliance QA pipeline designed to audit video content against regulatory guidelines. It transforms unstructured video data (transcripts, OCR) into structured, auditable compliance reports using a **RAG (Retrieval-Augmented Generation)** architecture orchestrated by **LangGraph**.

This system is built for **production-grade observability**, leveraging **Azure AI Services** and **LangSmith** for full traceability of the decision-making process.

## 🏗️ Architecture

The pipeline is modeled as a Directed Acyclic Graph (DAG) using LangGraph:

```mermaid
graph TD
    START --> Indexer
    Indexer[🎥 Node: Indexer<br/>(Azure Video Indexer)] --> Auditor
    Auditor[🔍 Node: Auditor<br/>(RAG + Azure OpenAI)] --> END
    
    subgraph "Ingestion & Indexing"
    Indexer -->|Upload| AVI[Azure Video Indexer]
    AVI -->|Extract| OCR[OCR Text]
    AVI -->|Extract| Transcript[Transcript]
    end
    
    subgraph "Compliance Reasoning"
    Transcript & OCR -->|Query| Search[Azure AI Search]
    Search -->|Retrieve Rules| Context[Regulatory Context]
    Context -->|Analyze| LLM[Azure OpenAI (GPT-4o)]
    LLM -->|Generate| Report[JSON Compliance Report]
    end
```

###  Sequence Diagram
This diagram illustrates the flow of data from ingestion to report generation.

```mermaid
sequenceDiagram
    participant User
    participant API as FastAPI Server
    participant Graph as LangGraph Workflow
    participant Indexer as Azure Video Indexer
    participant Search as Azure AI Search
    participant LLM as Azure OpenAI (GPT-4o)

    User->>API: POST /audit (video_url)
    API->>Graph: Invoke Workflow
    
    rect rgb(240, 248, 255)
    note right of Graph: Phase 1: Ingestion
    Graph->>Indexer: Upload Video
    Indexer-->>Graph: Status: Processing...
    loop Polling
        Graph->>Indexer: Check Status
        Indexer-->>Graph: Status: Processed
    end
    Indexer-->>Graph: Return Transcript & OCR
    end

    rect rgb(255, 240, 245)
    note right of Graph: Phase 2: Audit
    Graph->>Search: Vector Search (Transcript + OCR)
    Search-->>Graph: Relevant Compliance Rules
    Graph->>LLM: Analyze Content vs Rules
    LLM-->>Graph: JSON Compliance Report
    end

    Graph-->>API: Final Audit Result
    API-->>User: JSON Response (Pass/Fail)
```

## 🧩 Pipeline Workflow

1.  **Ingestion (`index_video_node`)**:
    *   Accepts a YouTube URL.
    *   Downloads the video locally (using `yt-dlp`).
    *   Uploads to **Azure Video Indexer**.
    *   Waits for processing to complete.
    *   Extracts **Transcript** and **OCR** (On-Screen Text) data.

2.  **Auditing (`audit_content_node`)**:
    *   Constructs a search query from the transcript and OCR.
    *   Retrieves relevant compliance rules from **Azure AI Search** (Vector Search).
    *   Constructs a prompt with the Video Metadata, Transcript, OCR, and Retrieved Rules.
    *   Invokes **Azure OpenAI (GPT-4o)** to strictly evaluate content against the rules.
    *   Outputs a **deterministic JSON** report classifying violations by severity and category.

## 🛠️ Tech Stack & Services

*   **Orchestration**: [LangGraph](https://langchain-ai.github.io/langgraph/)
*   **LLM**: Azure OpenAI (GPT-4o)
*   **Vector Database**: Azure AI Search
*   **Video Processing**: Azure Video Indexer
*   **Backend API**: FastAPI
*   **Observability**:
    *   **Tracing**: LangSmith (for LLM/Graph internals)
    *   **Telemetry**: Azure Application Insights (OpenTelemetry) for system metrics & logs.

## 📋 Prerequisites

Ensure you have the following services set up and environment variables configured in `.env`:

### 1. Azure AI Services
*   **Azure OpenAI**: Endpoint, API Key, Deployment Name (GPT-4o), Embedding Deployment.
*   **Azure AI Search**: Endpoint, API Key, Index Name.
*   **Azure Video Indexer**: Account ID, Location, Subscription ID, Resource Group.

### 2. Observability
*   **LangSmith**: API Key (for tracing graph execution).
*   **Azure Monitor**: Connection String (for application telemetry).

### 3. Environment Variables (`.env`)
```ini
# Azure OpenAI
AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_ENDPOINT=...
AZURE_OPENAI_API_VERSION=...
AZURE_OPENAI_CHAT_DEPLOYMENT=...

# Azure AI Search
AZURE_SEARCH_ENDPOINT=...
AZURE_SEARCH_API_KEY=...
AZURE_SEARCH_INDEX_NAME=...

# Azure Video Indexer
AZURE_VI_ACCOUNT_ID=...
AZURE_VI_LOCATION=...
AZURE_SUBSCRIPTION_ID=...
AZURE_RESOURCE_GROUP=...
AZURE_VI_NAME=...

# Azure Monitor (OpenTelemetry)
APPLICATIONINSIGHTS_CONNECTION_STRING=...

# LangSmith (Tracing)
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"
LANGCHAIN_API_KEY=...
LANGCHAIN_PROJECT="brand-guardian-compliance"
```

## 🚀 How to Run

### Installation
```bash
pip install -r requirements.txt
```

### Option 1: CLI Simulation
Runs a single pass verification on a hardcoded or input video.
```bash
python main.py
```

### Option 2: API Server
Starts the FastAPI server to accept audit requests.
```bash
uv run uvicorn backend.src.api.server:app --reload
```
*   **Swagger Docs**: `http://localhost:8000/docs`
*   **Audit Endpoint**: `POST /audit`

## 📊 Observability & LangSmith

### How we use LangSmith
LangSmith is integrated natively via LangChain/LangGraph. By setting `LANGCHAIN_TRACING_V2=true`, every run is traced.
*   **View Traces**: Go to your LangSmith project to see the exact input/output of the `Auditor` node, retrieval chunks, and LLM reasoning.
*   **Debug**: Identify why a specific violation was flagged (or missed) by inspecting the retrieved context.

### Azure Application Insights
The generic `telemetry.py` module auto-instruments FastAPI.
*   **Logs**: Check the `brand-guardian-telemetry` logger.
*   **Performance**: View request latency and dependency calls (to Azure OpenAI/Search) in the Azure Portal.

## 📂 Project Structure
```
ComplianceQAPipeline/
├── azure_functions/       # Azure Function App (Trigger-based execution)
├── backend/
│   ├── src/
│   │   ├── api/           # FastAPI routes & Telemetry
│   │   ├── graph/         # LangGraph logic (Nodes, Edges, State)
│   │   ├── services/      # Wrappers for Azure Video Indexer, etc.
│   │   └── utils/
│   └── tests/
├── main.py                # CLI Entry point
├── pyproject.toml         # Dependencies
└── requirements.txt       # Frozen dependencies
```
