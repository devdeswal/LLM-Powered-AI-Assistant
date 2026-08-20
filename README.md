# LLM-Powered AI Assistant

A production-style, Retrieval-Augmented Generation (RAG) AI assistant that answers
questions grounded in your own PDF documents.

**Stack:** Python · FastAPI · React.js · LangChain · Google Gemini API · FAISS ·
Sentence Transformers · PostgreSQL · Docker

## Features

- **RAG pipeline** — upload PDFs, extract and chunk their text, embed chunks with
  Sentence Transformers, and index them in FAISS for semantic search.
- **Context-aware chat** — every question is grounded with the most relevant chunks
  retrieved from your documents before being sent to Google Gemini via LangChain.
- **Multi-turn conversations** — conversation and message history is persisted in
  PostgreSQL so the assistant maintains coherent context across turns.
- **Secure REST API** — a clean FastAPI backend with typed request/response schemas
  (Pydantic), CORS configuration, and centralized error handling.
- **React chat UI** — a chat interface with conversation history, PDF upload, source
  citations under each answer, and markdown rendering.
- **Dockerized** — one command spins up Postgres, the FastAPI backend, and the React
  frontend together.

## Architecture

```
┌─────────────┐      REST/JSON      ┌──────────────────┐
│  React SPA  │ ───────────────────▶│   FastAPI (app)   │
│ (chat UI)   │◀─────────────────── │                    │
└─────────────┘                     │  ┌──────────────┐  │
                                     │  │ RAG Service  │  │
                                     │  └──────┬───────┘  │
                                     │         │          │
                        ┌────────────┴───┐   ┌─┴──────────┴──┐
                        │  FAISS Index    │   │ Gemini (via   │
                        │  (chunks +      │   │ LangChain)    │
                        │  embeddings)    │   └───────────────┘
                        └─────────────────┘
                                     │
                              ┌──────┴───────┐
                              │ PostgreSQL   │
                              │ (conversation │
                              │  history)    │
                              └──────────────┘
```

1. A PDF is uploaded → text extracted (`pypdf`) → split into overlapping chunks
   (`langchain.text_splitter`) → embedded (`sentence-transformers`) → stored in a
   persistent FAISS index.
2. A chat message is embedded and used to retrieve the top-k most similar chunks.
3. Retrieved chunks + recent conversation history are assembled into a prompt sent to
   **Google Gemini** through **LangChain**.
4. The question, answer, and cited sources are stored in PostgreSQL and returned to
   the React UI.

## Project Structure

```
ai-assistant/
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI app + CORS + routers
│   │   ├── config.py          # Settings (env-driven)
│   │   ├── database.py        # SQLAlchemy engine/session
│   │   ├── models.py          # Conversation, Message, Document ORM models
│   │   ├── schemas.py         # Pydantic request/response models
│   │   ├── routers/
│   │   │   ├── chat.py        # /api/chat, /api/conversations
│   │   │   ├── documents.py   # /api/documents/upload
│   │   │   └── health.py
│   │   └── services/
│   │       ├── embeddings.py    # Sentence Transformers wrapper
│   │       ├── pdf_processor.py # PDF text extraction + chunking
│   │       ├── vector_store.py  # FAISS index (persisted to disk)
│   │       ├── llm_service.py   # Gemini via LangChain
│   │       └── rag_service.py   # Orchestrates retrieval + generation
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── api/client.js      # Axios API client
│   │   └── components/        # Sidebar, ChatWindow, Message, MessageInput
│   ├── package.json
│   ├── Dockerfile
│   └── .env.example
├── docker-compose.yml
└── README.md
```

## Getting Started

### Option 1 — Docker (recommended)

1. Copy the env template and add your Gemini API key:
   ```bash
   cp backend/.env.example backend/.env
   # edit backend/.env and set GOOGLE_API_KEY
   ```
2. Build and start everything:
   ```bash
   docker compose up --build
   ```
3. Open the app:
   - Frontend: http://localhost:3000
   - API docs (Swagger): http://localhost:8000/docs

### Option 2 — Run locally

**Backend**
```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # set GOOGLE_API_KEY and DATABASE_URL
uvicorn app.main:app --reload
```

**Frontend**
```bash
cd frontend
npm install
cp .env.example .env
npm start
```

You'll also need a local PostgreSQL instance matching `DATABASE_URL` in `backend/.env`.

## Getting a Gemini API Key

Create a free key at [Google AI Studio](https://aistudio.google.com/app/apikey) and
set it as `GOOGLE_API_KEY` in `backend/.env`.

## API Overview

| Method | Endpoint                              | Description                          |
|--------|----------------------------------------|---------------------------------------|
| POST   | `/api/chat`                            | Send a message, get a grounded answer |
| GET    | `/api/conversations`                   | List all conversations                |
| GET    | `/api/conversations/{id}/messages`     | Get message history                   |
| DELETE | `/api/conversations/{id}`              | Delete a conversation                 |
| POST   | `/api/documents/upload`                | Upload & index a PDF                  |
| GET    | `/api/documents`                       | List indexed documents                |
| GET    | `/health`                              | Health check                          |

Full interactive docs are available at `/docs` once the backend is running.

## Notes & Next Steps

- The FAISS index is persisted to `backend/vector_index/` so it survives restarts.
- For production, consider swapping `IndexFlatIP` for an approximate index (e.g.
  `IndexIVFFlat`) once your document collection grows large.
- Add authentication (e.g. JWT) before exposing this publicly, since the current
  endpoints are unauthenticated.
