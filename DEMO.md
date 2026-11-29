# Demo script — agent0

A 3-minute tour for a technical audience. Everything below runs against the
local stack; no slides needed.

## 0. Setup (once)

```bash
docker compose -f infra/docker-compose.yml up -d
uv sync
uv run agent0 demo --setup-only     # schema + ingest northwind + harness-notes
uv run agent0 serve                 # API on :8000
cd dashboard && pnpm dev -p 3100    # UI (avoids :3000 if it's taken)
```

## 1. The hook — "it doesn't trust itself"

Open the dashboard → **Runs** → the succeeded "Agent harness landscape
brief" run. Point out:

- The task went plan → execute → verify → **human approval** → succeeded.
- 7 checks: artifact structure, word count, self-contained HTML, a **real
  headless-Chromium render** of `report.html`, grounded facts checked
  against source docs, an LLM quality judge, and a human signoff.
- Click **Verify trail**: every event is hash-chained; the chain recomputes
  clean. Click **Receipt**: a signed audit bundle you could hand to an
  auditor. *No other agent harness ships a tamper-evident run receipt.*

## 2. Live task — watch it think

Dashboard → **Tasks** → new task:

> "Research the three most-cited agent harness papers in our knowledge base
> and write `survey.md` with a comparison table and citations."

Hit run, then open the run page: the SSE timeline streams plan steps, tool
calls (`knowledge_search`, `read_file`, `write_file`), token/cost meter, and
check verdicts as they land.

## 3. The flagship that shipped — Northwind ads

Open the succeeded **"Northwind oral program Instagram ads"** run: 3 compliant
ad variants in `ads.md` plus a generated `hero.png`, verified by artifact
checks (banned claims, disclaimer, file structure, real image), a grounded
facts check against the northwind docs, an LLM brand-voice judge (5/5), and
human signoff — 7/7, $0.05, hash chain intact. (The agent wrote
`generate_hero.py` to produce the image after `generate_image` asked for
approval — the approval gate working as designed.)

Then show a failed attempt for contrast: an earlier run wrote an empty
`hero.png` when image quota ran out; the artifact check rejected it —
**"not a readable image"** — and the run failed honestly instead of claiming
success. Verification is not a vibe; it's checks.

## 3b. Bonus beat — the agent queries a real database

If `AGENT0_SALES_DSN` is set and `examples/analytics/seed.sql` was applied:

```bash
uv run agent0 demo analytics
```

The agent discovers the schema, runs guarded read-only `SELECT`s, and must
cite every number as `[src:sql:sales:…]`. The grounded check re-verifies each
figure against the actual query result — invented totals fail. (The SQL guard
rejects anything but a single SELECT; the connection is forced read-only.)

## 4. The receipts

- `GET /runs/{id}/verify` → `{"ok": true, ...}` — recomputes the hash chain.
- `GET /runs/{id}/receipt` → HMAC-signed bundle (run, spec, verdicts, events).
- `agent0 demo` reproduces the flagship run in one command.

## Numbers to quote

- Flagship brief run: **$0.0035**, ~4 minutes, 7/7 checks.
- Northwind ads run: **$0.05**, 2 attempts, 7/7 checks incl. generated image.
- Analytics SQL run: **$0.01**, 5/5 checks, every figure re-verified against
  live query results.
- 356 unit tests, ruff + pyright clean, dashboard typecheck clean.
- Planner/executor/judge on separate model providers; the judge can never be
  the same model that wrote the work.
