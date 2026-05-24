# Hermes Agent Telegram Bot

End-to-end runbook for installing [Hermes Agent](https://hermes-agent.org)
(by Nous Research) on top of your Hora Model Host VPS, with optional
one-shot migration from an existing OpenClaw install.

Hermes is the leading 2026 alternative to OpenClaw — same multi-channel
model, plus a built-in **self-improving skills loop** (the agent writes and
improves its own skills from experience).

## Prerequisites

- Hora Model Host gateway deployed, `/health` shows `ollama: online`.
- A model pulled via Ollama (see [Choosing a Model](Choosing-a-Model)).
- A Telegram bot token from **[@BotFather](https://t.me/BotFather)**.
- *(optional)* An existing OpenClaw install you want to migrate from.

## One-shot installer

```bash
ssh -i test_key root@<VPS_IP>
cd /opt/hora-model-host

# Fresh install:
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=123456:AAEXAMPLE \
     deploy/install_hermes.sh

# Or migrate from OpenClaw (preserves persona, memories, skills, allowlists, keys):
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=123456:AAEXAMPLE \
     MIGRATE_FROM_OPENCLAW=1 \
     deploy/install_hermes.sh
```

The script:

1. Installs Hermes Agent globally via the official installer.
2. Renders the config from [`deploy/templates/hermes-config.yaml`](https://github.com/aarshps/hora-model-host/blob/master/deploy/templates/hermes-config.yaml).
3. Drops `IDENTITY.md` into `~/.hermes/`.
4. Pulls your model via Ollama if missing.
5. (If `MIGRATE_FROM_OPENCLAW=1`) Runs `hermes claw migrate --overwrite`.
6. Starts the messaging gateway.

## Pairing

```text
1. DM your Telegram bot and send /start.
2. Hermes replies with a handshake code.
3. From the VPS:    hermes pair approve telegram <CODE>
4. Bot replies "Paired."
```

## What's enabled by default

The tools/learning flags in [`deploy/templates/hermes-config.yaml`](https://github.com/aarshps/hora-model-host/blob/master/deploy/templates/hermes-config.yaml):

| Section | Setting | Effect |
|---|---|---|
| `tools.enabled` | `bash, read, write, edit, browser, web_search, cron, sessions` | Full agent capability set |
| `memory.fts5_session_search` | `true` | Full-text search across past sessions |
| `memory.user_model` | `true` | Honcho user model — agent learns your preferences |
| `memory.skill_autocreate` | `true` | Agent writes its own skills after complex tasks |
| `learning.nudge_persist_knowledge` | `true` | Periodic self-nudges to write things down |
| `learning.improve_skills_in_use` | `true` | Skills refine themselves while running |

This is the differentiator vs OpenClaw — Hermes is opinionated about
*growing* over time. If you don't want that, set the `learning.*` and
`memory.skill_autocreate` flags to `false`.

## Managing the service

```bash
hermes gateway status
hermes gateway restart
hermes gateway stop
journalctl --user -u hermes-gateway -f -n 100
```

## Switching back to OpenClaw

The two agents bind to different gateway ports and run as separate systemd
units — you can swap freely:

```bash
hermes gateway stop
openclaw gateway start
```

To migrate **back** (Hermes → OpenClaw), there's no official one-shot tool
— but your OpenClaw workspace was never touched by Hermes, so it just
keeps working.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `hermes: command not found` after install | Shell didn't reload | `source ~/.bashrc` or open a new shell |
| Bot silent | Daemon not running | `hermes gateway status` |
| Migration brought duplicates | Old + new skill files | `hermes skill list` then `hermes skill remove <name>` |
| Replies slow | Wrong model for CPU | [Performance Tuning](Performance-Tuning) |
| Web search fails | Firecrawl key missing | `hermes config set tools.web_search.api_key <key>` |

## See also

- [Choosing an Agent](Choosing-an-Agent) — full OpenClaw vs Hermes matrix
- [OpenClaw Telegram Bot](OpenClaw-Telegram-Bot)
- [Performance Tuning](Performance-Tuning)
- [Choosing a Model](Choosing-a-Model)
