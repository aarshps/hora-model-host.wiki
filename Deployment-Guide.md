# Deployment & Operations Guide

End-to-end runbook for standing up the harness on a fresh Ubuntu 24.04
VPS, plus day-2 ops.

---

## 1. Prerequisites

### VPS
| Resource | Minimum | Recommended (Con Taboclo) |
|---|---|---|
| vCPU | 4 (AVX2) | 12 (AMD EPYC) |
| RAM | 12 GB | 48 GB |
| Disk | 50 GB SSD | 100+ GB SSD |
| OS | Ubuntu 22.04 LTS | Ubuntu 24.04 LTS |
| Network | Public IPv4 | Static public IPv4 |

### Local workstation
- Git, Python 3.12+, Node.js 18+, npm, SSH client
- Bitwarden CLI (optional): `npm install -g @bitwarden/cli`

### Third-party
- A model in mind (see [Choosing a Model](Choosing-a-Model))
- A Telegram bot token from [@BotFather](https://t.me/BotFather) **if** you
  plan to install an agent

---

## 2. VPS provisioning

```bash
# Generate keypair (no passphrase for automation)
ssh-keygen -t rsa -b 2048 -f ./test_key -N ""
ssh-copy-id -i ./test_key.pub root@<VPS_IP>

# Verify AVX2 support (required for efficient CPU inference)
ssh -i ./test_key root@<VPS_IP> "lscpu | grep -i avx"

# Base packages
ssh -i ./test_key root@<VPS_IP> \
  "apt update -y && apt install -y python3 python3-venv python3-pip curl git gettext"
```

(`gettext` provides `envsubst`, which the installers use for templating.)

---

## 3. Install Ollama + a starter model

```bash
ssh -i ./test_key root@<VPS_IP>
curl -fsSL https://ollama.com/install.sh | sh
systemctl enable --now ollama

# Pull a fast starter model — see Choosing-a-Model for the full matrix
ollama pull qwen2.5:7b-instruct

# Verify
ollama list
curl http://localhost:11434/v1/models
```

---

## 4. Deploy the gateway

```bash
mkdir -p /opt/hora-model-host
cd /opt/hora-model-host
git clone https://github.com/aarshps/hora-model-host .

python3 -m venv venv
venv/bin/pip install --upgrade pip
venv/bin/pip install -r gateway/requirements.txt

# Configure .env
cat > .env <<EOF
PORT=8000
OLLAMA_BASE_URL=http://localhost:11434
API_KEY=$(python3 -c "import secrets; print(f'hora_live_{secrets.token_hex(16)}')")
MODEL_ID=qwen2.5:7b-instruct
DEPLOYMENT_NAME=Hora Model Host
EOF
chmod 600 .env
cat .env   # note your API_KEY!

# Install systemd unit + start
cp deploy/gateway.service /etc/systemd/system/gateway.service
systemctl daemon-reload
systemctl enable --now gateway

# Verify
systemctl status gateway
journalctl -u gateway -f -n 20
```

---

## 5. Apply the perf-tuning preset

This is the single highest-impact knob after model choice.

```bash
sudo deploy/tune_ollama.sh                # dry-run — prints planned config
sudo deploy/tune_ollama.sh --apply        # write override + restart Ollama
```

Defaults:
- `OLLAMA_KEEP_ALIVE=-1` — model stays resident forever (no cold starts)
- `OLLAMA_MAX_LOADED_MODELS=1` — safe ceiling, no OOM risk
- `OLLAMA_NUM_PARALLEL=1`, `OLLAMA_CONTEXT_LENGTH=8192`
- `OLLAMA_KV_CACHE_TYPE=q4_0`, `OLLAMA_FLASH_ATTENTION=1`
- `OLLAMA_NUM_THREAD=<nproc>`

See [Performance Tuning](Performance-Tuning) for when to deviate.

---

## 6. Firewall

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp       # SSH
ufw allow 8000/tcp     # Gateway (public)
# Do NOT allow 11434 — Ollama stays internal
ufw enable
ufw status verbose
```

---

## 7. Add an agent layer (Telegram bot) — optional

Two well-supported options. See [Choosing an Agent](Choosing-an-Agent) for
the decision matrix.

```bash
# OpenClaw (stable, since Nov 2025)
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=<from-BotFather> \
     deploy/install_openclaw.sh

# Hermes Agent (newer, self-improving, since Feb 2026)
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=<from-BotFather> \
     deploy/install_hermes.sh
```

Then pair the bot:

```text
1. DM your bot on Telegram, send /start
2. Copy the pairing code from the bot's reply
3. On the VPS:
     openclaw pairing approve telegram <CODE>   # or: hermes pair approve telegram <CODE>
```

Full runbooks:
- [OpenClaw Telegram Bot](OpenClaw-Telegram-Bot)
- [Hermes Agent Telegram Bot](Hermes-Agent-Telegram-Bot)

---

## 8. Bitwarden vault sync (optional)

```bash
npm install -g @bitwarden/cli
bw login
echo 'BW_PASSWORD=<master>' >> /opt/hora-model-host/.env
python deploy/sync_secrets.py
```

Vaults `.env` and `test_key` into a `Hora` folder in your Bitwarden vault.
Safe across machine wipes.

---

## 9. Benchmark

```bash
python deploy/benchmark_model.py --model qwen2.5:7b-instruct
# … writes performance_report.md with TTFT, total, ~tokens, t/s for
#   short/medium/long prompts
```

Or sweep every model Ollama has loaded:

```bash
python deploy/benchmark_model.py --all
```

---

## 10. Day-2 operations

### Gateway

```bash
systemctl status gateway
systemctl restart gateway          # after code/.env changes
journalctl -u gateway -f -n 100
```

### Ollama

```bash
systemctl status ollama
systemctl restart ollama
ollama list
ollama pull <model>
ollama rm <model>
```

### Agent (OpenClaw or Hermes)

```bash
export XDG_RUNTIME_DIR=/run/user/0

systemctl --user status openclaw-gateway     # or hermes-gateway
systemctl --user restart openclaw-gateway
journalctl --user -u openclaw-gateway -f -n 100
```

---

## 11. API key rotation

```bash
# 1. Generate
NEW_KEY="hora_live_$(python3 -c 'import secrets; print(secrets.token_hex(16))')"

# 2. Update on VPS
sed -i "s/^API_KEY=.*/API_KEY=$NEW_KEY/" /opt/hora-model-host/.env
systemctl restart gateway

# 3. Update local .env, client configs (OpenCode auth.json, etc.)
# 4. Re-sync to Bitwarden
python deploy/sync_secrets.py
```

---

## 12. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| First request 1–2 min | Cold model load | Apply `tune_ollama.sh --apply` (sets KEEP_ALIVE=-1) |
| `401 Unauthorized` | Wrong/missing Bearer token | Verify `API_KEY` in `.env` and client config |
| OpenCode hangs on connect | Missing public `/` or `/v1` routes | Don't remove them — they're for SDK preflights |
| `502 Bad Gateway` | Ollama not running | `systemctl restart ollama` |
| Bot replies slow | Model too big for CPU | Swap to smaller model — see [Choosing a Model](Choosing-a-Model) |
| Bot won't pair | Daemon not running | `systemctl --user status openclaw-gateway` |
| `envsubst: command not found` | Missing `gettext` | `apt install -y gettext` |
| Python emoji output fails on Windows | cp1252 codepage | `sys.stdout.reconfigure(encoding='utf-8')` |

---

## 13. Upgrading

```bash
cd /opt/hora-model-host
git pull
venv/bin/pip install -r gateway/requirements.txt
systemctl restart gateway

# If you tuned Ollama before, re-apply (script is idempotent)
sudo deploy/tune_ollama.sh --apply
```

---

## See also

- [Architecture](Architecture)
- [Performance Tuning](Performance-Tuning)
- [Choosing a Model](Choosing-a-Model)
- [Choosing an Agent](Choosing-an-Agent)
