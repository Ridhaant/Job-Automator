<p align="center">
  <img src="docs/assets/job-automator-3d-hero.svg" alt="Job-Automator 3D Isometric Multi-Provider AI Workflow Hero" width="100%" />
</p>

<h1 align="center">Job-Automator &amp; Multi-Provider Workflow Engine</h1>

<p align="center">
  <strong>Architecture showcase for an autonomous asynchronous task execution engine combining Playwright browser automation, multi-LLM API key pooling, semantic ATS relevance scoring, and SQLite hash-deduplicated state tracking.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Runtime-Python%20asyncio%20%2B%20Playwright-7c3aed?style=for-the-badge&logo=python&logoColor=white" alt="Python asyncio and Playwright" />
  <img src="https://img.shields.io/badge/LLM%20Routing-OpenAI%20%7C%20Anthropic%20%7C%20Groq-0284c7?style=for-the-badge" alt="Multi-Provider LLM Pooling" />
  <img src="https://img.shields.io/badge/State-SQLite3%20Hash%20Dedup-059669?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite3 State" />
</p>

---

## 3D Autonomous Orchestration Pipeline

<p align="center">
  <img src="docs/assets/agent-orchestration-3d.svg" alt="Job-Automator 3D Isometric Pipeline Diagram" width="100%" />
</p>

---

## Core Architecture &amp; Intended Design Capabilities

- **Multi-Provider LLM Key Pooling &amp; Cooldown Failover:** Designed to load-balance generation requests across OpenAI, Anthropic, and Groq pools with automatic rate-limit cooldown failover and content-hash prompt caching.
- **Persistent Browser Automation (`Playwright`):** Blueprinted for headless/headed `asyncio` worker flows featuring persistent session contexts, paced actions, dynamic form hydration, and backoff controls.
- **Semantic ATS Scoring Pipeline:** Blueprint for vectorized keyword overlap and role-fit scoring across career portal adapters prior to queuing tasks.
- **Resilient Local Persistence (`SQLite3`):** Designed for task state transitions, receipt logs, and SHA-256 hash-deduplicated submission guards.

## Architecture Patterns &amp; Intended Skill Domain

- **Asynchronous Orchestration Patterns:** Structured `asyncio` worker pools, exponential retry backoff, and provider-agnostic LLM routing abstractions.
- **Idempotency &amp; Deduplication Modeling:** Hash-keyed state transitions in SQLite3 to prevent duplicate external submissions on network retry.
- **Honest Scope Note:** This repository intentionally contains **only architectural documentation, system design diagrams (`docs/assets/`), `.gitignore`, and intended setup instructions** (`README.md`) — runnable application source code is not yet published here.

## Planned Project Structure &amp; Setup Pattern

```bash
# Blueprint environment workflow (source files not yet committed in this repo)
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## License
MIT License — Architectural Design Showcase by [Ridhaant Ajoy Thackur](https://github.com/Ridhaant).
