# System Architecture

**Hora Model Host** is a layered harness. Each layer is independent, swappable,
and reusable across deployments:

```
┌───────────────────────────────────────────────────────────────────────┐
│                          USER SURFACES                                 │
│   Telegram · Discord · Slack · WhatsApp · OpenCode TUI · curl · SDKs  │
└───────────────────────┬───────────────────────────────────────────────┘
                        │
┌───────────────────────▼───────────────────────────────────────────────┐
│              AGENT LAYER  (pick one, both, or neither)                │
│   OpenClaw gateway  ·  Hermes Agent gateway  ·  Direct API access     │
│   - Bot pairing                                                        │
│   - Tool calling (bash, browser, files, cron, …)                       │
│   - Persistent memory / skills                                         │
└───────────────────────┬───────────────────────────────────────────────┘
                        │ OpenAI-compatible HTTP (Bearer-auth'd)
┌───────────────────────▼───────────────────────────────────────────────┐
│                MODEL-SERVING LAYER  (this harness)                    │
│   ┌──────────────────────────────────────────────┐                    │
│   │  FastAPI Gateway  (port 8000, public)        │                    │
│   │  - Bearer-token auth                          │                    │
│   │  - Async streaming reverse proxy              │                    │
│   │  - Public discovery routes for SDK preflights │                    │
│   └─────────────────────┬────────────────────────┘                    │
│                         │ localhost:11434                              │
│   ┌─────────────────────▼────────────────────────┐                    │
│   │  Ollama daemon (private, UFW-blocked port)    │                   │
│   │  - Tuned via deploy/tune_ollama.sh            │                   │
│   │  - Hosts whatever MODEL_ID you've pulled      │                   │
│   └──────────────────────────────────────────────┘                    │
└───────────────────────────────────────────────────────────────────────┘
```

---

## Network Topology (concrete)

```
┌─────────────────────────────────────────────────────────────────┐
│                         INTERNET                                │
│   [SDK clients]   [Telegram cloud]   [Slack/Discord cloud]      │
└───────┬────────────────────┬──────────────────────┬─────────────┘
        │ Port 8000          │ Long-poll/webhooks   │ websockets
┌───────▼────────────────────▼──────────────────────▼─────────────┐
│                    CONTABO VPS                                  │
│                                                                 │
│   FastAPI Gateway  ──── OpenClaw Gateway ──── Hermes Gateway   │
│        :8000               :18789                  :18791       │
│         │                    │                       │           │
│         └────────────────────┴───────────────────────┘           │
│                          │                                       │
│                  localhost:11434                                │
│              ┌────────────▼────────────────┐                    │
│              │     Ollama Daemon           │                    │
│              │   - Tuned KV cache (q4_0)   │                    │
│              │   - FLASH_ATTENTION=1       │                    │
│              │   - KEEP_ALIVE=-1           │                    │
│              │   - Single model resident   │                    │
│              └─────────────────────────────┘                    │
│                                                                 │
│   UFW:  ✅ 8000/tcp public  ✅ 22/tcp SSH                       │
│         ❌ 11434/tcp blocked   ❌ 18789/tcp internal-only       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Why a layered design?

The harness deliberately separates **model serving** from **agent logic**:

- The **FastAPI gateway** never changes when you swap models or agents —
  it's a pure reverse proxy.
- The **Ollama daemon** never changes when you swap agents — agents talk
  to it over standard OpenAI-compatible HTTP.
- The **agent** (OpenClaw, Hermes, or your own) plugs in on top and only
  needs to know the gateway URL and API key.

This is what makes the repo reusable: someone forking it can keep the model
layer, swap the agent, and ship.

---

## Request lifecycle (Telegram message → answer)

```mermaid
sequenceDiagram
    actor U as Telegram user
    participant TG as Telegram cloud
    participant AG as Agent gateway (OpenClaw / Hermes)
    participant GW as FastAPI gateway (8000)
    participant OL as Ollama (11434)
    participant LL as LLM in RAM

    U->>TG: "Schedule a backup for 2am"
    TG->>AG: webhook / long-poll
    AG->>AG: load persona, memory, tool catalog
    AG->>GW: POST /v1/chat/completions (streaming)
    GW->>GW: validate Bearer token
    GW->>OL: forward to localhost:11434
    OL->>LL: run inference (CPU, KV-cache q4_0)

    loop streaming tokens
        LL-->>OL: chunk
        OL-->>GW: chunk
        GW-->>AG: chunk
        AG-->>TG: chunk (telegram edit-message stream)
        TG-->>U: visible token update
    end

    AG->>AG: detect tool call (e.g. cron)
    AG->>AG: execute (cron job created)
    AG->>GW: follow-up generation (summarize result)
    GW->>OL: forward
    OL->>LL: run
    LL-->>AG: "Done — backup scheduled for 2am"
    AG-->>TG: final reply
    TG-->>U: "Done — backup scheduled for 2am"
