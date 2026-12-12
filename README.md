# acloudsecninja-litellm-deployment-docker
Used to Deploy a Secure LiteLLM Deployment locally via Docker

## Setup

```bash
cp .env.example .env   # fill in OPENROUTER_API_KEY, LITELLM_MASTER_KEY, TT_API_BASE
docker compose up -d
```

The proxy listens on `http://localhost:4000` (OpenAI-compatible). Call it with
`Authorization: Bearer <LITELLM_MASTER_KEY>`.

## Models

| Alias | Backend |
|---|---|
| `local` | Lemonade Server on the host (`LEMONADE_API_BASE`, default `:9000/api/v1`) |
| `openrouter-auto` | `openai/gpt-4o-mini` via OpenRouter |

Add more entries to `model_list` in `config.yaml`. Any OpenRouter model works via
`model: openrouter/<provider>/<model>`.

## Test

```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-litellm-change-me" \
  -H "Content-Type: application/json" \
  -d '{"model": "openrouter-auto", "messages": [{"role": "user", "content": "hi"}]}'
```
