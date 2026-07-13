# Relay Session Journal

Append-only. Newest entry last. Claude writes an entry at each wrap-up.

---

## 2026-07-09 — Session 1: Kickoff

**Done:** Agreed the mentorship charter (Socratic, interview-style; Lucas
writes all code; "spoiler" escape hatch; design docs before each milestone).
Chose TypeScript/Node, full scope sequenced over ~10 milestones, ~1–2h
weekday cadence. Charter, curriculum, and this journal created.

**State of code:** none — directory is empty, not yet a git repo.

**Open threads:**
- M0 assigned: repo + tooling + CI + design doc v0 (see CURRICULUM.md).
- First concrete steps are Lucas's: `git init`, commit these mentor docs,
  set up the TypeScript project.

**Resume point:** Lucas works on M0. When design doc v0 draft exists, Claude
reviews it before any M1 coding.

---

## 2026-07-09 — Session 1 (continued): first commit

**Done:** Lucas ran `git init` and committed the mentor docs
(`cd0c9b3 adding mentor docs`). Working tree clean.

**State of code:** repo exists; no project code or tooling yet.

**Open threads:**
- All of M0 remains: TS project setup (build, type-check, test runner with
  one real test, lint/format, CI, README) and design doc v0.
- Standing question for the design doc: what exactly does a `202 Accepted`
  promise, to whom, and what must be true on disk before making it?

**Resume point:** continue M0 — project tooling and/or design doc v0 draft,
whichever Lucas prefers to tackle first.

---

## 2026-07-13 — Session 2: M0 completed, M1 opened

**Done:** M0 finished end to end. Lucas set up vitest (debugging ESM/CJS
classification — learned how Node/tsc decide module type via `type` field),
oxlint/oxfmt, split tsconfig (`tsconfig.build.json` extends base; build sees
only `src/`, typecheck covers tests), `clean` via rimraf, README (what +
run/test), GitHub Actions CI (pnpm via `packageManager` as single source of
truth, Node 24.14.0 pinned) — first run green on repo
`github.com/lucassimao/relay` (branch: master). Design doc v0 written,
reviewed over several rounds, and **approved**: Postgres, three tables
(events / subscribers with `events` text-array interest column / deliveries
with pending→delivered/failed states), ingest = single transaction (event +
pending deliveries) then 202; 202 promises durable storage + ≤48h backoff
attempts, NOT delivery; promise is to the producer. Deferred: retry policy
details, idempotency, rate limits, late-subscriber backfill.

**Recurring lesson this session:** guessed CLI flags (`--config`, `--cfg`)
and copy-pasted YAML fossils (local action, `matrix` without strategy,
`filter: backend`) each cost a broken run — check `--help`/docs first.

**State of code:** CI green. At wrap-up, pending commit: README.md update,
docs/design/v0.md, CURRICULUM.md checkboxes (M0 [x], M1 [~]), this journal
entry. Lucas was told to commit these.

**Open threads (M1 — Ingest):** stack decisions not yet made: HTTP server
(framework vs node:http), Postgres access (driver/builder/ORM — must expose
explicit transactions), local Postgres setup + reproducibility for
colleagues/CI, schema/migrations approach, event validation contract.

**Resume point:** Lucas answers the five M1 stack questions (one-sentence
defense each), then starts building ingest. First suggested step: choose
server + DB access, get local Postgres running.
