# AI-Pasta

A multi-model AI chat app built with **React + TypeScript** on the frontend and
**Bun + Express + Prisma (Neon Postgres)** on the backend. Calls go through
[OpenRouter](https://openrouter.ai), so a single API key can talk to models from
OpenAI, Anthropic, Google, Meta, Qwen, NVIDIA, and others.

Each conversation is stored in Postgres. When you send a new prompt, the backend
rebuilds context from the **last 5 exchanges** of that chat, prepends a concise
system prompt, and sends `system + context + prompt` to the selected model.

> **Status:** basic app working — creating a chat, listing/opening past chats,
> and getting a reply all work. Follow-up messages from the chat page, a model
> selector UI, and streaming are still on the TODO list (see
> [Known issues / Remaining](#known-issues--remaining)).

## Features

- **Multiple LLMs via OpenRouter** — pass any OpenRouter model id as
  `modelUsed`; no provider-specific code.
- **Conversational context** — last 5 user/assistant exchanges per chat are
  replayed to the model (see `Context()` in `backend/src/AICalls/call.ts`).
- **Persisted history** — chats and messages in Postgres via Prisma; a sidebar
  lists all chats and opens any of them.
- **Concise system prompt** — plain-text, ≤1000-character, no-filler replies
  (see `backend/src/SYSTEM_PROMPT.ts`).

### Planned / not yet in the code

- Streaming responses over SSE
- Redis-backed conversation history
- Model selector, loading animations, clearing the input after send

These were the original goals for the project; the current implementation
persists context in Postgres with Prisma and returns complete
(non-streaming) responses.

## Tech stack

| Layer    | Stack                                                                 |
| -------- | --------------------------------------------------------------------- |
| Frontend | React 19, Vite 8, TypeScript, React Router 7, Tailwind CSS 4, shadcn/ui (`radix-ui`, `lucide-react`), Axios |
| Backend  | Bun, TypeScript, Express 5, CORS, Axios                               |
| AI       | OpenRouter (`POST https://openrouter.ai/api/v1/chat/completions`)     |
| Database | PostgreSQL on [Neon](https://neon.tech) via Prisma 7 + `@prisma/adapter-neon` |

## Project structure

```
AI-Pasta/
├── backend/
│   ├── index.ts                  # Express app: /health, routers, listen(PORT)
│   ├── prisma/
│   │   ├── schema.prisma         # Chats + Messages models
│   │   └── migrations/
│   ├── prisma.config.ts          # Prisma CLI datasource (DIRECT_URL ?? DATABASE_URL)
│   └── src/
│       ├── db.ts                 # PrismaClient singleton (Neon adapter, DATABASE_URL)
│       ├── SYSTEM_PROMPT.ts      # Concise-assistant system prompt
│       ├── AICalls/call.ts       # OpenRouter call + Context(chatId) (last 5 exchanges)
│       ├── chats/chat.ts         # POST /newChat, POST /:chatId
│       └── history/history.ts    # GET /allChats, GET /:chatId
└── frontend/
    └── vite-project/             # The actual Vite app (frontend/package.json is a leftover)
        ├── src/
        │   ├── App.tsx           # Routes: / (Home), /:chatId (ChatPage) + Sidebar
        │   ├── components/Sidebar.tsx
        │   ├── components/ui/    # shadcn/ui primitives (input, textarea, message)
        │   └── pages/
        │       ├── Home.tsx      # Prompt box → POST /newChat → open the new chat
        │       └── Chat.tsx      # Loads history for /:chatId
        └── vite.config.ts        # react + tailwind plugins, "@" → ./src alias
```

## Prerequisites

- [Bun](https://bun.com) (backend scripts use `bun`; lockfile is `bun.lock`)
- Node.js + npm (alternative for the frontend)
- A Neon Postgres database (or any Postgres reachable via `DATABASE_URL`)
- An [OpenRouter](https://openrouter.ai) API key

## Getting started

### 1. Backend

```bash
cd backend
bun install
cp .env.example .env
```

Fill in `backend/.env` (see [Environment variables](#environment-variables-1)):

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST.neon.tech/DBNAME?sslmode=require"
DIRECT_URL="postgresql://USER:PASSWORD@HOST.neon.tech/DBNAME?sslmode=require"
PORT=3000
OPENROUTER_KEY=""
```

> Prisma 7 note: the datasource URL does **not** live in `schema.prisma`.
> `prisma.config.ts` uses `DIRECT_URL` (falling back to `DATABASE_URL`) for
> Prisma CLI/migrations, while `src/db.ts` uses `DATABASE_URL` for the running
> app. If you only have one Neon URL, use it for both.

Generate the client and apply migrations:

```bash
bun run prisma:generate
bun run prisma:deploy    # apply committed migrations
# or, for a new local migration:
bun run prisma:migrate -- --name init
```

Run the API:

```bash
bun run dev              # bun --watch index.ts  → http://localhost:3000
curl http://localhost:3000/health
```

### 2. Frontend

The Vite app lives in `frontend/vite-project/`:

```bash
cd frontend/vite-project
bun install              # or: npm install
cp .env.example .env     # then set VITE_BACKEND_API=http://localhost:3000
bun run dev              # or: npm run dev  → http://localhost:5173
```

Then open <http://localhost:5173>, type a prompt, and submit — you are taken
to the new chat at `/:chatId`, and the chat appears in the sidebar history.

## Environment variables

### Backend (`backend/.env`)

| Variable         | Required | Description                                            |
| ---------------- | -------- | ------------------------------------------------------ |
| `DATABASE_URL`   | Yes      | Postgres URL used by the running app (`src/db.ts`)     |
| `DIRECT_URL`     | Yes*     | Postgres URL used by Prisma CLI (`prisma.config.ts`); falls back to `DATABASE_URL` |
| `PORT`           | No       | API port (default `3000`)                              |
| `OPENROUTER_KEY` | Yes      | OpenRouter API key (`Authorization: Bearer …`)         |

### Frontend (`frontend/vite-project/.env`)

| Variable          | Required | Description                                          |
| ----------------- | -------- | ---------------------------------------------------- |
| `VITE_BACKEND_API` | Yes     | Base URL of the backend, e.g. `http://localhost:3000` |

## API reference

Base URL: `http://localhost:3000`. Responses use a `status` convention:
`"+"` for success, `"-"` for failure.

| Method | Endpoint                    | Body / params                                  | Returns |
| ------ | --------------------------- | ---------------------------------------------- | ------- |
| GET    | `/health`                   | —                                              | `{ ok: true }` (also checks DB with `SELECT 1`) |
| POST   | `/api/v1/chat/newChat`      | `{ prompt, modelUsed }`                        | `{ output, relatedQueries, chatId, status: "+" }`. Creates a chat named after the first 30 chars of the prompt, stores the first message, and deletes the chat again if the AI call fails. |
| POST   | `/api/v1/chat/:chatId`      | `{ prompt, modelUsed }`                        | `{ output, relatedQueries, status: "+" }` for an existing chat; `400` for a non-integer id, error payload otherwise. |
| GET    | `/api/v1/history/allChats`  | —                                              | `{ data: [{ id, chatName, dateCreated }], status: "+" }` |
| GET    | `/api/v1/history/:chatId`   | `chatId` (path param)                          | `{ data: [Message], status: "+" }` |

Example — start a chat with a free model:

```bash
curl -X POST http://localhost:3000/api/v1/chat/newChat \
  -H "Content-Type: application/json" \
  -d '{ "prompt": "Explain SSE in two lines.", "modelUsed": "openrouter/free" }'
```

### Models

The backend forwards whatever `modelUsed` it receives to OpenRouter.
The frontend currently hardcodes `openrouter/free` (a model-selector UI is
planned). Free models worth trying:

```
openrouter/free
openai/gpt-oss-120b:free
openai/gpt-oss-20b:free
meta-llama/llama-3.3-70b-instruct:free
meta-llama/llama-3.2-3b-instruct:free
nvidia/nemotron-3-super-120b-a12b:free
minimax/minimax-m2.5:free
qwen/qwen3-next-80b-a3b-instruct:free
```

## Database

`backend/prisma/schema.prisma`:

- **`Chats`** — `id`, `chatName`, `summary` (default placeholder text),
  `dateCreated`, and its `Messages`.
- **`Messages`** — `id`, `prompt`, `output`, `relatedQueries`, `modelUsed`,
  `chatId` (FK → `Chats`), `dateCreated`.

Backend scripts: `prisma:generate`, `prisma:validate`, `prisma:migrate`,
`prisma:deploy`, `prisma:studio`. After changing the schema, run
`prisma:validate` + `prisma:generate`. Always import the Prisma singleton
from `backend/src/db.ts` — don't create new `PrismaClient()` instances in routes.

Frontend scripts (`frontend/vite-project`): `dev`, `build`
(`tsc -b && vite build`), `lint`, `preview`.

## Design decisions

Things intentionally **not** done in this project:

1. **No memory layer (Mem0-style tools)** — planned as a follow-up project.
   This project focuses on OpenRouter calls, streaming responses, and
   conversation context (the Redis part is new territory, so it is kept simple).
2. **No vector DB** — there are two different problems:
   - *Conversational context engineering* — what this app builds: system
     prompt + recent prompt/output pairs, no knowledge base.
   - *Knowledge-based context* — PDF chat, Notion AI, Cursor/Codex-style
     retrieval over chunks, where embeddings + a vector DB make sense because
     it involves heavy embedding/vector operations.

   AI-Pasta only needs the first, so no vector DB.
3. **No auth** — done it many times already; it doesn't add anything here.

## Known issues / Remaining

- **Chat page can't send follow-up messages yet** — the form in
  `frontend/vite-project/src/pages/Chat.tsx` isn't wired to
  `POST /api/v1/chat/:chatId`, and that endpoint doesn't persist the new
  message to the DB either.
- **No model selector UI** — `Home.tsx` hardcodes `modelUsed: "openrouter/free"`.
  Keep the model list small (GPT / Anthropic / Gemini families) when adding one.
- **No loading states** — add loading animations everywhere, and clear the
  input / animate the message once the backend is called instead of leaving
  the prompt sitting in the box.
- **`relatedQueries` is a placeholder** string (`"relatedQueries"`), and
  `Chats.summary` isn't updated yet.
- **No request validation middleware** — prompt/model sanity checks are TODO.

## Notes on AI usage

AI assistance was used for: OpenRouter call setup, context formatting, and
Prisma setup. Everything else was written manually as a learning exercise.

## License

No license specified yet.
