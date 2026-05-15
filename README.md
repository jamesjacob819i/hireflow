# HireFlow 🚀 — Autonomous Multi-Agent Recruiting Pipeline

> **Zero-babysitting recruiting.** Paste a job description → 5 specialized AI agents find candidates, screen them, send personalised outreach, and schedule interviews — all without human intervention.

---

## Architecture

```
POST /webhook/new-job
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR                          │
│        State machine · MongoDB persistence · Retry       │
└───┬──────────┬──────────┬──────────┬─────────────────────┘
    │          │          │          │
  INTAKE    RESEARCH   SCREENER   OUTREACH   SCHEDULER
  Agent      Agent      Agent      Agent      Agent
    │          │          │          │         (webhook)
  Parse JD  Fan-out    Score &    Draft &    Book slot +
            parallel   decide     send       briefing doc
            searches   (Claude)   (Resend)
```

### Agents

| Agent | Role | Tools |
|-------|------|-------|
| **Intake** | Parse JD → structured requirements | Claude Sonnet |
| **Research** | Source candidates (DB + web + GitHub) | Tavily, GitHub API, SQLite |
| **Screener** | Score on 3 dimensions, decide advance/reject/need_more_info | Claude Sonnet |
| **Outreach** | Draft personalised email + send | Claude Sonnet, Resend |
| **Scheduler** | Webhook-triggered: book interview, generate briefing doc | Claude Sonnet, Resend |

### Key Features

- ✅ **Fully autonomous** — zero human intervention after trigger
- ✅ **Async fan-out** — Research fires 3+ parallel searches simultaneously  
- ✅ **Research loop-back** — Screener can signal "need_more_info" → Research re-runs (max 2 iterations)
- ✅ **Crash-safe** — Every state change persisted to MongoDB, stuck runs recovered on startup
- ✅ **Retry logic** — Exponential backoff (3 attempts) on every agent stage
- ✅ **Real side-effects** — Actual emails sent via Resend, real GitHub API calls, real web search
- ✅ **Webhook-driven** — Scheduler activates only when a candidate replies positively
- ✅ **Live SSE log streaming** — Frontend watches the agent trace in real time

---

## Quickstart

### Prerequisites
- Python 3.12+ (or 3.14 with `--pre` pydantic)
- Node.js 18+
- MongoDB running locally (`mongod`)
- API keys (see `.env.example`)

### 1. Clone & configure
```bash
git clone <repo> && cd hireflow
cp .env.example .env
# Fill in your API keys in .env
```

### 2. Backend
```bash
python3 -m venv venv
source venv/bin/activate

# Python 3.14 users need --pre for pydantic:
pip install --pre pydantic pydantic-settings pydantic-core

pip install -r requirements.txt
python main.py
# → http://localhost:8000
```

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
# → http://localhost:5173
```

### 4. Fire a pipeline
```bash
# Option A: via the dashboard (recommended)
open http://localhost:5173  → click "New Run" → paste JD → Start

# Option B: via curl
curl -X POST http://localhost:8000/webhook/new-job \
  -H "Content-Type: application/json" \
  -d '{"job_description": "Senior ML Engineer, Python, TensorFlow, 5+ years, Remote OK"}'
# Returns: {"run_id": "<uuid>", "status": "started"}
```

### 5. Simulate candidate reply (Scheduler trigger)
```bash
curl -X POST http://localhost:8000/webhook/email-reply \
  -H "Content-Type: application/json" \
  -d '{"run_id": "<run_id>", "candidate_id": "<candidate_id>", "sentiment": "positive"}'
```

---

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/webhook/new-job` | POST | Trigger new pipeline |
| `/webhook/email-reply` | POST | Simulate/receive candidate reply → activates Scheduler |
| `/runs` | GET | List all runs |
| `/runs/{id}` | GET | Full run detail |
| `/runs/{id}/trace` | GET | Trace events only |
| `/runs/{id}/stream` | GET | SSE real-time trace stream |
| `/health` | GET | Health check |

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | ✅ | Claude Sonnet for agent reasoning |
| `TAVILY_API_KEY` | Optional | Web search (falls back to mock) |
| `RESEND_API_KEY` | Optional | Email sending (falls back to mock log) |
| `RESEND_FROM_EMAIL` | Optional | Sender email address |
| `MONGODB_URI` | Optional | Default: `mongodb://localhost:27017` |
| `MONGODB_DB` | Optional | Default: `hireflow` |

---

## Graceful Degradation

All external API calls fall back gracefully:
- **No Tavily key** → mock search results (pipeline still works)
- **No Resend key** → emails logged but not sent (pipeline still works)
- **MongoDB down** → startup error (required for state persistence)
- **Anthropic key missing** → agents will fail (required for reasoning)

---

## Project Structure

```
hireflow/
├── agents/
│   ├── intake.py        # JD parsing agent
│   ├── researcher.py    # Candidate sourcing agent (async fan-out)
│   ├── screener.py      # Evaluation & scoring agent
│   ├── outreach.py      # Email drafting & sending agent
│   └── scheduler.py     # Interview booking agent (webhook-triggered)
├── orchestrator/
│   ├── graph.py         # Central state machine + retry + recovery
│   ├── state.py         # Pydantic state models (PipelineRun)
│   └── database.py      # MongoDB async client
├── tools/
│   ├── web_search.py    # Tavily API wrapper
│   ├── github_tool.py   # GitHub public API
│   ├── email_tool.py    # Resend API wrapper
│   └── candidate_db.py  # SQLite candidate database (auto-seeded)
├── webhooks/
│   └── server.py        # FastAPI: triggers + REST API + SSE
├── frontend/            # React dashboard (Vite)
├── data/                # SQLite DB (auto-created)
├── config.py            # Settings via pydantic-settings
├── main.py              # Entrypoint
└── requirements.txt
```
