# Performance Tuning

The defaults that ship with Ollama assume you're running many models for
mixed workloads. For this harness — one VPS, one primary model, an agent on
top — those defaults leave a lot on the table. This page documents the
recipe we apply via [`deploy/tune_ollama.sh`](https://github.com/aarshps/hora-model-host/blob/master/deploy/tune_ollama.sh).

## TL;DR

If "Con Taboclo" feels slow on Telegram, the bottleneck is almost always
**model size on a CPU-only box**. The current 35B-class models are
memory-bandwidth bound and physically can't go faster on this hardware.

Switching from `qwen3.6:35b` (1.19 t/s) to a well-quantized 3–7B model
(`qwen2.5:7b-instruct`, `phi-4-mini`, `llama3.2:3b`) typically buys a
**4–8× speedup** with no other changes.

---

## Step 1 — Pick a fast model

See [Choosing a Model](Choosing-a-Model) for the decision matrix. Quick
defaults for a 12-core EPYC, 48 GB RAM, no GPU:

| Use case | Model | Expected t/s | Notes |
|---|---|---|---|
| Snappy Telegram chat | `phi-4-mini` (3.8B Q4) | 6–10 | Great instruction following, very fast |
| Balanced agent | `qwen2.5:7b-instruct` Q4 | 4–7 | Best tool-calling 7B in 2026 |
| Heavy reasoning | `qwen3.5:14b` Q4 | 2–4 | Use for complex tasks only |
| Avoid on CPU | `qwen3.6:35b`, `gemma4:31b` | 0.5–1.2 | Will feel sluggish |

Pull whichever you pick:

```bash
ollama pull qwen2.5:7b-instruct
```

---

## Step 2 — Tune Ollama

Run the tuning script on the VPS:

```bash
sudo deploy/tune_ollama.sh            # dry run, prints plan
sudo deploy/tune_ollama.sh --apply    # write + restart
```

This writes `/etc/systemd/system/ollama.service.d/override.conf` with:

| Variable | Value | Why |
|---|---|---|
| `OLLAMA_KEEP_ALIVE` | `-1` | Primary model stays in RAM forever — no cold starts |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | Can't accidentally OOM by loading a second model |
| `OLLAMA_NUM_PARALLEL` | `1` | Single-user agent — no contention |
| `OLLAMA_CONTEXT_LENGTH` | `8192` | Plenty for Telegram messages + tool turns |
| `OLLAMA_NUM_THREAD` | `nproc` | Use every physical core |
| `OLLAMA_KV_CACHE_TYPE` | `q4_0` | Compresses KV cache — frees RAM, often faster on CPU |
| `OLLAMA_FLASH_ATTENTION` | `1` | Reduced-memory attention path |

### When to deviate

- **Multi-model serving**: pass `--max-loaded 2 --keep-alive 5m` instead, and
  make sure your model sizes fit `2 × model_RAM + 4 GB`.
- **Long-context use** (RAG, large docs): bump `--context 16384` or higher,
  but watch RAM — context grows linearly.
- **Multiple concurrent users**: bump `--num-parallel 2` and increase RAM
  headroom.

To revert:

```bash
sudo deploy/tune_ollama.sh --revert --apply
```

---

## Step 3 — Verify

Use the included benchmark harness to measure before/after:

```bash
python deploy/benchmark_model.py --model qwen2.5:7b-instruct
# … writes performance_report.md
```

Or sweep every loaded model:

```bash
python deploy/benchmark_model.py --all
```

The script reports time-to-first-token, total time, and tokens/sec across
short/medium/long prompts so you can compare apples to apples.

---

## Where the time actually goes

On CPU, token generation is **memory-bandwidth bound** for any modern
quantized model. A simple mental model:

```
t/s ≈ (RAM bandwidth in GB/s) / (model size in GB)
```

A Contabo EPYC tops out around 30 GB/s sustained. So:

| Model size on disk | Theoretical ceiling on this CPU |
|---|---|
| 2 GB (Gemma2:2b)  | ~15 t/s |
| 4 GB (Phi-4-mini Q4) | ~7 t/s |
| 9 GB (Qwen2.5:7b Q4) | ~3 t/s |
| 23 GB (Qwen3.6:35b) | ~1.3 t/s |
| 27 GB (Gemma4:31b) | ~1.1 t/s |

These match the measured numbers within ~20%. No software trick can move
this ceiling — the only structural fix is **smaller weights** or
**different hardware** (GPU, Apple Silicon unified memory).

---

## Gateway-layer optimizations (already in place)

- Async streaming proxy — chunks flow client-side as fast as Ollama emits them.
- Connection reuse via a single `httpx.AsyncClient`.
- Header stripping to avoid double-encoding.
- `<1 ms` overhead per request.

The gateway is **not** the bottleneck. If you suspect it, run
`python deploy/benchmark_model.py --base http://localhost:11434/v1`
(skip the gateway, hit Ollama directly) and compare — the delta is
the gateway overhead.

---

## See also

- [Choosing a Model](Choosing-a-Model)
- [Choosing an Agent](Choosing-an-Agent)
- [OpenClaw Telegram Bot](OpenClaw-Telegram-Bot)
- [Hermes Agent Telegram Bot](Hermes-Agent-Telegram-Bot)
