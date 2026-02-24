# AgentCore Crash Course

Minimal README to get this project running locally.

Prerequisites

- Python 3.13+
- `uv` (modern Python package manager). Install with `pip install uv` if missing.

Quick setup

```powershell
cd C:\Users\Naz\Documents\AgentCore
pip install uv            # if uv not installed
uv sync                   # create venv and install dependencies from pyproject.toml
uv run python 00_langgraph_agent.py
```

Environment

- Copy or edit the existing `.env` file with required keys (e.g. `GROQ_API_KEY`).

Files to know

- `00_langgraph_agent.py` — example agent entrypoint
- `01_agentcore_runtime.py` — builds FAQ index and agent tools
- `lauki_qna.csv` — FAQ data used to build the vector store
- `.bedrock_agentcore.yaml` — Bedrock AgentCore configuration (sensitive)

Notes

- Don't commit secrets. `.env` and `.bedrock_agentcore.yaml` are ignored by `.gitignore`.
- Use the `uv` commands above to run the project in an isolated environment.

If you want, I can add a short `Makefile` or PowerShell script for common tasks.
