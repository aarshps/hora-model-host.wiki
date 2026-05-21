# System Architecture

The **Hora Model Host** architecture is designed to securely expose local LLMs running on a remote CPU-only VPS to the public internet while ensuring strict access control, standard protocols (OpenAI compatibility), and near-zero latency overhead.

---

## Architecture Diagram

The flow below represents a client querying the Gemma 4 LLM:

```mermaid
sequenceDiagram
    autonumber
    actor Client as External Client
    participant GW as FastAPI Gateway (Port 8000)
    participant OL as Ollama Daemon (Port 11434)
    participant GM as Gemma 4 LLM (RAM/CPU)

    Client->>GW: POST /v1/chat/completions (with Bearer Token)
    Note over GW: Validates Bearer Token<br/>against local .env API Key
    
    alt Invalid/Missing Token
        GW-->>Client: 401 Unauthorized (Access Denied)
    else Valid Token
        GW->>OL: Forwards request to localhost:11434/v1/chat/completions
        OL->>GM: Runs optimized CPU inference (Gemma 4 E4B)
        
        loop Token Streaming (Event-Stream)
            GM-->>OL: Streaming chunk
            OL-->>GW: Forward chunk (chunks of bytes)
            GW-->>Client: Stream SSE event chunk (data: {...})
        end
        
        OL-->>GW: [STREAM DONE]
        GW-->>Client: data: [DONE]
    end
```

---

## Component Details

### 1. External Client
Any standard client capable of talking to an OpenAI-compatible API (e.g., LangChain, LlamaIndex, official OpenAI Python/Node SDKs, `curl`, or frontend apps). Requests must include:
* Header: `Authorization: Bearer <API_KEY>`

### 2. FastAPI Gateway (Security Reverse Proxy)
* **Technology**: Python 3.12, FastAPI, Uvicorn, HTTPX.
* **Role**: Acts as the gatekeeper. It intercepts all public inbound traffic on port `8000`.
* **Security Layer**: Rejects any requests lacking a valid `Authorization` header matching the server's `.env` configuration.
* **Proxy Engine**: An asynchronous reverse proxy powered by `httpx.AsyncClient` that forwards incoming requests directly to local Ollama on a stream-by-stream basis, preserving chunking and preventing high memory usage on the VPS.
* **Service Management**: Run under systemd as `gateway.service`, ensuring persistent execution and automated restarts.

### 3. Ollama (Model Host Backend)
* **Technology**: Ollama (C++ / Go native runner).
* **Role**: Hosts and manages LLMs locally. It is bound to `127.0.0.1:11434` so it cannot be accessed directly from the public internet.
* **Model**: **Gemma 4 E4B** (`gemma4:e4b`). This model is highly optimized for CPU inference, taking advantage of local CPU instruction sets (AVX2/AVX-512) to deliver ~15-20 tokens per second without a discrete GPU.

### 4. Firewall (UFW)
* **Port 8000/TCP**: Open to allow public API requests.
* **Port 11434/TCP (Ollama)**: Kept closed to the public. All communication must traverse the secure FastAPI gateway.
* **Port 22/TCP (SSH)**: Protected by standard host configuration.
