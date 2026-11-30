# Open Brain — Local Postgres + Node LLM factory

Run Open Brain's MCP memory server on **local Postgres + pgvector**, with a **Node LLM factory**
(port of `rag_eval_bank/shared/llm_factory`) that routes **Vertex Gemini** and **OpenRouter**
together via failover/race chains. No Supabase, no Python. Connect it to any MCP client (Claude Code,
Cursor, Codex…) as a shared memory backend.

Background analysis: **[DIFFERENCES-AND-PLAN.md](DIFFERENCES-AND-PLAN.md)** (Supabase → Postgres).

## Status — verified working end-to-end ✅
- Local **Homebrew `postgresql@17`** (pgvector 0.8.2) with `halfvec(3072)` embedding column + HNSW index.
- Node MCP server, 6 tools, `x-brain-key` auth, stateless per-request.
- LLM factory: **direct Vertex Gemini** (`gemini-3.5-flash` chat, `gemini-embedding-001` @ 3072
  embeddings) as default, **OpenRouter** as a working failover.
- Live capture + semantic search confirmed (73% self-match on Gemini embeddings).

## Architecture

```
AI client ─MCP/http─▶ server.mjs ──▶ Postgres (halfvec(3072), match_thoughts, upsert_thought)
                          │
                          ▼  llm-factory/  (provider CHAINS, failover|race, dim-guarded)
        chat:  vertex_ai/gemini-3.5-flash → vertex_proxy/… → openrouter/openai/gpt-4o-mini
        embed: vertex_ai/gemini-embedding-001 → vertex_proxy/… → openrouter/text-embedding-3-large
```

## LLM factory (the port of your Python factory)

Same principles: provider string `<scheme>/<model>`, one unified surface (`chat`/`embed`), env-driven.
Schemes: `vertex_ai` (direct, gcloud ADC), `vertex_proxy` (Raw Connector proxy), `openrouter`.

Beyond the Python original — **run providers in parallel, not one-or-the-other**:
- `LLM_CHAT_PROVIDERS`, `LLM_EMBEDDING_PROVIDERS` — comma-separated **chains**.
- `LLM_ROUTING=failover` (try in order) or `race` (hedge in parallel, first success wins).
- `EMBEDDING_DIM` is the **single source of truth**: it sizes the DB column, guards every result,
  and is requested from each provider (Gemini `outputDimensionality` / OpenRouter `dimensions`) so a
  mixed chain returns one consistent size. A wrong-size result is skipped, never stored.

Files: [llm-factory/index.mjs](llm-factory/index.mjs) (chains/routing/guard),
[providers/vertexAi.mjs](llm-factory/providers/vertexAi.mjs),
[providers/vertexProxy.mjs](llm-factory/providers/vertexProxy.mjs),
[providers/openrouter.mjs](llm-factory/providers/openrouter.mjs).

## Quickstart (Homebrew Postgres)

```bash
export PATH="/opt/homebrew/opt/postgresql@17/bin:$PATH"
brew services start postgresql@17    # local Postgres 17 + pgvector (autostarts on login)
createdb openbrain                    # your macOS user is the superuser (trust auth, no password)
cp .env.example .env                  # an .env already exists here, pre-filled
npm install
npm run setup-db                      # applies schema.sql with EMBEDDING_DIM substituted
npm start                             # http://localhost:8787/

npm run smoke                         # protocol + DB checks (no LLM needed)
node e2e.mjs                          # live capture + search (uses the LLM chains)
```

`DATABASE_URL` in `.env` points at brew: `postgres://<your-user>@localhost:5432/openbrain`.
Any other Postgres+pgvector (≥0.7 for halfvec) works too — just change that URL.

## Changing the embedding dimension
`EMBEDDING_DIM` drives everything, but the DB column is fixed-size, so changing it means recreating
the table:
```bash
# edit EMBEDDING_DIM (+ matching LLM_EMBEDDING_PROVIDERS) in .env, then:
dropdb openbrain && createdb openbrain && npm run setup-db
```
e.g. uniform 1536: `EMBEDDING_DIM=1536`, `LLM_EMBEDDING_PROVIDERS=openrouter/openai/text-embedding-3-small,vertex_ai/gemini-embedding-001`.

## GCP prerequisites for the Vertex path (already enabled on this project)
Direct Vertex (`vertex_ai/*`) needs, on the project:
- `gcloud auth application-default login` (ADC) — present.
- `gcloud services enable aiplatform.googleapis.com --project=<PROJ>` — enabled.
- `gcloud services enable modelarmor.googleapis.com --project=<PROJ>` — enabled (this project
  enforces Model Armor; without it Gemini chat 403s).

> The `vertex_proxy` Raw Connector currently returns 404 (that connector looks inactive). Direct
> Vertex serves the same `gemini-embedding-001`, so it's first in the chain; the proxy link stays as
> an option for when the connector is live.

## Cloud deployment (prepared, not deployed — local stays on brew)
Artifacts are ready for a containerized deploy; nothing here runs locally.
- `Dockerfile` — builds the MCP server image (applies schema on start, then serves :8787).
- `docker-compose.yml` — `db` (Postgres+pgvector) + `app` (the server) together.
- `.dockerignore` — keeps `.env`, `node_modules`, tests, docs out of the image.

When you're ready to deploy (not now):
```bash
docker compose up -d --build        # brings up db + app
```
Notes: the `app` service reads keys from `.env` and overrides `DATABASE_URL` to `@db:5432`. For
`vertex_ai/*` in a container, ADC isn't available — mount a GCP **service account** JSON and set
`GOOGLE_APPLICATION_CREDENTIALS` (commented placeholders are in `docker-compose.yml`). OpenRouter
needs no GCP and works as-is.

## Connect a client (Claude Code)
```bash
claude mcp add --transport http open-brain http://localhost:8787/ \
  --header "x-brain-key: $(grep MCP_ACCESS_KEY .env | cut -d= -f2)"
```
Cursor/Codex/others: DIFFERENCES-AND-PLAN.md §7.3.

## Files
| File | Purpose |
| --- | --- |
| `schema.sql` | `thoughts` + `match_thoughts` + `upsert_thought` (`halfvec(__DIM__)` template) |
| `docker-compose.yml` | **Not for local use** — Postgres+pgvector for cloud/containerized deployment |
| `setup-db.mjs` | Applies schema with `EMBEDDING_DIM` substituted (Docker or brew) |
| `server.mjs` | MCP server — 6 tools, `pg` data layer, uses the LLM factory |
| `llm-factory/` | Node port: provider chains, failover/race, dimension guard |
| `smoke-test.mjs` / `e2e.mjs` | Protocol/DB checks / live capture+search |
| `.env` / `.env.example` | Config (gitignored / template) |
