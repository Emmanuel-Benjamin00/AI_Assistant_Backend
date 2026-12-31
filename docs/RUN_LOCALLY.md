# AI Assistant — Run Locally & How It Connects

Local-only notes. This file sits outside both git repos, so it is never committed.

---

## 1. The big picture

```
 Browser  http://localhost:5173
    │
    ▼
 React UI (Vite dev server, port 5173)          AI_Assistant_Frontend
    │   calls /api/...  (same origin, no CORS)
    │   Vite proxy forwards /api → 127.0.0.1:8000
    ▼
 Django REST API (runserver, port 8000)         AI_Assistant_Backend
    │                         │
    │ SQL (psycopg)           │ HTTPS (httpx) + OPENAI_API_KEY
    ▼                         ▼
 PostgreSQL 16 + pgvector    OpenAI API
 Docker container            embeddings: text-embedding-3-small
 host 5433 → container 5432  chat: gpt-4o-mini
```

You run 3 processes: **DB (Docker)** → **backend (Django)** → **frontend (Vite)**. Start them in that order.

---

## 2. How it runs and connects

| Link | How it is wired | Where |
|---|---|---|
| Browser → UI | Vite serves the React app on port 5173 | `npm run dev` |
| UI → API | `api.js` uses `API_BASE = ''` in dev, so it calls `/api/...` on 5173. Vite's proxy forwards it to `http://127.0.0.1:8000` | `AI_Assistant_Frontend/vite.config.js`, `src/api.js` |
| API routes | `/api/` → `rag_app/urls.py` (documents, upload, ask, ask/stream, ask/langchain, agent, health) | `AI_Assistant/urls.py` |
| API → DB | Dev settings use the fixed URL `postgres://aiassistant:aiassistant@127.0.0.1:5433/aiassistant` | `AI_Assistant/settings.py` |
| DB container | `pgvector/pgvector:pg16`, port `5433:5432`, data in volume `ai_assistant_backend_pgdata` | `docker-compose.yml` |
| API → OpenAI | `load_dotenv(BASE_DIR / ".env")` loads `OPENAI_API_KEY`. `llm.py` calls OpenAI with `httpx` | `.env`, `rag_app/services/llm.py` |

**Why no CORS problem in dev:** the browser only talks to `localhost:5173`, and the proxy makes the call to 8000 from the server side. Dev settings also set `CORS_ALLOW_ALL_ORIGINS = True` as a backup.

**What one question does:**

1. The UI POSTs to `/api/ask/stream/`.
2. Django embeds the question (OpenAI).
3. Hybrid search: pgvector cosine search + Postgres full-text search, merged with RRF (optionally re-ranked by the LLM).
4. The top-k chunks go into the prompt, and `gpt-4o-mini` answers using only those chunks.
5. The answer streams back as Server-Sent Events: `sources` → `token`… → `done`.
6. The UI shows the answer with `[n]` citations linked to the sources.

---

## 3. First-time setup (once)

**Backend** — terminal 1 (cmd), in `AI_Assistant_Backend`:

```cmd
docker compose up -d

py -3.12 -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt

copy .env.example .env
```

Put your key in `.env`: `OPENAI_API_KEY=sk-...`

```cmd
python manage.py migrate

python manage.py seed_demo
```

- `migrate` enables pgvector and creates the tables.
- `seed_demo` indexes the 5 sample documents.

**Frontend** — terminal 2, in `AI_Assistant_Frontend`:

```cmd
npm install
```

Node.js LTS must be installed. If `node` is not found, fully exit VS Code and reopen it.

---

## 4. Every day (start)

**Terminal 1 — DB + backend**

```cmd
cd /d D:\Emmanuel\NextAIEngineer\AIAssistant\AI_Assistant_Backend

docker compose up -d

docker compose ps

.venv\Scripts\activate

python manage.py runserver
```

`docker compose ps` must show `0.0.0.0:5433->5432/tcp`. Check <http://127.0.0.1:8000/api/health/> → `{"status": "ok"}`.

**Terminal 2 — frontend**

```cmd
cd /d D:\Emmanuel\NextAIEngineer\AIAssistant\AI_Assistant_Frontend

npm run dev
```

Open <http://localhost:5173/>.

**Stop:** `Ctrl + C` in both terminals, then `docker compose down`. That keeps your data. **Never** use `down -v`, which deletes the data volume.

---

## 5. What to test

| Test | Check |
|---|---|
| Upload a PDF | `chunks_created` > 0, and it appears in the list |
| Ask (stream) | Tokens stream in, with `[1]`, `[2]` citations |
| Citations | Each source shows title, page, vector/keyword rank and chunk text that supports the answer |
| Off-topic question | It says it doesn't know |
| vector vs hybrid vs rerank | Sources or their order change |
| Agent · tools | Steps such as `list_documents` → `read_document` appear |
| LangChain | Answer is similar to normal mode |

---

## 6. Common problems

| Symptom | Cause → fix |
|---|---|
| `migrate`: **connection timeout expired** | Container running but port not published (`ps` shows only `5432/tcp`). Run `docker compose down` then `docker compose up -d`. If it persists, restart Docker Desktop |
| Connection refused on 5433 | Docker Desktop not running. Start it, then `docker compose up -d` |
| 503 `OPENAI_API_KEY is not set` | `.env` is missing or the key is empty. Fix it and restart `runserver` |
| `ModuleNotFoundError` | venv not active. Run `.venv\Scripts\activate` (prompt shows `(.venv)`) |
| `'node' is not recognized` | Terminal has the old PATH. Fully exit VS Code, or run `set PATH=C:\Program Files\nodejs\;%PATH%` |
| UI: "Could not reach the server" | Backend on 8000 is not running |
| 429 Too many requests | Per-IP limit. Raise it in `.env`, for example `THROTTLE_INGEST_RATE=100/hour`, then restart |
