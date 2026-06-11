# Recruiter & Interview Cheat Sheet — ResearchPilot

This document summarizes the core engineering concepts, architecture trade-offs, and features implemented in **ResearchPilot**. Use this as a reference guide during technical screenings and behavioral interviews.

---

## 🚀 The 30-Second Elevator Pitch
> *"ResearchPilot is a production-grade full-stack AI research agent that implements Workspace-scoped Retrieval-Augmented Generation (RAG). To guarantee reliable factual synthesis, the agent runs all generations through an automated, claim-by-claim Hallucination Firewall, producing precise source citations and grounding metadata instead of relying on generic, hallucination-prone LLM conversations."*

---

## 🛠️ Key Technical Highlights for Interviews

When asked: *"Tell me about a challenging backend or AI project you built,"* talk about:

### 1. The RAG Ingestion Pipeline & Semantic Scopes
* **The Problem**: General RAG pipelines mix up documents across different projects, causing irrelevant context retrieval.
* **The Solution**: Implemented **Workspace-scoped vector partitioning** in ChromaDB. Metadata tags (`workspace_id`) are applied to every vectorized chunk, ensuring documents stay isolated and search spaces remain clean and secure.
* **The Tech**: FastAPI backend, PyPDF parsing, recursive text splitting, ChromaDB vector collections.

### 2. Multi-Provider LLM Orchestration & Resilience
* **The Problem**: Relying on a single LLM API leaves the system vulnerable to rate limits (HTTP 429) or vendor outages.
* **The Solution**: Built a custom multi-provider wrapper service. It defines **Groq** as the primary engine and implements dynamic, asynchronous health checking. In the event of a provider failure, the application degrades gracefully or fails over to **Google Gemini**, **OpenRouter**, or a local **Ollama** server.

### 3. Automated Hallucination Firewall & Claim Audit
* **The Problem**: LLMs generate responses that look correct but contain subtle untruths (hallucinations).
* **The Solution**: Built a validation filter that executes post-generation. The service maps statements in the LLM's answer back to the exact text offsets of retrieved ChromaDB chunks. Claims that cannot be verified are labeled, counts of *Grounded*, *Inferred*, and *Unsupported* claims are compiled, and a structured audit report is returned alongside the generated response.

### 4. Enterprise-Ready Security & Session Mechanics
* **The Problem**: Session history needs to be persistent, private, and secure.
* **The Solution**: Integrated JWT-based authentication combined with an OTP-based password reset security flow. The backend schema handles persistent conversation states, thread renaming, and pinning.

---

## 🧠 Architecture & Tech Stack Decisions

| Technology | Selected For | Alternative Considered | Trade-Off Rationale |
| :--- | :--- | :--- | :--- |
| **FastAPI** | High-performance, async Native, Pydantic type validation | Express.js / Django | FastAPI provides native async support, automatic OpenAPI/Swagger generation, and clean Pydantic schema validation which aligns with Python-centric AI/data pipelines. |
| **ChromaDB** | Local persistence, fast setup, lightweight metadata filtering | Pinecone / pgvector | ChromaDB is excellent for self-contained local developer instances and prototypes. For large-scale production, moving to `pgvector` allows standard SQL queries and vector searches to share the same DB. |
| **React + Vite** | Hot module reloading (HMR), static asset compilation, modern SPA | Next.js | Vite compiles down to raw static assets suitable for free static hosting (Vercel/Netlify), removing the need for a Node.js server. |
| **SQLAlchemy** | Database agnostic ORM | Raw SQL Queries | Enables SQLite locally for easy developer onboarding, with a clean path to PostgreSQL in production via simple connection string overrides. |

---

## 💬 Sample Interview Q&As

### Q: *"How did you handle security/isolation in this multi-user system?"*
> **A**: *"I bound authentication tokens (JWT) to FastAPI route dependencies. For every operation (workspace manipulation, document upload, chat message creation), the backend runs a join query verifying that the authenticated user owns or has access to the specified workspace. No user can vector-query or read documents from another user's workspace."*

### Q: *"How does your RAG system handle large PDFs without running out of LLM context window?"*
> **A**: *"When a user uploads a PDF, we extract the text and chunk it recursively using overlapping character counts. Rather than feeding entire documents into the LLM, we calculate embeddings for these chunks, store them in ChromaDB, and perform semantic similarity searches against the user's query. We select only the top-K relevant chunks, fitting them comfortably into the LLM's context window."*
