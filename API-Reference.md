# API Reference

The **Hora Model Host API Gateway** exposes an OpenAI-compatible interface. Drop the endpoint and API key into any standard tool (OpenAI SDKs, LangChain, OpenCode, or custom wrappers).

---

## 1. Authentication

All endpoints except discovery routes (`/`, `/v1`, `/health`) require:

```http
Authorization: Bearer <YOUR_API_KEY>
```

Requests without a valid token receive `401 Unauthorized`.

---

## 2. Endpoints

### 2.1. Root Discovery (Public)

| Attribute | Value |
|---|---|
| **Path** | `/` |
| **Method** | `GET` |
| **Auth** | None |

```bash
curl http://185.194.218.92:8000/
```
```json
{"status": "healthy", "gateway": "online", "message": "Hora Model Host Gateway is online."}
```

### 2.2. API v1 Discovery (Public)

| Attribute | Value |
|---|---|
| **Path** | `/v1` |
| **Method** | `GET` |
| **Auth** | None |

```bash
curl http://185.194.218.92:8000/v1
```
```json
{"status": "healthy", "gateway": "online", "message": "Hora Model Host Gateway API v1 is online."}
```

### 2.3. Health Check (Public)

| Attribute | Value |
|---|---|
| **Path** | `/health` |
| **Method** | `GET` |
| **Auth** | None |

```bash
curl http://185.194.218.92:8000/health
```
```json
{"status": "healthy", "gateway": "online", "ollama": "online", "model": "gemma4:e4b"}
```

### 2.4. Chat Completions (Secure)

| Attribute | Value |
|---|---|
| **Path** | `/v1/chat/completions` |
| **Method** | `POST` |
| **Auth** | `Bearer <API_KEY>` |
| **Content-Type** | `application/json` |
| **Streaming** | Supported (`"stream": true`) |

#### Request Schema
```json
{
  "model": "gemma4:e4b",
  "messages": [
    {"role": "system", "content": "System prompt"},
    {"role": "user", "content": "User message"}
  ],
  "stream": true,
  "temperature": 0.7
}
```

#### Non-Streaming Response
```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "model": "gemma4:e4b",
  "choices": [{
    "index": 0,
    "message": {"role": "assistant", "content": "Response text"},
    "finish_reason": "stop"
  }]
}
```

#### Streaming Response (SSE)
```
data: {"id":"chatcmpl-123","choices":[{"delta":{"content":"Hello"},"finish_reason":null}]}
data: {"id":"chatcmpl-123","choices":[{"delta":{"content":" world"},"finish_reason":null}]}
data: {"id":"chatcmpl-123","choices":[{"delta":{},"finish_reason":"stop"}]}
data: [DONE]
```

---

## 3. Error Codes

| Status | Meaning | Common Cause |
|---|---|---|
| `200` | Success | Valid request processed |
| `401` | Unauthorized | Missing/invalid Bearer token |
| `404` | Not Found | Invalid endpoint path |
| `502` | Bad Gateway | Ollama not running or crashed |

---

## 4. Timeout Recommendations

| Client Setting | Recommended Value | Reason |
|---|---|---|
| Connection timeout | 600s (10 min) | Cold model load takes 50s-2min |
| Chunk/read timeout | 60s (1 min) | CPU token generation is slower than GPU |
| Keep-alive | Enabled | Reuse connections for sequential queries |

---

## 5. Client Examples

### 5.1. cURL (Streaming)

```bash
curl -N http://185.194.218.92:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -d '{
    "model": "gemma4:e4b",
    "messages": [{"role": "user", "content": "Write a 3-word slogan for space exploration."}],
    "stream": true
  }'
```

### 5.2. Python (OpenAI SDK)

```bash
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://185.194.218.92:8000/v1",
    api_key="<YOUR_API_KEY>"
)

stream = client.chat.completions.create(
    model="gemma4:e4b",
    messages=[
        {"role": "system", "content": "You are a concise science assistant."},
        {"role": "user", "content": "Why is the sky blue in one sentence?"}
    ],
    stream=True,
)

for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

### 5.3. Node.js (OpenAI SDK)

```bash
npm install openai
```

```javascript
import OpenAI from 'openai';

const openai = new OpenAI({
  baseURL: 'http://185.194.218.92:8000/v1',
  apiKey: '<YOUR_API_KEY>',
});

async function main() {
  const stream = await openai.chat.completions.create({
    model: 'gemma4:e4b',
    messages: [{ role: 'user', content: 'What is 15 * 15?' }],
    stream: true,
  });
  for await (const chunk of stream) {
    process.stdout.write(chunk.choices[0]?.delta?.content || '');
  }
  process.stdout.write('\n');
}
main();
```

### 5.4. OpenCode TUI Integration

[OpenCode](https://opencode.ai) is a terminal-based AI assistant supporting custom OpenAI-compatible providers.

#### Step 1: Provider Config

Create/edit (`~/.config/opencode/opencode.json` on Linux/macOS, `C:\Users\<user>\.config\opencode\opencode.json` on Windows):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "hora-model-host/qwen3.6:35b",
  "provider": {
    "hora-model-host": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Hora Model Host",
      "options": {
        "baseURL": "http://185.194.218.92:8000/v1",
        "timeout": 600000,
        "chunkTimeout": 60000
      },
      "models": {
        "gemma4:e4b": {
          "name": "Gemma 4 (4B)"
        },
        "gemma4:31b": {
          "name": "Gemma 4 (31B)"
        },
        "qwen3.6:35b": {
          "name": "Qwen 3.6 (35B-A3B)"
        }
      }
    }
  }
}
```

#### Step 2: Auth Config

Create/edit (`~/.local/share/opencode/auth.json` on Linux/macOS, `C:\Users\<user>\.local\share\opencode\auth.json` on Windows):

```json
{
  "hora-model-host": {
    "type": "api",
    "key": "<YOUR_API_KEY>"
  }
}
```

#### Step 3: Run

```bash
# One-shot query using the default model (Qwen 3.6 35B):
opencode run "Tell me a fun space fact." --pure --dangerously-skip-permissions

# One-shot query targeting Gemma 4 31B:
opencode run "Tell me a fun space fact." --model hora-model-host/gemma4:31b --pure --dangerously-skip-permissions

# Interactive chat:
opencode run --pure --dangerously-skip-permissions
```

> ⚠️ **First request can take 1-2 minutes** if a model needs to be cold-loaded into RAM on the remote server. With systemd permanent residency enabled (`OLLAMA_KEEP_ALIVE=-1`), loaded models respond instantly.

