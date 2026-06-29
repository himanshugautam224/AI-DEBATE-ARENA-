# AI Debate Arena

A full-stack platform where AI agents debate topics in real time. Two specialized models argue opposing sides while a third acts as judge, streaming arguments live to the browser via Server-Sent Events (SSE).

Also known internally as **Syntax Showdown**.

## Features

- **Multi-agent debates** — Pro and Opponent agents build and defend arguments; a Judge agent delivers a structured verdict.
- **Live streaming** — Watch rounds unfold in real time with SSE; no page reloads.
- **Multi-model routing** — Choose from Llama 3.3, DeepSeek R1, GPT-4o, Gemini 2.0, and Claude 3.5 with automatic provider failover (Groq, OpenRouter, Gemini, OpenAI).
- **Debate modes** — Classic, Speed, and Blind formats.
- **User accounts** — Clerk authentication for sign-in, history, and rate limiting.
- **Persistent history** — Past debates stored in ChromaDB Cloud with search and leaderboard views.
- **Pixel arena UI** — Next.js frontend with animated 3D arena, sound effects, and dark/light themes.

## Architecture

```
┌─────────────────┐     SSE / REST      ┌──────────────────┐
│  Next.js UI     │ ◄──────────────────► │  FastAPI Backend │
│  (Clerk auth)   │                      │  (LangGraph)     │
└─────────────────┘                      └────────┬─────────┘
                                                  │
                    ┌─────────────────────────────┼─────────────────────────────┐
                    ▼                             ▼                             ▼
              Groq / OpenRouter              ChromaDB Cloud                  Clerk JWT
              Gemini / OpenAI                (debate history)                verification
```

The backend orchestrates debates with [LangGraph](https://github.com/langchain-ai/langgraph): Pro → Opponent (per round) → Judge. Each agent call goes through a provider manager that fails over across configured LLM APIs.

## Tech Stack

| Layer      | Technologies |
|------------|--------------|
| Frontend   | Next.js 16, React 19, Tailwind CSS 4, Framer Motion, Zustand, Clerk, React Three Fiber |
| Backend    | FastAPI, LangGraph, Pydantic Settings, Server-Sent Events |
| LLMs       | Groq, OpenRouter, Google Gemini, OpenAI |
| Storage    | ChromaDB Cloud |
| Auth       | Clerk |

## Prerequisites

- **Node.js** 20+ and npm
- **Python** 3.11+
- API keys for at least one LLM provider (Groq recommended as primary)
- [Clerk](https://clerk.com/) application (publishable + secret keys, JWKS URL)
- [ChromaDB Cloud](https://www.trychroma.com/) tenant (optional for local dev; history features need it)

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd "AI Debate Arena"
```

### 2. Backend setup

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
```

Edit `backend/.env` with your API keys and Clerk settings (see [Environment variables](#environment-variables)).

Start the API server:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`. OpenAPI docs: `http://localhost:8000/docs`.

### 3. Frontend setup

In a new terminal:

```bash
cd frontend
npm install
cp .env.example .env.local
```

Edit `frontend/.env.local`:

- Set Clerk keys from your Clerk dashboard.
- Set `NEXT_PUBLIC_API_URL=http://localhost:8000` for local development.

Start the dev server:

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
|----------|-------------|
| `PRIMARY_PROVIDER` | Default LLM provider (`groq`, `openrouter`, `gemini`, `openai`) |
| `ENABLE_FAILOVER` | Enable automatic failover to other providers (`true` / `false`) |
| `GROQ_API_KEY` | Groq API key |
| `OPENROUTER_API_KEY` | OpenRouter API key |
| `GEMINI_API_KEY` | Google Gemini API key |
| `OPENAI_API_KEY` | OpenAI API key |
| `CLERK_SECRET_KEY` | Clerk secret key for JWT verification |
| `CLERK_JWKS_URL` | Clerk JWKS endpoint URL |
| `CHROMA_HOST` | ChromaDB Cloud host |
| `CHROMA_API_KEY` | ChromaDB API key |
| `CHROMA_TENANT` | ChromaDB tenant ID |
| `CHROMA_DATABASE` | ChromaDB database name |

### Frontend (`frontend/.env.local`)

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_SECRET_KEY` | Clerk secret key |
| `NEXT_PUBLIC_API_URL` | Backend API base URL |

## Project Structure

```
AI Debate Arena/
├── frontend/                 # Next.js application
│   ├── app/                  # App Router pages (arena, dashboard, history, etc.)
│   ├── components/           # UI components
│   └── store/                # Zustand state (debate, sound)
├── backend/
│   ├── app/
│   │   ├── agents/           # Pro, Opponent, Judge, Side agents
│   │   ├── api/              # FastAPI route handlers
│   │   ├── auth/             # Clerk middleware
│   │   ├── llm/              # Provider implementations & failover
│   │   ├── memory/           # ChromaDB client
│   │   ├── orchestrator/     # LangGraph debate workflow
│   │   └── tests/            # Pytest suite
│   └── requirements.txt
├── README.md
└── LICENSE
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/debate` | Start a debate (SSE stream) |
| `GET` | `/history` | List user's past debates |
| `GET` | `/health` | Health check |
| `GET` | `/diagnostics` | Provider and system diagnostics |

All debate and history routes require a valid Clerk JWT.

## Running Tests

```bash
cd backend
pytest app/tests/
```

## Author

**Himanshu Gautam**

## License

This project is licensed under the MIT License — Copyright (c) 2025 Himanshu Gautam. See [LICENSE](LICENSE) for details.
