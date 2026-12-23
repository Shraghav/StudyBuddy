# StudyBuddy

An AI study companion that turns PDFs and lecture notes into streaming Q&A with page citations and adaptive multiple-choice quizzes.

## Features

- **Auth & Security:** Supabase Auth (JWT), PostgreSQL user sync trigger
- **Document Management:** PDF upload, cloud storage, rename, and batch delete.
- **Hybrid PDF Parsing:** PyMuPDF for digital text with RapidOCR fallback for scanned pages/diagrams, plus recursive chunking and vector indexing.
- **Streaming RAG Chat:** Real-time SSE answers from top-5 `pgvector` matches, exact page-level citations, document-bound chat sessions, rename, and batch delete.
- **Async Quiz Engine:** Background generation (up to 5 MCQs, Easy/Medium/Hard, optional focus topic), status polling, stepped UI, and instant scoring with explanations.
- **Caching:** Redis for document lists, chat history, quiz sidebar, and extracted chunks, with an in-memory fallback.

## Tech Stack

- **Backend:** FastAPI (Python 3.11+), SQLAlchemy, Asyncpg, LangChain
- **AI & Embeddings:** ChatGroq (`openai/gpt-oss-20b`), Google Gemini (`gemini-embedding-001`, 768-dim)
- **Database & Storage:** Supabase (Auth, Storage, PostgreSQL + `pgvector`)
- **Caching:** Redis (with in-memory fallback)
- **Mobile:** React Native, TypeScript, Expo, Axios
- **Web:** React 18, TypeScript, Vite, Material-UI, Server-Sent Events (SSE)

## RAG Benchmark

Tested across a DBMS cheatsheet (45 pages) and a React JSX cheatsheet (7 pages) — details in `backend/architecture_evaluation/docs_evaluation.md`:

- **MRR:** 0.975
- **Hit@1:** 95%
- **Hit@3 / Hit@5:** 100%

The web app in `website/` was vibe-coded as a desktop demo just to showcase my backend.

## Setup

**Prerequisites:** Docker, Python 3.11+, Node.js 18+, Expo CLI, and accounts/keys for Supabase, Groq, and Google Gemini.

### 1. Backend
Add `backend/.env`:
```env
DATABASE_URL="postgresql+asyncpg://..."
SUPABASE_URL="https://..."
SUPABASE_KEY="..."
GOOGLE_API_KEY="..."
GROQ_API_KEY="..."
MODAL_NAME="openai/gpt-oss-20b"
REDIS_URL="redis://localhost:6379/0"
```

Run with Docker:
```bash
docker compose up --build
```
API docs: `http://localhost:8000/docs` (Swagger) · `http://localhost:8000/redoc` (ReDoc)

### 2. Mobile App
```bash
cd mobile
npm install
npx expo start
```
Update `baseURL` in `mobile/src/services/api/api_client.ts` to your backend URL (or local LAN IP for physical devices).

### 3. Web Demo
```bash
cd website
npm install
npm run dev
```
Open `http://localhost:5173`.
