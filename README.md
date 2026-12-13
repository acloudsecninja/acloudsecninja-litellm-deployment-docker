# acloudsecninja-litellm-deployment-docker

Deploys a LiteLLM proxy locally via Docker that unifies two model backends behind
a single OpenAI-compatible API:

- **Lemonade Server** — local models running on the host machine
  (`http://localhost:13305/api/v1`, OpenAI-compatible — note: 9000 is the
  WebSocket port, not the API)
- **OpenRouter** — cloud-hosted models via https://openrouter.ai

Clients talk only to LiteLLM (`http://localhost:4000`). Both backends are called
the same way — same endpoint, same bearer token, same request body — LiteLLM
routes to Lemonade or OpenRouter based on the `model` name in the request.

```
client ──> LiteLLM :4000 ──┬──> Lemonade :13305 (local models)
                           └──> OpenRouter (cloud models)
```

## Setup

```bash
cp .env.example .env   # fill in OPENROUTER_API_KEY, LITELLM_MASTER_KEY
docker compose up -d
```

The proxy listens on `http://localhost:4000` (OpenAI-compatible). Call it with
`Authorization: Bearer <LITELLM_MASTER_KEY>`.

Admin UI: `http://localhost:4000/ui` — log in with username `admin` and
password = `LITELLM_MASTER_KEY` (or set `UI_USERNAME`/`UI_PASSWORD` in `.env`).

The stack includes a Postgres service (`db`) so the UI gets virtual keys,
spend tracking, and request logs. Set `POSTGRES_PASSWORD` in `.env` and keep
`DATABASE_URL` in sync (`postgresql://litellm:<password>@db:5432/litellm`).
LiteLLM runs its Prisma migrations automatically on startup.

## Models

| Alias | Backend |
|---|---|
| `lemonade` | Lemonade — loaded model (`LEMONADE_MODEL`, default `openai/Bonsai-8B-gguf`) |
| `lemonade-qwythos-9b` | Lemonade — Qwythos-9B GGUF (1M ctx) |
| `lemonade-sentie-3b` | Lemonade — Sentie1.0-3B GGUF (262K ctx) |
| `openrouter-auto` | `openrouter/free` — OpenRouter's free-model auto-router (no credits needed) |

Lemonade runs on the host at `:13305/api/v1` (note: `:9000` is the WebSocket
port). It serves one loaded model at a time — calling a `lemonade-*` model that
isn't loaded may require loading it first via the app or
`curl -X POST http://localhost:13305/api/v1/load -d '{"model_name":"<id>"}'`.

- `LEMONADE_MODEL` must match the id of the model loaded in Lemonade — check
  `http://localhost:13305/api/v1/models`, prefix with `openai/`
  (e.g. `openai/Bonsai-8B-gguf`). Load one via the lemonade-app UI or
  `curl -X POST http://localhost:13305/api/v1/load -d '{"model_name":"<id>"}'`.
- Add more entries to `model_list` in `config.yaml`. Any OpenRouter model works
  via `model: openrouter/<provider>/<model>`.

## Test

```bash
# local model via Lemonade
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer <LITELLM_MASTER_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"model": "lemonade", "messages": [{"role": "user", "content": "hi"}]}'

# cloud model via OpenRouter (identical request, different model name)
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer <LITELLM_MASTER_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"model": "openrouter-auto", "messages": [{"role": "user", "content": "hi"}]}'
```
