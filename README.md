# ResearchPilot AI Agent

An production-grade, evidence-grounded research assistant that helps you **upload papers**, build a **searchable vector knowledge base**, and generate **grounded answers and research artifacts** with explicit citation mapping and automated hallucination auditing.

<p align="center">
  <img src="https://img.shields.io/badge/RAG-Evidence--First-00E676?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Evidence-First" />
  <img src="https://img.shields.io/badge/Agent-Autonomous-2979FF?style=for-the-badge" alt="Autonomous Agent" />
  <img src="https://img.shields.io/badge/Status-Recruiter--Ready-FFD600?style=for-the-badge" alt="Recruiter-Ready" />
</p>

## Tech Stack Badges

<p align="center">
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/FastAPI-0.110-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PostgreSQL-Ready-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Gemini_AI-1.5_Flash-4285F4?style=flat-square&logo=google&logoColor=white" alt="Gemini AI" />
  <img src="https://img.shields.io/badge/ChromaDB-Vector_Store-FF6F00?style=flat-square&logo=git&logoColor=white" alt="ChromaDB" />
</p>

---

## 📌 Project Overview

**ResearchPilot** is a full-stack Retrieval-Augmented Generation (RAG) AI agent designed for researchers, analysts, and students. By scope-binding documents within isolated **workspaces**, ResearchPilot ensures queries retrieve only contextually-relevant evidence. It prevents typical LLM hallucinations by passing retrieved text chunks through a custom **Hallucination Firewall**, producing grounded answers with exact source citations and a summary audit.

---

## ⚡ Key Features

- **Workspace-Scoped Evidence Isolation**: Upload, parse, and partition academic PDFs and texts within sandboxed workspaces.
- **Hybrid Multi-Provider Orchestration**: Seamless integration with **Groq** (primary), **Google Gemini**, **OpenRouter**, and **Ollama** (local), backed by dynamic diagnostic health checks and graceful fallbacks.
- **Evidence-First Retrieval**: Vectorized retrieval powered by ChromaDB embeddings ensures only source-grounded snippets shape the LLM prompt.
- **Automated Hallucination Firewall**: Post-processes generation to audit and label claims as *Grounded*, *Inferred*, or *Unsupported* with structured counts and direct citation links.
- **Robust Authentication**: JWT-based session security and password-reset OTP flows (SMTP integrated, fallback to logs).
- **Persistent Chat Management**: Fully persistent threads allowing user-guided renaming, pinning, and deleting of research history.

---

## 🏗️ AI Agent Architecture

ResearchPilot follows an evidence-first architecture where the LLM is restricted from using its general pre-trained knowledge for facts. Instead, it operates strictly as a synthesis engine over retrieved snippets.

```mermaid
graph TD
    %% Ingestion Flow
    subgraph Ingestion
        A[PDF / Text Paper] --> B[PyPDF Text Extraction]
        B --> C[Recursive Chunking]
        C --> D[(ChromaDB Vector Store)]
        C --> E[(SQL Metadata Store)]
    end

    %% Query & Guardrail Flow
    subgraph Retrieval & Synthesis
        F[User Query] --> G[Vector Search in ChromaDB]
        G --> H{Context Found?}
        H -- Yes --> I[Construct Grounded Context Prompt]
        H -- No --> J[Notify User: Insufficient Evidence]
        I --> K[Orchestrated LLM Call]
        K --> L[Hallucination Firewall Audit]
        L --> M[Grounded Response + Citations & Audit Report]
    end
    
    style Ingestion fill:#f9f,stroke:#333,stroke-width:2px
    style Retrieval & Synthesis fill:#bbf,stroke:#333,stroke-width:2px
```

1. **Ingest**: Papers uploaded by the user are chunked, vectorized, and stored in **ChromaDB**, while metadata persists in SQLite/PostgreSQL.
2. **Retrieve**: User queries initiate a vector similarity search scoped specifically to the active workspace.
3. **Filter**: The **Hallucination Firewall** parses the generated response, verifying that each claim corresponds directly to a source chunk.

---

## 📁 Repository Structure

