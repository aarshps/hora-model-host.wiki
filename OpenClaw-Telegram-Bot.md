# OpenClaw Telegram Bot ("Con Taboclo")

End-to-end runbook for installing [OpenClaw](https://openclaw.ai) on top of
your Hora Model Host VPS and pairing it with a Telegram bot. This is the
reference deployment — "Con Taboclo" is the working example we run for
ourselves.

## Prerequisites

- Hora Model Host gateway is deployed and `/health` returns `ollama: online`
  (see [Deployment Guide](Deployment-Guide)).
- You've picked a model and pulled it (`ollama pull <MODEL_ID>`,
  see [Choosing a Model](Choosing-a-Model)).
- You've created a Telegram bot via **[@BotFather](https://t.me/BotFather)**
  and saved the bot token.

## One-shot installer

The reusable installer is in [`deploy/install_openclaw.sh`](https://github.com/aarshps/hora-model-host/blob/master/deploy/install_openclaw.sh).
It:

1. Installs the OpenClaw CLI globally (if missing).
2. Materializes the config from [`deploy/templates/openclaw.json`](https://github.com/aarshps/hora-model-host/blob/master/deploy/templates/openclaw.json),
   substituting your `MODEL_ID` and `TELEGRAM_BOT_TOKEN`.
3. Drops the reference `IDENTITY.md` and `TOOLS.md` into the workspace.
4. Pulls your model via Ollama if not already present.
5. Installs the user-level systemd daemon and starts the gateway.

```bash
ssh -i test_key root@<VPS_IP>
cd /opt/hora-model-host
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=123456:AAEXAMPLE \
     deploy/install_openclaw.sh
```

## Pairing

The DM pairing flow is intentionally one-time-only to prevent random Telegram
users from invoking your agent.

1. On Telegram, message your bot and send `/start`.
2. The bot replies with a **Pairing Code** (e.g. `ABCDEFGH`).
3. Approve from the VPS:

   ```bash
   openclaw pairing approve telegram ABCDEFGH
   ```

4. The bot replies "Paired." — you now have exclusive control.

## What "Con Taboclo" can do

The tool allowlist baked into [`deploy/templates/openclaw.json`](https://github.com/aarshps/hora-model-host/blob/master/deploy/templates/openclaw.json):

| Tool | Purpose |
|---|---|
| `bash` | Run shell commands inside the workspace |
| `process` | Spawn long-running background processes |
| `read` / `write` / `edit` | Filesystem operations in the workspace |
| `sessions_*` | Spawn sub-sessions for parallel/background work |
| `browser` | Headless web browsing for fresh info |
| `cron` | Schedule recurring tasks |

The behaviour contract lives in [`IDENTITY.md`](https://github.com/aarshps/hora-model-host/blob/master/deploy/templates/IDENTITY.md)
(persona) and [`TOOLS.md`](https://github.com/aarshps/hora-model-host/blob/master/deploy/templates/TOOLS.md)
(when to reach for which tool). Both are workspace-mounted so the agent
re-reads them on every session.

Edit those files to customise behaviour for your own deployment — that's
the whole point of templating them.

## Managing the service

OpenClaw installs as a **root user-level** systemd service. To touch it
you need `XDG_RUNTIME_DIR` set so systemd can find the right bus:

```bash
export XDG_RUNTIME_DIR=/run/user/0

systemctl --user status openclaw-gateway
systemctl --user restart openclaw-gateway       # required after openclaw.json edits
journalctl --user -u openclaw-gateway -f -n 100
```

## Updating the config

After editing `/root/.openclaw/openclaw.json` (or rerunning the installer
with new values):

```bash
export XDG_RUNTIME_DIR=/run/user/0
systemctl --user restart openclaw-gateway
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Bot doesn't respond to `/start` | Wrong token, or daemon not running | Check `systemctl --user status openclaw-gateway` and the token in `openclaw.json` |
| "Pairing Code" never appears | DM came before daemon started | Restart daemon, send `/start` again |
| Replies are very slow | Model too big for CPU | See [Performance Tuning](Performance-Tuning) — swap to `qwen2.5:7b-instruct` or `phi-4-mini` |
| Bot replies but tools never run | Sandbox config too tight | Check `agents.defaults.sandbox.allow` in `openclaw.json` |
| Bot answers wrong account | DM came from non-paired user | Re-approve: `openclaw pairing approve telegram <CODE>` |

## See also

- [Choosing an Agent](Choosing-an-Agent) — OpenClaw vs Hermes
- [Hermes Agent Telegram Bot](Hermes-Agent-Telegram-Bot) — alternative agent
- [Performance Tuning](Performance-Tuning) — make replies fast
- [Choosing a Model](Choosing-a-Model) — pick the right backend model
