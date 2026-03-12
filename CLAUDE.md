# BDO Helper — Claude Code Guide

## What This Is
A Black Desert Online in-session assistant with a sleek glassmorphism web UI. It gives live silver/market strategy advice by calling the Anthropic API (claude-opus-4-6) with server-side web search and web fetch tools pointed at BDO data sources (arsha.io, bdolytics, garmoth, grumpygreen.cricket, blackdesertfoundry.com).

## Stack
- **Backend**: Python, FastAPI, SSE streaming
- **AI**: Anthropic SDK (`anthropic`), `claude-opus-4-6`, adaptive thinking, `web_search_20260209` + `web_fetch_20260209` server-side tools
- **Frontend**: Vanilla HTML/CSS/JS (single file), glassmorphism design, marked.js for markdown, SSE for streaming

## Project Structure
```
BDO-Helper/
├── app.py              # FastAPI app — all backend logic lives here
├── requirements.txt
├── .env.example        # copy to .env and add ANTHROPIC_API_KEY
├── static/
│   └── index.html      # entire UI (CSS + JS inline, no build step)
└── CLAUDE.md
```

## Running Locally
```bash
pip install -r requirements.txt
cp .env.example .env    # then fill in ANTHROPIC_API_KEY
python app.py           # serves on http://localhost:8000
```
Hot-reload during development:
```bash
uvicorn app:app --reload --port 8000
```

## Key Files to Know

### `app.py`
- `SYSTEM_PROMPT` — the full BDO strategist persona and tax/enhancement math rules. Edit here to change assistant behavior.
- `/api/chat` — POST endpoint that accepts `{messages: [{role, content}]}` and streams SSE events.
- SSE event types: `text`, `tool_start`, `tool_update`, `tool_end`, `done`, `error`.
- `pause_turn` loop handles server-side tool chains that exceed Anthropic's 10-iteration limit (up to 5 continuations).

### `static/index.html`
- All CSS uses custom properties defined in `:root` — change colors/blur there.
- `conversationHistory` array holds the full multi-turn context sent to the backend each request.
- `sendMessage()` opens an SSE reader and dispatches on event type.
- `newSession()` resets history and restores the welcome screen.

## Environment Variables
| Variable | Required | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | Must have access to claude-opus-4-6 and server-side tools |

## Design Conventions
- **No build step** — the UI is a single static HTML file. Keep it that way unless the complexity genuinely demands a framework.
- **No new files unless necessary** — backend logic stays in `app.py`, UI stays in `static/index.html`.
- **SSE event schema** — any new backend event types need a matching `case` in the frontend `switch` block.
- **Gold = user, blue = AI** — the color language in the UI; maintain this if adding new bubble types.
- **Tool indicators are transient** — they appear on `tool_start` and disappear on `tool_end` or when text begins. Don't persist them in `conversationHistory`.

## Branch
Active development branch: `claude/modern-assistant-ui-dRvz8`