```text
research-pilot/
│
├── frontend/               # React + TypeScript SPA (Vite, Tailwind CSS)
│   ├── src/                # Components, hooks, state, router
│   ├── public/             # Static assets
│   └── package.json        # Frontend manifest & dependencies
│
├── backend/                # FastAPI Application
│   ├── app/
│   │   ├── core/           # Security, environment configs
│   │   ├── routers/        # Auth, workspaces, papers, chat, system APIs
│   │   └── services/       # LLM orchestrator, ChromaDB vector service
│   ├── requirements.txt    # Python dependencies (verified Python 3.13 ready)
│   └── research_pilot.db   # Local SQLite Database (git-ignored)
│
├── docs/                   # Architecture, Deployment, Recruiter Guides
│   ├── ARCHITECTURE.md     # In-depth module and data-flow documentation
│   ├── DEPLOYMENT.md       # Multi-platform deployment guides
│   └── RECRUITER_FRIENDLY.md # Key highlights for interview prep
│
├── .env.example            # Safe environment template
├── .gitignore              # Multi-stack exclusion configuration
├── LICENSE                 # MIT License file
└── README.md               # Main project overview
```

---

## ⚙️ Installation & Local Setup

### Prerequisites
* **Python**: `3.10` - `3.13`
* **Node.js**: `18.x` - `22.x`

### 1. Clone the Repository
```bash
git clone https://github.com/revanth-00/ResearchPilot-AI-Agent.git
cd ResearchPilot-AI-Agent
```

### 2. Set Up Backend (FastAPI)
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment:
   ```bash
   # On Windows (PowerShell/CMD)
   python -m venv venv
   venv\Scripts\activate

   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```
4. Copy the environment variables:
   ```bash
   copy ..\.env.example .env   # Windows
   cp ../.env.example .env     # macOS/Linux
   ```
5. Open backend `.env` and fill in your API keys (e.g. `GROQ_API_KEY`, `GEMINI_API_KEY`).
6. Run the FastAPI development server:
   ```bash
   python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```
   The API docs will be interactive and live at `http://localhost:8000/docs`.

### 3. Set Up Frontend (React)
1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install packages:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

---

## 🚀 Deployment Instructions

Full details can be found in [docs/DEPLOYMENT.md](file:///c:/Users/muler/Downloads/research-pilot%20(3)/research-pilot/docs/DEPLOYMENT.md).

### Frontend (Vercel)
1. Import your repository in Vercel.
2. Select **Vite** as the framework preset.
3. Configure the output directory as `dist`.
4. Add environment variables if your code uses base URL configuration (e.g. `VITE_API_BASE_URL`).

### Backend (Render / Railway)
1. Create a Web Service linked to the repository.
2. Specify the Root Directory as `backend`.
3. Set the Build Command: `pip install -r requirements.txt`.
4. Set the Start Command: `uvicorn app.main:app --host 0.0.0.0 --port 8000`.
5. Attach a persistent volume to preserve ChromaDB (`CHROMA_DB_PATH`) and uploaded documents (`UPLOAD_DIR`).
6. Configure environment variables like `DATABASE_URL` (switch to PostgreSQL in production) and API keys.

---

## 📸 Screenshots

*Prepare your portfolio showcase by adding screenshots of the application:*

| Workspace Dashboard | Grounded Chat & Citations |
| :---: | :---: |
| *[Add Login & Workspaces UI]* | *[Add Chat Window with Firewall Audit]* |

*Place your UI screenshots under a `public/` or `assets/` folder and link them here to impress recruiters immediately!*

---

## 🔮 Future Scope

- **Alembic Database Migrations**: Out-of-the-box SQL schema upgrade scripts.
- **Production PostgreSQL Integration**: Moving from local SQLite to scalable PostgreSQL storage.
- **CORS Lockdowns**: Tightening API request origins for enhanced security.
- **Multi-Tenant vector partitioning**: Advanced security boundaries for enterprise data access.
- **Rich Document Parsing**: Section-aware vector indexing for more granular retrieval.

---

## 🤝 Contributors

* **Revanth** - Lead developer ([revanth-00](https://github.com/revanth-00))
