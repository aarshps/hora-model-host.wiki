# API Reference

The **Hora Model Host API Gateway** exposes an OpenAI-compatible interface. This allows you to drop the endpoint and API key into standard tools (like the official OpenAI SDKs, LangChain, or custom wrappers) by simply changing the `base_url` and `api_key`.

---

## 1. Authentication

All requests to endpoints (excluding `/health`) require the standard Bearer authentication header:

```http
Authorization: Bearer <YOUR_API_KEY>
```

---

## 2. Endpoints

### 2.1. Health Check (Public)
Checks the status of the gateway and the backend model engine.

* **Endpoint**: `/health`
* **Method**: `GET`
* **Auth Required**: No

#### Request Example:
```bash
curl -X GET http://185.194.218.92:8000/health
```

#### Response Example:
```json
{
  "status": "healthy",
  "gateway": "online",
  "ollama": "online",
  "model": "gemma4:e4b"
}
```

---

### 2.2. Chat Completions (Secure)
Send messages to the hosted Gemma 4 model. Fully supports both non-streaming and real-time token streaming.

* **Endpoint**: `/v1/chat/completions`
* **Method**: `POST`
* **Auth Required**: Yes (`Bearer <API_KEY>`)

---

## 3. Client Examples

### 3.1. Curl Example (Streaming)

```bash
curl -N http://185.194.218.92:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -d '{
    "model": "gemma4:e4b",
    "messages": [
      {"role": "user", "content": "Write a short 3-word slogan for space exploration."}
    ],
    "stream": true
  }'
```

#### Example Output:
```text
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"gemma4:e4b","choices":[{"index":0,"delta":{"content":"Reach"},"finish_reason":null}]}
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"gemma4:e4b","choices":[{"index":0,"delta":{"content":" Beyond"},"finish_reason":null}]}
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1677652288,"model":"gemma4:e4b","choices":[{"index":0,"delta":{"content":" Limits."},"finish_reason":null}]}
data: [DONE]
```

---

### 3.2. Python Example (OpenAI SDK)

Make sure you have the official SDK installed: `pip install openai`

```python
from openai import OpenAI

# Initialize the client pointing to our secure remote gateway
client = OpenAI(
    base_url="http://185.194.218.92:8000/v1",
    api_key="<YOUR_API_KEY>"
)

# Call the model with streaming
stream = client.chat.completions.create(
    model="gemma4:e4b",
    messages=[
        {"role": "system", "content": "You are a concise science assistant."},
        {"role": "user", "content": "Why is the sky blue in one sentence?"}
    ],
    stream=True,
)

print("Streaming response:")
for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
print()
```

---

### 3.3. Node.js Example (OpenAI SDK)

Make sure you have the official SDK installed: `npm install openai`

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

---

### 3.4. OpenCode TUI / CLI Integration

**OpenCode** is a premium, state-of-the-art developer-centric AI terminal assistant (TUI) from [opencode.ai](https://opencode.ai). You can easily wire your secure remote Gemma 4 instance directly into OpenCode as a custom OpenAI-compatible provider.

#### Step 1: OpenCode Configuration (`opencode.json`)
Create or edit your global OpenCode configuration file.
* **Linux/macOS**: `~/.config/opencode/opencode.json`
* **Windows**: `C:\Users\<username>\.config\opencode\opencode.json`

Add the `hora-gemma` provider using the `@ai-sdk/openai-compatible` engine:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "hora-gemma/gemma4:e4b",
  "provider": {
    "hora-gemma": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Hora Gemma 4",
      "options": {
        "baseURL": "http://185.194.218.92:8000/v1",
        "timeout": 600000,
        "chunkTimeout": 60000
      },
      "models": {
        "gemma4:e4b": {
          "name": "Gemma 4 (4B)"
        }
      }
    }
  }
}
```

#### Step 2: OpenCode Credentials (`auth.json`)
Configure the secure API gateway key.
* **Linux/macOS**: `~/.local/share/opencode/auth.json`
* **Windows**: `C:\Users\<username>\.local\share\opencode\auth.json`

Provide the bearer credentials matching the gateway's custom provider key:

```json
{
  "hora-gemma": {
    "type": "api",
    "key": "hora_live_8e94a7cb2c114f0c9780a1d3fbc9581f"
  }
}
```

#### Step 3: Run and Chat!
Execute queries or launch the full interactive terminal TUI using your custom remote Gemma 4 model:

```bash
# Query the model directly:
opencode run "Tell me a fun space fact in one sentence." --model hora-gemma/gemma4:e4b --pure --dangerously-skip-permissions

# Launch the full split-footer interactive terminal chat TUI:
opencode run --model hora-gemma/gemma4:e4b --pure --dangerously-skip-permissions
```

