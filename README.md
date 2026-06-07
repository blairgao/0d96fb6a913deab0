# Neon

AI co-pilot for the NEON station authentication sequence. Built on [LangGraph](https://github.com/langchain-ai/langgraph) and Claude.

## Installation

```bash
uv venv
uv pip install -e .
```

Then copy `.env.example` to `.env` and fill in your API key and vessel code:

```bash
cp .env.example .env
```

## Usage

```bash
neon chat              # start an interactive chat session
neon challenge         # execute the NEON authentication sequence autonomously
neon heartbeat         # run one heartbeat check right now
neon start             # start the background heartbeat daemon (every 30 min)
neon stop              # stop the daemon
neon status            # show daemon status
neon logs -f           # follow the daemon log
```

## Environment variables

| Variable | Purpose | Default |
|---|---|---|
| `NEON_CODE` | Vessel authorization code | required |
| `ANTHROPIC_API_KEY` | Anthropic API key | required |
| `NEON_MODEL` | LLM model | `claude-haiku-4-5-20251001` |
| `NEON_MAX_TOKENS` | Max tokens | `8192` |
| `NEON_WS_URL` | NEON WebSocket URL | `wss://neonhealth.software/agent-puzzle/challenge` |

## Workspace files

Neon reads these markdown files at startup to establish identity and mission context:

| File | Purpose |
|---|---|
| `IDENTITY.md` | Co-pilot name, role, vessel authorization |
| `MISSION.md` | NEON station authentication protocol |
| `CREW.md` | Crew manifest — vessel identity and crew details |

## Project structure

```
src/agent/neon/
  config.py    — settings and paths
  prompts.py   — builds system prompt from workspace files
  memory.py    — memory read/write helpers
  tools.py     — available tools (calculate, wikipedia_summary, neon_connect, neon_send)
  agent.py     — creates the LangGraph agent
  daemon.py    — background heartbeat daemon (start/stop/status)
  cli.py       — Click CLI entry point
  workspace/   — IDENTITY.md, MISSION.md, CREW.md
```
