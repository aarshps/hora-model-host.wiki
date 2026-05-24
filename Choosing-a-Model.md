# Choosing a Model

This harness is model-agnostic. Set `MODEL_ID` in `.env` to any Ollama tag
and the gateway will serve it. Pick based on your **VPS RAM**, **CPU core
count**, and the **task** you want the agent to do well.

## Decision matrix (CPU-only VPS)

| You have… | You want… | Pick | Expected t/s |
|---|---|---|---|
| 8 GB RAM, 4 cores | Snappy chitchat | `gemma2:2b` | 8–12 |
| 16 GB RAM, 8 cores | Snappy agent + tool calls | `phi-4-mini` | 6–10 |
| 16 GB RAM, 8 cores | Best small-model coding | `qwen2.5-coder:7b` | 4–6 |
| 48 GB RAM, 12 cores **(this VPS)** | General-purpose agent | `qwen2.5:7b-instruct` | 4–7 |
| 48 GB RAM, 12 cores | Strongest reasoning, accept slowness | `qwen3.5:14b` | 2–4 |
| 64+ GB RAM, 16+ cores | Frontier-ish open model | `qwen3.6:35b` (MoE) | 1–2 |
| Any with a GPU | Anything | Largest your VRAM fits | 30–100+ |

## What "good enough for an agent" means

Telegram users feel **anything below ~3 t/s as laggy** — by the time the
first sentence appears, they've already context-switched. Anything above
**~8 t/s feels real-time** even on a phone.

For agent loops (think → tool → think), every step is a separate
generation. A 5-step task at 1 t/s takes minutes; the same task at 7 t/s
takes seconds. The compounding is brutal — small-model speedups feel
much bigger than the raw t/s ratio would suggest.

## Capability tradeoffs

| Model | MMLU | HumanEval | Tool calling | Notes |
|---|---|---|---|---|
| `gemma2:2b` | ~52 | ~25 | Weak | Fine for casual chat |
| `phi-4-mini` | ~70 | ~70 | Strong | Best speed/quality ratio |
| `qwen2.5:7b-instruct` | ~74 | ~70 | Excellent | Top pick for agentic Telegram |
| `qwen2.5-coder:7b` | ~70 | ~85 | Strong | Coding specialist |
| `gemma2:9b` | ~71 | ~40 | Good | Solid Google alternative |
| `llama3.1:8b` | ~73 | ~72 | Excellent | Strong all-rounder |
| `qwen3.5:14b` | ~78 | ~76 | Excellent | Reasoning step up, accept speed cost |
| `qwen3.6:35b` (MoE) | ~80 | ~80 | Excellent | Heavy but capable |

## How to switch

```bash
# On the VPS:
ollama pull qwen2.5:7b-instruct

# In /opt/hora-model-host/.env:
MODEL_ID=qwen2.5:7b-instruct

# Restart gateway:
systemctl restart gateway

# If you're using OpenClaw or Hermes, also update their config:
#   ~/.openclaw/openclaw.json  → "agent.model": "ollama/qwen2.5:7b-instruct"
#   ~/.hermes/config.yaml      → model.default: qwen2.5:7b-instruct
# Then restart that agent's gateway.
```

## How to benchmark before committing

```bash
ollama pull <candidate>
python deploy/benchmark_model.py --model <candidate>
```

See [Performance Tuning](Performance-Tuning) for the full recipe.
