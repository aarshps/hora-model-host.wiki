# Welcome to the Hora Model Host Wiki

This wiki contains comprehensive documentation for the **Hora Model Host**, a secure public API gateway for hosting large language models (LLMs) on a remote VPS.

## Setup Overview

The system is deployed on a Contabo VPS (`185.194.218.92`) and consists of:
1. **Ollama**: An efficient, native runner hosting the optimized **Gemma 4 4B** parameter model (`gemma4:e4b`) to provide high-performance CPU inference (~15-20 tokens per second).
2. **FastAPI Gateway**: A secure reverse proxy acting as a gatekeeper. It listens publicly on port `8000` and validates all incoming requests against a secret API key via standard `Authorization: Bearer <API_KEY>` headers.
3. **Systemd Service**: Keeps the FastAPI Gateway daemonized, automatically restarting it on failure or system reboot.

---

## Documentation Sections

Explore the following sections to understand the layout, usage, and operations:

* **[Architecture](Architecture.md)**: A detailed look at the request lifecycle, network flow, and service boundaries.
* **[API Reference](API-Reference.md)**: Functional examples using `curl`, Python (httpx), and standard OpenAI SDK integration (both streaming and non-streaming).
* **[Deployment & Operations Guide](Deployment-Guide.md)**: Steps on how to log in, monitor the service, pull new models, restart the gateway, and rotate the API Key.

---

## Service Endpoints

* **Public Gateway URL**: `http://185.194.218.92:8000`
* **Health Check (Public)**: `GET http://185.194.218.92:8000/health`
* **Chat Completions (Secure)**: `POST http://185.194.218.92:8000/v1/chat/completions` (OpenAI Compatible)
