# NameClear

AI-powered product name finder. Haiku guides you through a naming session and checks domain, social handle, and search availability in real time. Results are cached locally in SQLite — no re-checking names you've already seen.

## Structure

```
NameClearProject/
├── backend/          Bun + Hono API, Drizzle + SQLite, Anthropic SDK
│   └── src/
│       ├── ai/       Haiku system prompt, tool definitions, tool loop
│       ├── checkers/ Domain (RDAP), social (HTTP probe), search (Brave)
│       ├── db/       Drizzle schema, migrations, singleton
│       └── routes/   /api/sessions, /api/check
├── frontend/         React + Vite
│   └── src/
│       ├── lib/      Typed fetch client
│       └── pages/    IntakePage (3-step intake), SessionPage (split UI)
└── shared/           Types and constants used by both sides
    └── src/
        ├── types/    api.ts, names.ts, session.ts
        └── constants/
```

## Prerequisites

- [Bun](https://bun.sh) v1.1+
- An Anthropic API key (required)
- A Brave Search API key (optional — search checker returns neutral score without it)

## Setup

```bash
# 1. Install dependencies
cd backend && bun install
cd ../frontend && bun install
cd ..

# 2. Configure environment
cp backend/.env.example backend/.env
# Edit backend/.env and fill in:
#   ANTHROPIC_API_KEY=sk-ant-...
#   BRAVE_SEARCH_API_KEY=BSA...  (optional)

# 3. Create the database and run migrations
cd backend
bun run db:generate   # generates SQL from schema
bun run db:migrate    # applies migrations, creates nameclear.db
cd ..
```

## Running locally

```bash
# From the project root — starts both backend (port 3000) and frontend (port 5173)
bun run dev
```

Open http://localhost:5173

## Individual processes

```bash
bun run dev:be    # backend only
bun run dev:fe    # frontend only
```

## Production build

```bash
bun run build     # builds frontend to frontend/dist/
bun run start     # runs backend which serves frontend/dist/ as static files
```

## How it works

1. Fill in the 3-step intake (product description, audience/tone, constraints)
2. Haiku confirms context and generates 8–10 name candidates
3. Haiku calls `check_domain`, `check_social`, and `check_search` tools in parallel for each candidate
4. Results come back as scored name cards (0–100) on the right panel
5. Iterate in chat — ask for variations, tighten constraints, pivot direction

## Scoring

| Component | Weight | Signal |
|---|---|---|
| Domain | 40 pts | Available TLDs / checked TLDs |
| Social | 35 pts | Available handles / checked platforms |
| Search | 25 pts | Inverse log of estimated result count |

A name scoring 0 means the required .com is taken — Haiku won't surface it.

## Cache

All check results are cached in `backend/nameclear.db` for 7 days (`CHECK_CACHE_TTL_DAYS` in `shared/src/constants`). Re-checking a name within that window returns the cached result instantly.

## Desktop (future)

The backend/frontend split is designed for Tauri: wrap `frontend/` as the webview and run `backend/` as a sidecar. No code changes needed to core logic.
