# System Architecture

The **Hora Model Host** securely exposes LLMs running on a remote CPU-only VPS to the public internet via an OpenAI-compatible API with strict access control.

---

## Network Topology

```
┌─────────────────────────────────────────────────────────────────┐
│                         INTERNET                                │
│   [Any OpenAI-compatible Client]                                │
│        curl / Python SDK / Node SDK / OpenCode TUI              │
│                           │                                     │
│                   Authorization: Bearer <KEY>                   │
└───────────────────────────┼─────────────────────────────────────┘
                            │ Port 8000 (Public)
┌───────────────────────────┼─────────────────────────────────────┐
│                    CONTABO VPS (185.194.218.92)                  │
│              ┌────────────▼────────────────┐                    │
│              │   FastAPI Gateway (Uvicorn) │                    │
│              │   - Bearer Auth Validation  │                    │
│              │   - Async Stream Proxy      │                    │
│              │   - Public Discovery Routes │                    │
│              └────────────┬────────────────┘                    │
│                           │ localhost:11434 (Private)            │
│              ┌────────────▼────────────────┐                    │
│              │     Ollama Daemon           │                    │
│              │   - Gemma 4 E4B (9.6 GB)   │                    │
│              │   - CPU AVX2 Optimized      │                    │
│              └─────────────────────────────┘                    │
│   [UFW Firewall]                                                │
│     ✅ 8000/tcp → Public    ✅ 22/tcp → SSH                     │
│     ❌ 11434/tcp → Blocked                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Request Lifecycle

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
            OL-->>GW: Forward chunk (bytes)
            GW-->>Client: Stream SSE event chunk (data: {...})
        end
        
        OL-->>GW: [STREAM DONE]
        GW-->>Client: data: [DONE]
    end
```

---

## Component Details

### 1. FastAPI Gateway (Security Reverse Proxy)

| Attribute | Value |
|---|---|
| **Technology** | Python 3.12, FastAPI, Uvicorn, HTTPX |
| **Port** | 8000 (public) |
| **Service** | `gateway.service` (systemd) |
| **Install Path** | `/opt/hora-model-host/` |

**Responsibilities**:
- Intercepts all public traffic on port 8000
- Validates `Authorization: Bearer <API_KEY>` against `.env`
- Exposes unauthenticated discovery endpoints (`/`, `/v1`, `/health`) for client pre-flight checks
- Async reverse proxy via `httpx.AsyncClient` with `stream=True` — pipes Ollama chunks to client
- Strips `content-length`, `transfer-encoding`, `connection` headers to prevent HTTP framing conflicts

### 2. Ollama (Model Host Backend)

| Attribute | Value |
|---|---|
| **Technology** | Ollama (C++ / Go native runner) |
| **Port** | 11434 (localhost only) |
| **Model** | `gemma4:e4b` (4-bit quantized, 9.6 GB) |
| **Keep-Alive** | 5 min default (set `-1` for permanent) |

**Responsibilities**:
- Hosts and manages LLMs locally, bound to `127.0.0.1:11434`
- Exploits CPU instruction sets (AVX2/AVX-512) for fast inference
- OpenAI-compatible API at `/v1/chat/completions`

### 3. UFW Firewall

| Port | Protocol | Access | Purpose |
|---|---|---|---|
| 8000 | TCP | ✅ Public | FastAPI Gateway |
| 22 | TCP | ✅ SSH | Server management |
| 11434 | TCP | ❌ Blocked | Ollama (internal only) |

---

## Security Model

1. **Network Isolation**: Ollama binds to `127.0.0.1` only; UFW blocks port 11434 externally
2. **Authentication**: All non-discovery endpoints require valid Bearer token
3. **Secrets Segregation**: API keys stored in `.env` (gitignored), SSH keys gitignored, both vaulted in Bitwarden
4. **Discovery Endpoints**: `/`, `/v1`, `/health` are deliberately public to support OpenAI-compatible client pre-flight checks without authentication hangs
5. **CORS**: Permissive (`*`) for development convenience — restrict in production

---

## Key Design Decision: Public Discovery Endpoints

Many OpenAI-compatible SDKs (including `@ai-sdk/openai-compatible` used by OpenCode) send unauthenticated `GET /` or `GET /v1` before making API calls. If these return `401`, clients silently fail or hang indefinitely. The gateway deliberately exposes these as public routes returning simple JSON health status.
