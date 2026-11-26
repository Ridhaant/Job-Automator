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

## Core Architecture & Design Capabilities

- **Multi-Provider LLM Key Pooling & Cooldown Failover:** Load-balances generation requests across OpenAI (`GPT-4o`), Anthropic (`Claude 3.5 Sonnet`), and Groq (`Llama 3`) pools with automatic rate-limit cooldown failover and content-hash prompt caching.
- **Persistent Browser Automation (`Playwright`):** Headless/headed `asyncio` worker flows featuring persistent session contexts, humanized action pacing, dynamic form hydration, and anti-bot backoff controls.
- **Semantic ATS Scoring Engine:** Computes vectorized keyword overlap and role fit scores across 18+ career portal adapters before queueing execution tasks.
- **Resilient Local Persistence (`SQLite3`):** Tracks task state transitions, application receipts, structured JSON execution logs, and SHA-256 hash-deduplicated submission guards.

---

## Intended Setup Pattern

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## License
MIT License · *Note: This repository currently hosts architectural documentation and workflow diagrams (`README.md`, `docs/assets/`, `.gitignore`).*
