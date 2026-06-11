# Deployment Guide — ResearchPilot AI Agent

This guide outlines step-by-step instructions for deploying ResearchPilot in production.

---

## 1. Frontend Deployment (Vercel)

Vercel is the recommended platform for hosting the frontend React application.

### Step-by-Step Vercel Setup:
1. Log in to your [Vercel Dashboard](https://vercel.com).
2. Click **Add New** > **Project** and link your GitHub repository.
3. In the directory settings, set the **Root Directory** of the project to `frontend`.
4. Ensure the **Framework Preset** is detected as **Vite** (otherwise, select it from the dropdown).
5. Review the default build settings:
   * **Build Command**: `npm run build`
   * **Output Directory**: `dist`
   * **Install Command**: `npm install`
6. Add environment variables if your frontend API client relies on compile-time variables:
   * **`VITE_API_BASE_URL`**: Set this to the public URL of your backend server (e.g. `https://research-pilot-api.onrender.com`). *Note: Do not add a trailing slash.*
7. Click **Deploy**. Vercel will build the static bundle and assign a public `.vercel.app` domain.

---

## 2. Backend Deployment Option A (Render)

Render is excellent for hosting FastAPI applications with persistent storage volumes.

### Step-by-Step Render Setup:
1. Go to your [Render Dashboard](https://dashboard.render.com) and click **New** > **Web Service**.
2. Connect your GitHub repository.
3. Configure the following details:
   * **Name**: `research-pilot-backend`
   * **Root Directory**: `backend`
   * **Language**: `Python 3`
   * **Branch**: `main`
   * **Build Command**: `pip install -r requirements.txt`
   * **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port 10000` *(Render sets the port automatically, but binding to 0.0.0.0 ensures it captures traffic)*
4. Under **Advanced**, add a **Persistent Volume**:
   * **Name**: `research-data`
   * **Mount Path**: `/opt/render/project/src/data` (This ensures sqlite databases, ChromaDB vectors, and uploaded PDFs survive backend container updates).
5. Add the **Environment Variables**:
   * `DATABASE_URL`: `sqlite:////opt/render/project/src/data/research_pilot.db` (If using SQLite) or a PostgreSQL connection string (`postgresql://user:pass@host/db`).
   * `CHROMA_DB_PATH`: `/opt/render/project/src/data/chroma_db`
   * `UPLOAD_DIR`: `/opt/render/project/src/data/uploads`
   * `GROQ_API_KEY`: *(Your Groq API key)*
   * `GEMINI_API_KEY`: *(Optional, your Gemini API key)*
   * `JWT_SECRET`: *(A secure, randomly generated string)*
   * `PROJECT_NAME`: `ResearchPilot AI Agent`
6. Click **Create Web Service**.

---

## 3. Backend Deployment Option B (Railway)

Railway is a quick, developer-friendly platform with PostgreSQL built-in.

### Step-by-Step Railway Setup:
1. Go to your [Railway Dashboard](https://railway.app) and click **New Project** > **Deploy from GitHub repo**.
2. Select your repository.
3. Under the Service Settings:
   * Set **Root Directory** to `backend`.
   * Set **Build Command** to `pip install -r requirements.txt`.
   * Set **Start Command** to `uvicorn app.main:app --host 0.0.0.0 --port $PORT`.
4. Add the required environment variables:
   * `PORT`: `8080` (Railway injects this automatically)
   * `DATABASE_URL`: Let Railway create a PostgreSQL instance, then bind the backend's `DATABASE_URL` variable to Railway's `${{Postgres.DATABASE_URL}}` variable.
   * `CHROMA_DB_PATH`: `data/chroma_db`
   * `UPLOAD_DIR`: `data/uploads`
   * `GROQ_API_KEY`: *(Your Groq API key)*
   * `JWT_SECRET`: *(A secure random token)*
5. To enable persistent file storage (for ChromaDB and SQLite database if PostgreSQL is not used), add a **Volume** in Railway and mount it to `/app/backend/data`.
6. Click **Deploy**.

---

## 4. Production Post-Deployment Security Checklist

Before sharing your public URL, ensure the following steps are performed:

1. **CORS Restrictions**:
   In `backend/app/main.py`, replace `allow_origins=["*"]` with your specific frontend domain:
   ```python
   app.add_middleware(
       CORSMiddleware,
       allow_origins=["https://your-app.vercel.app"],
       allow_credentials=True,
       allow_methods=["*"],
       allow_headers=["*"],
   )
   ```
2. **JWT Secret Rotation**:
   Never use `"CHANGE_ME_SUPER_SECRET_JWT"` in production. Generate a hex token using a secure generator:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```
3. **Database Selection**:
   SQLite is great for local development, but in production, PostgreSQL is highly recommended to handle concurrent API requests. Provision a database on Render, Railway, or Supabase, and supply its connection string to the `DATABASE_URL` environment variable.
