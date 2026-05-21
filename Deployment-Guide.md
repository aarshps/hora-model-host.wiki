# Deployment & Operations Guide

Complete step-by-step guide to deploy, operate, and maintain the **Hora Model Host** from scratch.

---

## 1. Prerequisites

### VPS Requirements
| Resource | Minimum | Recommended |
|---|---|---|
| vCPU | 4 cores (AVX2) | 6+ cores (AMD EPYC) |
| RAM | 12 GB | 16+ GB |
| Disk | 50 GB SSD | 100+ GB SSD |
| OS | Ubuntu 22.04 LTS | Ubuntu 24.04 LTS |
| Network | Public IPv4 | Static public IPv4 |

### Local Workstation
- Git, Python 3.12+, Node.js 18+, npm, SSH client
- Bitwarden CLI: `npm install -g @bitwarden/cli`

---

## 2. VPS Provisioning

### 2.1. Generate SSH Keypair
```bash
ssh-keygen -t rsa -b 2048 -f ./test_key -N ""
ssh-copy-id -i ./test_key.pub root@YOUR_VPS_IP
```

### 2.2. Verify CPU Capabilities
```bash
ssh -i ./test_key root@YOUR_VPS_IP "lscpu | grep -i avx"
```
You should see `avx2` in the output — required for efficient CPU inference.

### 2.3. Install System Packages
```bash
ssh -i ./test_key root@YOUR_VPS_IP
apt update -y && apt install -y python3 python3-venv python3-pip curl git
```

---

## 3. Ollama Installation & Model Pull

### 3.1. Install Ollama
```bash
curl -fsSL https://ollama.com/install.sh | sh
systemctl enable ollama
systemctl start ollama
```

### 3.2. Pull the Model
```bash
ollama pull gemma4:e4b    # ~9.6 GB download, 5-15 minutes
```

### 3.3. Verify
```bash
ollama list
curl http://localhost:11434/v1/models
```

---

## 4. Gateway Deployment

### 4.1. Clone or Upload Code
```bash
mkdir -p /opt/hora-model-host
cd /opt/hora-model-host
git clone https://github.com/aarshps/hora-model-host.git .
```
Or upload via SFTP from your local machine.

### 4.2. Python Virtual Environment
```bash
python3 -m venv /opt/hora-model-host/venv
/opt/hora-model-host/venv/bin/pip install --upgrade pip
/opt/hora-model-host/venv/bin/pip install -r gateway/requirements.txt
```

### 4.3. Environment Configuration
```bash
cat <<EOF > /opt/hora-model-host/.env
PORT=8000
OLLAMA_BASE_URL=http://localhost:11434
API_KEY=$(python3 -c "import secrets; print(f'hora_live_{secrets.token_hex(16)}')")
GEMMA_MODEL=gemma4:e4b
EOF
chmod 600 /opt/hora-model-host/.env
cat /opt/hora-model-host/.env   # Note your API_KEY!
```

### 4.4. Systemd Service Setup
```bash
cp deploy/gateway.service /etc/systemd/system/gateway.service
systemctl daemon-reload
systemctl enable gateway
systemctl start gateway
```

### 4.5. Verify Service
```bash
systemctl status gateway
journalctl -u gateway -f -n 20
```

---

## 5. Firewall Configuration (UFW)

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

## 6. Environment Variables Reference

| Variable | Required | Description | Default |
|---|---|---|---|
| `PORT` | No | Gateway listen port | `8000` |
| `OLLAMA_BASE_URL` | No | Internal Ollama URL | `http://localhost:11434` |
| `API_KEY` | **Yes** | Bearer auth token | — |
| `GEMMA_MODEL` | No | Ollama model ID | `gemma4:e4b` |
| `BW_PASSWORD` | No | Bitwarden master password (local `.env` only) | — |

---

## 7. Bitwarden Vault Sync

Securely vault your `.env` and SSH key into your Bitwarden vault under a `"Hora"` folder.

### Prerequisites
1. Install: `npm install -g @bitwarden/cli`
2. Login: `bw login`
3. Add `BW_PASSWORD=your_master_password` to your local `.env`

### Run Sync
```powershell
# Windows:
.\deploy\sync_secrets.ps1

# Cross-platform:
python deploy/sync_secrets.py
```

### What It Does
1. Unlocks vault using `BW_PASSWORD` from `.env`
2. Finds/creates `"Hora"` folder in your vault
3. Creates/updates secure notes for `.env` and `test_key`
4. Prevents duplicates by updating existing items

---

## 8. Managing Services

### Gateway
```bash
systemctl status gateway           # Check health
systemctl restart gateway          # Restart after code changes
systemctl stop gateway             # Stop service
journalctl -u gateway -f -n 100    # Stream live logs
```

### Ollama
```bash
systemctl status ollama
systemctl restart ollama
ollama list                        # List models
ollama pull <model_name>           # Pull new model
ollama rm <model_name>             # Remove model
```

---

## 9. API Key Rotation

1. Generate new key:
   ```bash
   python3 -c "import secrets; print(f'hora_live_{secrets.token_hex(16)}')"
   ```
2. Update `/opt/hora-model-host/.env` on VPS
3. Restart gateway: `systemctl restart gateway`
4. Update local `.env` and client configs (OpenCode `auth.json`, etc.)
5. Re-sync to Bitwarden: `python deploy/sync_secrets.py`

---

## 10. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| First request takes 1-2 min | Cold model load into RAM | Wait; set `OLLAMA_KEEP_ALIVE=-1` |
| `401 Unauthorized` | Wrong/missing Bearer token | Verify API_KEY in `.env` and client |
| OpenCode hangs on connect | Missing public `/` or `/v1` routes | Ensure gateway has discovery endpoints |
| `502 Bad Gateway` | Ollama not running | `systemctl restart ollama` |
| `npm` hooks fail | `node` not on PATH | Add Node.js to PATH explicitly |
| Python emoji output fails | Windows cp1252 encoding | Force UTF-8 in script |

---

## 11. Optimization Tips

### Eliminate Cold Start Latency
```bash
systemctl edit ollama
# Add under [Service]:
Environment="OLLAMA_KEEP_ALIVE=-1"
# Then: systemctl restart ollama
```

### Add HTTPS/TLS (Production)
Deploy Caddy as a reverse proxy in front of port 8000:
```bash
apt install caddy
# Configure Caddyfile with your domain + auto-SSL
```

### Rate Limiting
Add FastAPI middleware for per-IP rate limiting to prevent abuse.

### Health Monitoring
Set up UptimeRobot or similar to ping `/health` every 5 minutes.

### Model Upgrades
With more RAM, consider larger models for higher quality:
- `gemma4:e12b` — 12B params, needs ~24 GB RAM
- `gemma4:e27b` — 27B params, needs ~48 GB RAM