```

---

## Component details

### 1. FastAPI Gateway (security reverse proxy)

| Attribute | Value |
|---|---|
| Tech | Python 3.12, FastAPI, Uvicorn, httpx |
| Port | 8000 (public) |
| Service | `gateway.service` (systemd, root scope) |
| Install path | `/opt/hora-model-host/` |
| Configured via | `.env` (MODEL_ID, API_KEY, OLLAMA_BASE_URL, DEPLOYMENT_NAME) |

Responsibilities:
- Validates `Authorization: Bearer <API_KEY>` against `.env`.
- Exposes unauthenticated discovery (`/`, `/v1`, `/health`) so OpenAI-style
  SDKs don't hang on preflight 401s.
- Async streaming reverse proxy via `httpx.AsyncClient(stream=True)`.
- Strips `content-length` / `transfer-encoding` / `connection` so HTTP
  framing doesn't double-encode.

### 2. Ollama daemon

| Attribute | Value |
|---|---|
| Tech | Ollama (Go + C++ runner) |
| Port | 11434 (localhost only) |
| Service | `ollama.service` (systemd) |
| Tuned by | `deploy/tune_ollama.sh` |
| Default model | whatever you set via `MODEL_ID` |

### 3. Agent layer (OpenClaw / Hermes Agent)

| Attribute | Value |
|---|---|
| Install path | `/root/.openclaw/` or `/root/.hermes/` |
| Service | `openclaw-gateway` / `hermes-gateway` (user-level systemd) |
| Configured via | `openclaw.json` / `config.yaml` from `deploy/templates/` |
| Talks to model via | `http://localhost:11434` (Ollama direct) or the gateway URL |

### 4. UFW firewall

| Port | Access | Purpose |
|---|---|---|
| 22 | Public | SSH |
| 8000 | Public | Gateway |
| 11434 | Internal only | Ollama |
| 18789 / 18791 | Internal only | Agent gateways |

---

## Security model

1. **Network isolation** — Ollama and agent gateways bind localhost only; UFW blocks them externally.
2. **Bearer-token auth** — all non-discovery gateway routes require a valid token.
3. **DM pairing** — agents require a one-time pairing handshake before responding to any Telegram user.
4. **Sandboxed tool execution** — agent tools run inside a per-session workspace, not the whole filesystem.
5. **Secrets segregation** — `.env`, SSH keys, and agent tokens are gitignored and vaulted in Bitwarden.

---

## Key design decision: public discovery endpoints

Many OpenAI-compatible SDKs send unauthenticated `GET /` or `GET /v1` before
making API calls. If those return `401`, clients silently hang. The gateway
deliberately exposes `/`, `/v1`, and `/health` as public endpoints returning
small JSON status payloads so SDK preflights succeed.

---

## See also

- [Performance Tuning](Performance-Tuning)
- [Choosing a Model](Choosing-a-Model)
- [Choosing an Agent](Choosing-an-Agent)
