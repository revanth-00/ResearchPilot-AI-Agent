# ResearchPilot AI Agent — Technical Architecture

This document describes the high-level architecture, module breakdown, data models, and system flows of **ResearchPilot**.

---

## 1. High-Level System Overview

ResearchPilot is built on a modular, decoupled architecture separating the user interface from the API service, database backend, and vector database retrieval system.

```mermaid
graph LR
    User([User Client]) <--> Frontend[React SPA / TypeScript]
    Frontend <--> |HTTP / JSON / JWT| API[FastAPI Backend]
    
    subgraph FastAPI Service
        API --> Config[Pydantic Config]
        API --> Auth[JWT Security Service]
        API --> LLM[LLM Orchestrator & Firewall]
        API --> DB[(SQLite / PostgreSQL)]
        API --> Chroma[(ChromaDB Vector Store)]
    end
```

---

## 2. Directory Layout & Components

* **`frontend/`** — React application powered by Vite, TypeScript, and Tailwind CSS.
* **`backend/`** — FastAPI ASGI server containing application routes, business services, and database configuration.
* **`data/`** — Git-ignored directory storing local database binaries (`research_pilot.db`), PDF uploads, and ChromaDB vector files.
* **`docs/`** — Project architecture, deployment instructions, and recruiter guides.

---

## 3. Backend Module Breakdown (FastAPI)

### Entry Point (`backend/app/main.py`)
* Automatically creates database tables on startup using SQLAlchemy models.
* Registers endpoints under the `/api/v1` namespace.
* Enforces Cross-Origin Resource Sharing (CORS) rules.
* Launches an asynchronous LLM provider diagnostic check in the background upon boot.

### Core Configuration (`backend/app/core/config.py`)
* Leverages Pydantic Settings for environment configuration.
* Asserts validation of required directories (`UPLOAD_DIR` and `CHROMA_DB_PATH`) and creates them dynamically if missing.
* Centralizes system secrets (JWT keys, password hashing salts, and model names).

### Authentication & Router Structure (`backend/app/routers/`)
* **`auth.py`**: Handles user registration, login, token refresh, and OTP generation/validation.
* **`workspaces.py`**: Implements Workspace CRUD. All operations verify that the authenticated user owns or has access to the workspace.
* **`papers.py`**: Manages document uploads, handles text extraction, initiates recursive vector splitting, and populates the vector store.
* **`chat.py`**: Handles persistent session threads, enabling renaming, pinning, and retrieval of chat history.
* **`assistant.py`**: Orchestrates workspace assistant actions.

### Ingestion & Vector Service (`backend/app/services/vector_service.py`)
* Chunks document text and pushes embeddings to a local ChromaDB collection.
* Provides semantic search queries filtered by `workspace_id` and optional `paper_id`.

### LLM Orchestrator & Guardrails (`backend/app/services/llm_service.py`)
* Manages multi-provider configurations (Groq primary, Gemini, OpenRouter, and Ollama).
* Implements robust exception handling to failover gracefully to backup models if a primary provider is throttled or fails.

---

## 4. Grounding & Ingestion Flow

The sequence diagram below shows how raw documents are converted into searchable vectors:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant FE as React Frontend
    participant BE as FastAPI Backend
    participant DB as SQL DB
    participant Chroma as ChromaDB
    
    User->>FE: Upload PDF (Workspace WS)
    FE->>BE: POST /api/v1/papers/upload
    BE->>BE: Extract Text (PyPDF)
    BE->>DB: Save Paper Record (Status: parsing)
    BE->>BE: Chunk Text (Recursive Character Split)
    BE->>Chroma: Add chunks with metadata (workspace_id, paper_id)
    BE->>DB: Update Paper Record (Status: ready)
    BE->>FE: Return upload success
    FE->>User: Display document in Workspace list
```

---

## 5. RAG Query & Hallucination Firewall Flow

When a user submits a query to the chat assistant, the request proceeds through the retrieval pipeline and passes through the validation firewall:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant FE as React Frontend
    participant BE as FastAPI Backend
    participant Chroma as ChromaDB
    participant LLM as LLM Orchestrator
    
    User->>FE: Ask question inside workspace WS
    FE->>BE: POST /api/v1/chat/message
    BE->>Chroma: Query similar chunks filtered by workspace_id
    Chroma-->>BE: Return top-K text chunks
    BE->>BE: Inject chunks into Grounding System Prompt
    BE->>LLM: Send system prompt + user question
    LLM-->>BE: Return raw synthesis response + claimed sources
    BE->>BE: Run Hallucination Audit (cross-verify claims against raw chunks)
    BE->>BE: Format Response (append verified citation map + audit statistics)
    BE->>FE: Send JSON response containing Markdown text & audit metadata
    FE->>User: Display formatted response with highlighted citation tags
```

---

## 6. Conceptual Data Model

ResearchPilot uses an ORM schema centered around users and workspaces:

* **User**: Standard user profile, hashed password, API configuration.
* **Workspace**: Scoped containers owned by users to keep different topics or projects separated.
* **Paper**: Ingested PDFs/Texts belonging to a Workspace, including file paths and processing status.
* **ChatSession**: Persistent conversation threads associated with a specific Workspace.
* **ChatMessage**: Single exchange in a chat session containing the role (user/assistant) and the text content.
* **SecurityLog & PasswordResetOTP**: Record security actions and manage password reset authentication tokens.

---

## 7. Scaling and Production Architecture

To scale this application in production:
1. **Database**: Swap the local SQLite backend for a managed **PostgreSQL** instance by changing `DATABASE_URL` in the environment variables.
2. **Vector Store**: For large-scale documents, migrate ChromaDB from a local directory instance to a client-server setup or a managed vector engine (e.g. pgvector, Pinecone).
3. **CORS Lockdowns**: Tighten the allowed origin list from `"*"` to the specific domain where the frontend is deployed.
4. **Volume Mounting**: Platforms like Render, Railway, or Fly.io require mounting a persistent directory at `data/` to keep uploads and local DB files across deployments.
