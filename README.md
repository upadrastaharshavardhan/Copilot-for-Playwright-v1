# Copilot for Playwright — AI QA Console

 Generate Tests (Requirement → Test)
<img width="1366" height="648" alt="image" src="https://github.com/user-attachments/assets/1b0fe51e-748e-47fa-831b-2b3b8ec244bc" />
 Self-Heal Locator (Broken → Fixed)
<img width="1365" height="647" alt="image" src="https://github.com/user-attachments/assets/eba304fd-1cda-4a99-bf25-1e424c4d986d" />
 Failure RCA (Log → Root Cause)
<img width="1360" height="646" alt="image" src="https://github.com/user-attachments/assets/fb294848-2695-4f3d-a928-9be415625115" />
 Run History (Session Log)
<img width="1362" height="643" alt="image" src="https://github.com/user-attachments/assets/05acb8fa-eb9f-4cc0-b72d-bb1bb36ee284" />



An AI-powered console for Playwright automation testers, built around three
things QA engineers actually lose time on:

| Tab | What it does |
|---|---|
| **Generate Tests** | Paste a plain-English user story → get a Gherkin `.feature` file + a runnable Playwright TypeScript spec. |
| **Self-Heal Locator** | Paste a selector that started failing + a snippet of the current DOM → get ranked, more resilient replacement locators with confidence scores and reasons. |
| **Failure RCA** | Paste a Playwright error/stack trace → get a root-cause category and a concrete fix, instead of manually re-reading logs. |
| **Run History** | Everything generated/healed/diagnosed this session, with quick stats. |

It runs in two modes, automatically:

- **Smart Template mode** (default, zero setup) — a deterministic rules engine
  produces real, usable output with no API key and no cost. This is what runs
  out of the box, so the demo never depends on internet access or a paid key.
- **Live AI mode** — drop an `ANTHROPIC_API_KEY` into `backend/.env` and every
  endpoint automatically calls Claude instead, with template mode as the
  fallback if the call ever fails. No code changes needed to switch.

The status badge in the top-right of the UI always shows which mode is active.

## Why this project (for the interview)

This maps directly onto the AI-agent work on the resume — the Doc-to-Test-Case
agent, the natural-language-to-query agent, and RCA-from-logs — but as a single,
demoable, full-stack artifact instead of an internal Copilot Studio flow:
same pattern (LLM + guardrails + structured output), applied to Playwright
specifically. It's also a good hook for "how would you make this production-grade,"
since the honest next steps (real Playwright execution in a sandboxed runner,
persistent DB instead of a JSON file, auth, streaming responses) are easy to
talk through live.

## Tech stack

- **Frontend:** React 18 + TypeScript + Vite (no CSS framework — hand-built
  design system, see `frontend/src/styles`)
- **Backend:** Node.js + Express (ESM)
- **AI:** Anthropic Messages API (optional — template mode needs nothing)
- **Storage:** flat JSON file for run history (intentionally simple; swap for
  SQLite/Postgres for production)

## Run it (2 terminals)

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env       # optional — only needed for Live AI mode
npm start
```

Runs on **http://localhost:4000**. Console will print which mode it's in.

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs on **http://localhost:5173** and proxies `/api/*` to the backend.
Open that URL in your browser.

That's it — no database, no Docker, no external services required for the
default demo path.

### Optional: enable Live AI mode

```bash
# in backend/.env
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-4-5
```

Restart the backend. The status badge switches to `LIVE · Claude API`.

## Project structure

```
ai-playwright-copilot/
├── backend/
│   ├── server.js              # Express app + routes
│   ├── routes/                # generate / heal / analyze endpoints
│   ├── services/
│   │   ├── aiService.js       # Claude calls + Smart Template fallback logic
│   │   └── historyStore.js    # flat-file run history
│   └── data/history.json
└── frontend/
    └── src/
        ├── App.tsx             # tab shell
        ├── api.ts              # typed fetch client
        ├── components/         # GeneratePanel, HealPanel, AnalyzePanel, HistoryPanel, Sidebar
        └── styles/              # design tokens + layout CSS
```

## Talking points for the panel

- **Why template mode exists at all:** shows you design for reliability and
  cost, not just "call the LLM for everything" — the app degrades gracefully
  instead of breaking when a key is missing or a call fails.
- **Self-heal ranking logic:** locator preference order (testId → aria-label →
  role+name → placeholder → name → id → text) mirrors Playwright's own
  best-practice locator hierarchy — worth explaining why IDs/CSS classes rank
  lowest (most likely to have caused the original break).
- **RCA categorization:** pattern-matches common Playwright failure classes
  (timing, environment, assertion mismatch, strict-mode violations) — a real
  version would ingest historical flake data to tune categories further.
- **Natural extension points:** wire `Generate Tests` output straight into a
  CI job that actually executes the spec in a Playwright container and feeds
  failures back into the RCA tab — closing the loop end-to-end.
