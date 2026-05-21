# Deployment & Operations Guide

This guide explains how to administer, monitor, and update the **Hora Model Host** on the remote VPS.

---

## 1. Directory Structure on VPS

All host code and gateway services reside under the `/app/hora-model-host` directory:

```text
/app/hora-model-host/
├── .env                  # Secrets, Port, and Model Configs (gitignored)
├── gateway/              # FastAPI Python application
│   ├── config.py
│   └── main.py
├── venv/                 # Python 3.12 Virtual Environment
└── deploy/
    ├── gateway.service   # Systemd service unit source
    └── install.sh        # Installer script executed during bootstrap
```

---

## 2. Managing Services (Systemd)

The FastAPI API Gateway is managed by the systemd daemon as a service named `gateway`.

### Status and Health
To view whether the service is running, active, and how much memory it uses:
```bash
systemctl status gateway
```

### Starting and Stopping
```bash
# Start the gateway
systemctl start gateway

# Stop the gateway
systemctl stop gateway

# Restart the gateway (e.g. after code changes or config edits)
systemctl restart gateway
```

### Viewing Logs
To stream stdout/stderr logs from the gateway service in real-time:
```bash
journalctl -u gateway -f -n 100
```

---

## 3. Configuration & API Key Rotation

The gateway reads configurations from `/app/hora-model-host/.env`. 

To change settings (such as the port, backend URL, hosted model, or secret API Key):
1. SSH into the VPS.
2. Edit `/app/hora-model-host/.env` using a terminal editor (e.g. `nano`):
   ```bash
   nano /app/hora-model-host/.env
   ```
3. Update the key:
   ```env
   PORT=8000
   OLLAMA_BASE_URL=http://localhost:11434
   API_KEY=hora_live_your_new_secure_key_here
   GEMMA_MODEL=gemma4:e4b
   ```
4. Restart the service to apply changes:
   ```bash
   systemctl restart gateway
   ```

---

## 4. Managing LLMs (Ollama)

Ollama runs locally as a system daemon. You can manage models directly using the `ollama` CLI on the VPS:

### View Downloaded Models
```bash
ollama list
```

### Download a New Model
To download another model from the Ollama library (e.g., a larger model if you upgrade to a GPU-enabled VPS, or a smaller specialized one):
```bash
# Example: Download Llama 3 8B
ollama pull llama3
```

### Delete/Remove a Model
```bash
ollama rm gemma4:e4b
```

---

## 5. Firewall Management (UFW)

The server utilizes the Uncomplicated Firewall (UFW) to enforce access controls.

* Check firewall status:
  ```bash
  ufw status verbose
  ```
* Allow traffic on port `8000` (FastAPI Gateway):
  ```bash
  ufw allow 8000/tcp
  ```
* Revoke public traffic on port `8000`:
  ```bash
  ufw delete allow 8000/tcp
  ```
* Ollama (`11434`) must NEVER be exposed publicly:
  * Ensure no rule allows `11434/tcp` inbound from external networks.
