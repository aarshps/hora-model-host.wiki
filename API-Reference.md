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
