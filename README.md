# Synapticity Framework (v3.3)

Synapticity is a tool that builds software projects automatically. Instead of just writing snippets, it uses a team of AI agents to handle the whole job — from planning and coding to testing and launching.

It can run entirely on your own computer using **Ollama**, or connect to cloud models like **Gemini** and **Claude**.

---

## Recent Updates (v3.3.0 — latest)

Version 3.3.0 adds structural improvements to make the system more stable, faster, and easier to use. Key additions:

- **AI-Enhanced Estimation:** `python main.py estimate` now runs a second pass through the LLM after the heuristic PERT breakdown. The AI adjusts task hours and identifies missed tasks using the actual document text. Falls back silently if no model is available.
- **Idle Learning Mode:** `python main.py idle-learn` monitors the machine for inactivity (CPU < 15%, no keyboard/mouse for 10 min) and automatically re-runs failed missions in the background. Each successful replay triggers automatic lesson extraction.
- **Full Async Hardening:** All blocking I/O offloaded to `asyncio.to_thread`. Heartbeat monitors use `asyncio.create_task`. Subprocess execution uses `asyncio.create_subprocess_exec` with timeout.
- **Gemini Agentic Intelligence (Phase 31):** Function calling, code execution via Google’s server-side sandbox, MCP server, and parallel tool dispatch with `asyncio.gather`.
- **Production Synapse Layer (Phase 30):** SaaS organs — Supabase (pgvector memory), Sentry, PostHog, Resend, Twilio — all with async HTTP and graceful degradation.
- **Smart Model Routing:** Internal router picks the best AI model based on settings and reliability history. Auto-promotes fallback when primary drops below 40% success rate.
- **Skill Hot-Reload & External Skills:** 35 local skills + 20 external (addyosmani/agent-skills). Keyword-matched injection from RAM cache with file-watcher hot-reload.

---

## How it Works

### 1. Constant Testing
The system won't finish a project until it passes every test. If there's a bug or a security hole, the AI tries to fix it automatically in a loop.

### 2. Expert Playbooks
The agents use "Skills" — specific sets of rules for things like FastAPI, React, or security. This helps them follow best practices without you having to explain them every time.

### 3. Live Research (Roadmap)
In the upcoming v3.4 release, the system will use **Firecrawl** to look up documentation on the web. This will help the AI learn about new libraries released after its training was finished.

### 4. Fast Local Running
Synapticity can run local models (like Qwen 2.5 Coder) at high speed. It keeps models loaded in memory so they respond instantly for free.

---

## Custom directives

Take granular control of your team by injecting role-specific instructions directly into the objective.

- **Precision Steering**: Use tags like `[SWE: use FastAPI]` or `[QA: focus on performance]` to override default behaviors.
- **Global Persistence**: Instructions are stored in the mission state and prioritized during every healing and verification cycle.
- **Daily Logs**: The system automatically archives session logs into `logs/YYYY-MM-DD/`, ensuring you can audit any specific day's work.
- **Approval Gates**: The `MissionEngine` pauses execution after the planning phase, requiring a manual `y/n` confirmation before the `SWE` agent begins implementation.
- **Supported Roles**: `[PM: ...]`, `[SWE: ...]`, `[QA: ...]`, `[SEC: ...]`, `[DOC: ...]`.

---

## Getting started

You need Python. Install Ollama as well if you plan to use a local model.

1. Create a virtual environment and install the project dependencies:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

   On macOS or Linux, activate it with `source .venv/bin/activate`.

2. Copy `.env.example` to `.env` and configure the model provider you want to use. In PowerShell, run `Copy-Item .env.example .env`; on macOS or Linux, run `cp .env.example .env`.

3. If you use Ollama, start it and make sure the configured model is available. The default model is `qwen2.5-coder:7b`.

4. Check the configuration:

   ```sh
   python main.py doctor
   ```

5. Start a project mission:

   ```sh
   python main.py launch sample-project "Build a simple task tracker"
   ```

The Windows `sync.bat` file is a shortcut for `python main.py`.

## Tests

Install pytest if needed, then run:

```sh
python -m pip install pytest
python -m pytest tests/ -q
```

In this checkout, the full test run currently stops while collecting `tests/test_runtime.py` because it imports the missing module `synaptic.core.runtime`. The configuration tests can be run separately with `python -m pytest tests/test_config.py -q`.

---

## Command Reference

| Command          | Usage Example                                              | Description                                                            |
| :--------------- | :--------------------------------------------------------- | :--------------------------------------------------------------------- |
| **launch**       | `python main.py launch auth-svc "Build a JWT API"`       | Start a new 4-phase development mission.                               |
| **resume**       | `python main.py resume auth-svc`                         | Continue a paused mission from the last checkpoint.                    |
| **update**       | `python main.py update auth-svc "Add OAuth2 support"`   | Pivot an existing mission and re-plan specifications.                  |
| **agent**        | `python main.py agent auth-svc swe "Refactor utils.py"` | Dispatch a specialist for a manual task.                               |
| **review**       | `python main.py review bug-fix "security audit" C:/my-project` | Run a 3-agent audit and patch loop on an external project.        |
| **learn**        | `python main.py learn auth-svc`                          | Synthesize lessons from a mission to update the shared knowledge base. |
| **estimate**     | `python main.py estimate docs/requirements.pdf`          | PERT estimation from a PDF/DOCX/TXT document (AI-enhanced).            |
| **idle-learn**   | `python main.py idle-learn`                              | Monitor for machine idle and auto-replay failed missions.              |
| **deploy**       | `python main.py deploy auth-svc`                         | Create a GitHub repository and push the verified project.              |
| **stats**        | `python main.py stats`                                   | View agent reliability, token usage, and engine performance metrics.   |
| **doctor**       | `python main.py doctor`                                  | Run system health checks and auto-heal (Ollama start, model pull).     |
| **tool**         | `python main.py tool <tool_name> [args]`                 | Invoke a registered Gemini function-calling tool directly.             |

## Troubleshooting

- **Model is slow:** Make sure the AI model fits in your GPU memory (VRAM). If it uses regular RAM, it will be much slower.
- **API errors:** Run `python main.py doctor` to check your keys and internet connection.
- **Permission denied:** On Windows, try running your terminal as Administrator.
- **Ollama not found:** Make sure Ollama is running before starting a mission.

---

## Shared Intelligence & Documentation

For a deep-dive into the framework's internal mechanics, refer to:

* **[Complete Technical Guide](technical_documents/COMPLETE_GUIDE.md)**: AI fundamentals + every class and method explained.
* **[Architecture Map](technical_documents/architecture_map.md)**: System component diagrams and data flow.
* **[White Paper](technical_documents/WHITE_PAPER.md)**: Conceptual philosophy and agentic data flow.
* **[Free Setup Guide](technical_documents/FREE_SETUP.md)**: Hardware tuning and local-first strategies.
* **[Project Roadmap](TODO.md)**: Development phases and upcoming features (live source of truth).
