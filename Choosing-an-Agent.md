# Choosing an Agent: OpenClaw vs Hermes Agent

Hora Model Host is just the **model-serving layer**. On top of it you run an
**agent** that talks to users over messaging platforms (Telegram, Discord,
WhatsApp…). The two leading open-source options in 2026 are:

- [**OpenClaw**](https://openclaw.ai) — by Peter Steinberger, MIT, 15K+ stars.
  The first widely-used self-hosted personal AI agent. Renamed from Clawdbot
  in Jan 2026.
- [**Hermes Agent**](https://hermes-agent.org) — by Nous Research, MIT, released
  Feb 2026. Currently the fastest-growing open-source agent framework, with a
  built-in self-improving skills loop.

This page is the side-by-side so you can pick one (or run both — they don't
conflict).

## Decision matrix

| Criterion | OpenClaw | Hermes Agent |
|---|---|---|
| **License** | MIT | MIT |
| **Maturity** | Released Nov 2025, stable | Released Feb 2026, rapidly evolving |
| **Channels** | Telegram, Discord, Slack, WhatsApp, Signal, iMessage, Matrix, IRC, Teams, +10 more | Telegram, Discord, Slack, WhatsApp, Signal, Email, CLI |
| **Local LLM support** | Generic `<provider>/<model>` format — Ollama works but undocumented | First-class Ollama support documented as "custom OpenAI-compatible endpoint" |
| **Built-in tools** | bash, process, read/write/edit, browser, canvas, sessions, cron, discord/slack actions | 40+ tools incl. bash, files, web search (Firecrawl), image gen (FAL), TTS (OpenAI), cloud browser |
| **Persistent memory** | Session/skills under `~/.openclaw/workspace/` | FTS5 session search + Honcho user modeling + autonomous skill creation |
| **Learning loop** | Skills are static files you write | Agent **creates skills from experience** and improves them during use |
| **Sandbox / least-privilege** | Per-session sandbox modes (`main`, `non-main`) | Tool-level enable/disable |
| **Migration helper** | — | `hermes claw migrate` imports OpenClaw persona/memories/skills/keys |
| **Pairing model** | DM `/start` → Pairing Code → `openclaw pairing approve telegram <CODE>` | DM `/start` → handshake → `hermes pair approve telegram <CODE>` |
| **Systemd integration** | User-service via `openclaw onboard --install-daemon` | User-service via `hermes gateway start` (installer handles it) |
| **Community traction (May 2026)** | 15K+ GitHub stars, 200+ contributors | #1 on OpenRouter productivity/coding/personal/CLI agents, ~224B daily tokens |

## When to pick which

**Stick with OpenClaw if:**
- You've already paired and it works — Hermes's edge isn't worth the swap for casual use.
- You need a channel Hermes doesn't support (iMessage, Matrix, Teams, etc.).
- You want the most-battle-tested option.

**Switch to Hermes if:**
- You want the **self-improving** behavior — the agent that learns from past sessions and writes its own skills.
- You want first-class Ollama docs and a smoother local-LLM story.
- You're starting fresh in 2026 and want what most new users are picking.
- You want to consolidate around the Nous ecosystem (their portal, their tool gateway).

**Run both if:**
- You want to A/B them for your own workload before committing.
- They listen on different gateway ports — no conflict.

## One-shot install from this harness

```bash
# OpenClaw:
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=<token> \
     deploy/install_openclaw.sh

# Hermes Agent (fresh):
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=<token> \
     deploy/install_hermes.sh

# Hermes Agent (migrate from existing OpenClaw):
sudo MODEL_ID=qwen2.5:7b-instruct \
     TELEGRAM_BOT_TOKEN=<token> \
     MIGRATE_FROM_OPENCLAW=1 \
     deploy/install_hermes.sh
```

Both scripts ship reusable config templates under `deploy/templates/`. They
materialize per-deployment values (`MODEL_ID`, `TELEGRAM_BOT_TOKEN`) via
`envsubst` so the same repo is reusable across boxes.

## See also

- [OpenClaw Telegram Bot](OpenClaw-Telegram-Bot) — full setup runbook
- [Hermes Agent Telegram Bot](Hermes-Agent-Telegram-Bot) — full setup runbook
- [Performance Tuning](Performance-Tuning)
- [Choosing a Model](Choosing-a-Model)
