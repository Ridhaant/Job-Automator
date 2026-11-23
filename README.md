# Job-Automator & Workflow Execution Engine

Autonomous multi-provider AI task execution and workflow engine with Playwright automation, multi-LLM key pooling, and dynamic ATS semantic matching.

## Key Capabilities
- **Multi-Provider LLM Key Pooling:** Dynamic load balancing across OpenAI (GPT-4o), Anthropic (Claude 3.5 Sonnet), and Groq (Llama 3) with automatic cooldown failover and prompt caching.
- **Intelligent Workflow Automation:** Playwright-based browser execution with humanized action timing, session persistence, dynamic form filling, and anti-bot mitigation.
- **Semantic ATS & Listing Scoring:** Vectorized keyword matching and semantic relevance scoring across 18+ career board connectors.
- **Resilient Local Persistence:** SQLite state storage tracking task lifecycle, application status, and hash-deduplicated submissions.

## Architecture
- **Engine Core:** Python, syncio, Playwright, SQLite3
- **Model Orchestration:** Anthropic SDK, OpenAI SDK, Groq SDK, Content-Hash Caching
- **Process Supervisor:** Fault-tolerant loop runner with automatic retry and structured JSON logging

## Setup & Usage
`ash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
`

## License
MIT License
