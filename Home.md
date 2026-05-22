# Welcome to the Hora Model Host Wiki

> A complete, production-ready harness for hosting Google's **Gemma 4 LLM** on a CPU-only VPS, exposed as a secure OpenAI-compatible API — with Bitwarden vault integration and OpenCode TUI support.

---

## 📖 Documentation

| Page | Description |
|---|---|
| **[Architecture](Architecture)** | System design, network topology, component details, security model |
| **[API Reference](API-Reference)** | All endpoints, authentication, request/response schemas, client examples |
| **[Deployment Guide](Deployment-Guide)** | Step-by-step setup, operations runbook, Bitwarden sync, troubleshooting |

---

## 🏗️ Dependencies

### VPS Server-Side

| Dependency | Version | Purpose |
|---|---|---|
| Ubuntu/Debian | 24.04 LTS | Host OS |
| Python | 3.12+ | Gateway runtime |
| Ollama | latest | LLM inference engine |
| systemd | built-in | Service management |
| UFW | built-in | Firewall |
| FastAPI | ≥0.110.0 | API framework |
| Uvicorn | ≥0.28.0 | ASGI server |
| httpx | ≥0.27.0 | Async HTTP client |
| python-dotenv | ≥1.0.1 | Env file loader |

### Local Developer Workstation

| Dependency | Version | Purpose |
|---|---|---|
| Git | latest | Version control |
| Python | 3.12+ | Deploy/sync scripts |
| Node.js | 18+ | Bitwarden CLI & OpenCode runtime |
| npm | 10+ | Package manager |
| Bitwarden CLI | latest | Secrets vault (`npm i -g @bitwarden/cli`) |
| OpenCode | latest | Terminal AI assistant (optional) |
| SSH client | built-in | VPS access |

### Third-Party Services

| Service | Purpose | Required? |
|---|---|---|
| VPS provider (Contabo) | Remote host | ✅ Yes |
| GitHub | Repo & wiki hosting | ✅ Yes |
| Bitwarden | Encrypted secrets vault | 🟡 Recommended |

---

## 🌐 Service Endpoints

| Endpoint | Method | Auth | Purpose |
|---|---|---|---|
| `http://185.194.218.92:8000/` | GET | No | Root discovery |
| `http://185.194.218.92:8000/v1` | GET | No | API v1 discovery |
| `http://185.194.218.92:8000/health` | GET | No | Health check |
| `http://185.194.218.92:8000/v1/chat/completions` | POST | Bearer | Chat completions |

---

## ⚡ Performance Benchmarks

| Metric | Value |
|---|---|
| **Hardware** | AMD EPYC CPU (12 Cores, 48GB RAM, No GPU) |
| **Model** | Gemma 4 E4B (4-bit quantized, 9.6 GB) |
| **Cold Start (TTFT)** | ~50 seconds – 2 minutes |
| **Active Generation** | 9.13 tokens/second |
| **Gateway Memory** | ~34 MB (peak 35 MB) |
| **Gateway Overhead** | <1ms per request |
