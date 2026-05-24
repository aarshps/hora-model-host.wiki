# Hora Model Host Wiki

> A reusable, **model-agnostic** harness for hosting open-source LLMs on a
> CPU-only VPS — with a secure OpenAI-compatible gateway, perf tuning
> scripts, and one-shot installers for the **OpenClaw** and **Hermes Agent**
> messaging agents (Telegram, Discord, Slack, WhatsApp…).
>
> The reference deployment is **"Con Taboclo"** — our personal Telegram
> agent running on a Contabo VPS. Fork the repo, swap the values, and you
> have your own.

---

## 📖 Documentation map

### Getting started
| Page | What it covers |
|---|---|
| **[Deployment Guide](Deployment-Guide)** | VPS → Ollama → gateway → firewall, end to end |
| **[Architecture](Architecture)** | Network topology, components, security model |
| **[API Reference](API-Reference)** | Endpoints, auth, streaming, client SDKs |

### Going fast
| Page | What it covers |
|---|---|
| **[Performance Tuning](Performance-Tuning)** | The `tune_ollama.sh` recipe + the bandwidth ceiling math |
| **[Choosing a Model](Choosing-a-Model)** | Speed/quality matrix for CPU-only VPSes |

### Adding an agent (Telegram bot)
| Page | What it covers |
|---|---|
| **[Choosing an Agent](Choosing-an-Agent)** | OpenClaw vs Hermes Agent decision matrix |
| **[OpenClaw Telegram Bot](OpenClaw-Telegram-Bot)** | Reference setup — what "Con Taboclo" runs |
| **[Hermes Agent Telegram Bot](Hermes-Agent-Telegram-Bot)** | Alternative agent, with one-shot OpenClaw migration |
| **[Agent Skills](Agent-Skills)** | Knowledge-transfer memo for AI agents working on this repo |

---

## 🚀 Five-minute path to "Con Taboclo"

If you have a fresh Ubuntu 24.04 VPS, an Ollama model in mind, and a
Telegram bot token, the full happy path is:

```bash
ssh -i test_key root@<VPS_IP>
git clone https://github.com/aarshps/hora-model-host /opt/hora-model-host
cd /opt/hora-model-host

# 1. Gateway
bash deploy/install.sh

# 2. Make Ollama fast
sudo deploy/tune_ollama.sh --apply

# 3. Pick + pull a fast model
ollama pull qwen2.5:7b-instruct
echo 'MODEL_ID=qwen2.5:7b-instruct' >> .env
systemctl restart gateway

# 4. Wire up Telegram via OpenClaw (or install_hermes.sh)
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=<token> \
     deploy/install_openclaw.sh

# 5. On Telegram: DM the bot, send /start, copy the pairing code,
#    then back on the VPS:
openclaw pairing approve telegram <CODE>
```

That's it — you now have a self-hosted personal AI agent reachable from
your phone.

---

## 🏗️ Dependencies

### VPS Server-Side
- Ubuntu 24.04 LTS, Python 3.12+, Ollama, systemd, UFW
- Python: FastAPI ≥0.110, Uvicorn ≥0.28, httpx ≥0.27, python-dotenv ≥1.0
- One of: **OpenClaw** or **Hermes Agent** (one-shot installers ship in `deploy/`)

### Local workstation
- Git, Python 3.12+, Node.js 18+, npm, SSH client
- *(optional)* Bitwarden CLI for vault sync

### Third-party services
- VPS provider (Contabo, Hetzner, anything)
- Telegram (for the bot token)
- GitHub (repo + wiki hosting)
- *(optional)* Bitwarden (encrypted secrets vault)

---

## 🌐 Gateway endpoints

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /` | — | Public discovery |
| `GET /v1` | — | OpenAI-style discovery |
| `GET /health` | — | Ollama liveness + current model |
| `POST /v1/chat/completions` | Bearer | Chat completion (streaming or not) |
| `* /{path}` | Bearer | Catch-all reverse-proxy to Ollama |

Full details on [API Reference](API-Reference).

---

## ⚡ Current Con Taboclo numbers

| Metric | Value |
|---|---|
| **Hardware** | AMD EPYC, 12 cores, 48 GB RAM, no GPU (Contabo VPS XL) |
| **Gateway overhead** | <1 ms per request |
| **Model speed (qwen2.5:7b Q4)** | 4–7 tokens/sec (recommended) |
| **Model speed (qwen3.6:35b)** | 1.19 t/s (legacy, do not use for chat) |
| **Cold start** | 0 s with `OLLAMA_KEEP_ALIVE=-1` |

See [Performance Tuning](Performance-Tuning) for the full benchmark.
