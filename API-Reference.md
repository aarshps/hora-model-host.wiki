# API Reference

The **Hora Model Host Gateway** exposes an OpenAI-compatible interface.
Drop the endpoint and API key into any standard tool (OpenAI SDKs,
LangChain, OpenCode, OpenClaw, Hermes Agent, or custom wrappers).

The harness is **model-agnostic** — the gateway never inspects the `model`
field; it just forwards everything to Ollama. Whatever model you've pulled
on the server is callable by name.

---

## 1. Authentication

All endpoints except discovery (`/`, `/v1`, `/health`) require:

```http
Authorization: Bearer <YOUR_API_KEY>
```

Requests without a valid token get `401 Unauthorized`.

---

## 2. Endpoints

### 2.1 Root discovery (public)

```bash
curl http://<VPS_IP>:8000/
```
```json
{
  "status": "healthy",
  "gateway": "online",
  "deployment": "Hora Model Host",
  "model": "qwen2.5:7b-instruct",
  "message": "Hora Model Host Gateway is online."
}
```

### 2.2 API v1 discovery (public)

```bash
curl http://<VPS_IP>:8000/v1
```
Same shape as `/`, with `"API v1"` in the message.

### 2.3 Health check (public)

```bash
curl http://<VPS_IP>:8000/health
```
```json
{
  "status": "healthy",
  "gateway": "online",
  "ollama": "online",
  "model": "qwen2.5:7b-instruct",
  "deployment": "Hora Model Host"
}
```

### 2.4 Chat completions (auth required)

| Attribute | Value |
|---|---|
| Path | `/v1/chat/completions` |
| Method | `POST` |
| Auth | `Bearer <API_KEY>` |
| Content-Type | `application/json` |
| Streaming | Yes (`"stream": true`) |

Request body matches the OpenAI Chat Completions schema. The `model` field
should match whatever you have pulled in Ollama (and what `MODEL_ID` is
set to in `.env`).

### 2.5 Catch-all proxy (auth required)

Any other path is forwarded verbatim to Ollama, so `/api/tags`,
`/api/show`, `/v1/models`, etc. all work:

```bash
curl -H "Authorization: Bearer <KEY>" http://<VPS_IP>:8000/v1/models
```

---

## 3. Error codes

| Status | Meaning | Common cause |
|---|---|---|
| `200` | Success | Valid request processed |
| `401` | Unauthorized | Missing/invalid Bearer token |
| `404` | Not found | Invalid endpoint path |
| `502` | Bad gateway | Ollama not running |

---

## 4. Timeout recommendations

| Setting | Recommended | Reason |
|---|---|---|
| Connection timeout | 600 s (10 min) | Cold model load can take 50 s–2 min on CPU |
| Chunk/read timeout | 120 s (2 min) | Long single tokens are normal on CPU |
| Keep-alive | Enabled | Reuse connections for sequential queries |

If you've applied [`tune_ollama.sh`](https://github.com/aarshps/hora-model-host/blob/master/deploy/tune_ollama.sh)
with `OLLAMA_KEEP_ALIVE=-1`, cold starts disappear and you can drop the
connection timeout to 60 s.

---

## 5. Client examples

### 5.1 cURL (streaming)

```bash
curl -N http://<VPS_IP>:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -d '{
    "model": "qwen2.5:7b-instruct",
    "messages": [{"role": "user", "content": "Write a 3-word slogan for space exploration."}],
    "stream": true
  }'
```

### 5.2 Python (OpenAI SDK)

```bash
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://<VPS_IP>:8000/v1",
    api_key="<YOUR_API_KEY>"
)

stream = client.chat.completions.create(
    model="qwen2.5:7b-instruct",
    messages=[
        {"role": "system", "content": "You are concise."},
        {"role": "user", "content": "Why is the sky blue in one sentence?"}
    ],
    stream=True,
)
for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

### 5.3 Node.js (OpenAI SDK)

```bash
npm install openai
```

```javascript
import OpenAI from 'openai';

const openai = new OpenAI({
  baseURL: 'http://<VPS_IP>:8000/v1',
  apiKey: '<YOUR_API_KEY>',
});

const stream = await openai.chat.completions.create({
  model: 'qwen2.5:7b-instruct',
  messages: [{ role: 'user', content: 'What is 15 * 15?' }],
  stream: true,
});
for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

### 5.4 OpenCode TUI

See [Deployment Guide](Deployment-Guide#7-opencode-tui-integration) for
provider + auth JSON snippets. Key timeouts:

| Field | Recommended | Why |
|---|---|---|
| `timeout` | `600000` (10 min) | Covers worst-case cold start |
| `chunkTimeout` | `120000` (2 min) | CPU token gaps |

### 5.5 OpenClaw / Hermes Agent

Both agents talk to Ollama directly (`http://localhost:11434/v1`) rather
than going through the gateway — they're co-located on the VPS, so the
extra hop adds nothing. See [OpenClaw Telegram Bot](OpenClaw-Telegram-Bot)
and [Hermes Agent Telegram Bot](Hermes-Agent-Telegram-Bot) for full setup.

---

## 6. Discovering loaded models

```bash
curl -H "Authorization: Bearer <KEY>" http://<VPS_IP>:8000/v1/models
```

Returns the standard OpenAI `{"data": [{"id": "..."}]}` shape, populated
from `ollama list`.

---

## See also

- [Performance Tuning](Performance-Tuning) — make replies fast
- [Choosing a Model](Choosing-a-Model) — which `model` field value to pick
- [Architecture](Architecture) — request lifecycle diagram
