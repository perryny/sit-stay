# Architecture

## Stack
- Bun (runtime and package manager), TypeScript strict, React + Vite for the UI, Hono on Bun for the API, SQLite through `bun:sqlite`, tests with `bun test`, type check with `tsc --noEmit`.
- Why: the bootcamp's supported stack: same commands on Windows, macOS and Linux. The kit's `stack/` scaffold is copied in before the factory starts, so no phase scaffolds.

## How it runs
- Install: `bun install`
- Develop: `bun run dev` (Vite dev server for the UI with the API server beside it)
- Start (production mode): `bun run start`, one Bun process serving the API and the built UI, reading the port from `PORT` (default 3000)
- Health: `GET /health` answers `200 ok` once the app is ready
- Test everything: `bun run check` (`tsc --noEmit`, then `bun test`). CI runs exactly this.
- The bet's command: `bun run stats`

## Shape
- Browser UI (React) -> HTTP API under `/api` (Hono) -> one SQLite file.
- `src/server/app.ts`: the API routes for exercises, today's plan, sessions, progress and the unlock, plus `/health`.
- `src/server/db.ts`: the SQLite file and its tables (schema changes are additive) and `EVENT_TYPES`, the one list of event names.
- `src/server/main.ts`: production entry; reads `PORT`, `DATA_DIR` (default `data/`) and `UNLOCK_CODE`.
- `src/server/content.ts` (new): the built-in exercises as data: name, tier (core or advanced), and levels, each with steps and a session length in seconds. Content changes are data changes, not code changes.
- `src/server/plan.ts` (new, Phase 2): pure functions that pick today's exercises from the owner's current levels and decide when a next level is offered. Unit-tested without a database.
- `src/web/App.tsx`: the first screen. Phase 1 replaces the placeholder with the exercise list, the timer and today's log on one screen. Phase 2 turns the list into "Today"; Phase 3 adds the progress view and the unlock.
- `scripts/stats.ts`: `bun run stats`; reads completed sessions and prints the five lines in `PRD.md`, with zeros when empty.
- The timer runs in the browser. When it reaches the end, the UI tells the server the session completed; the server records it. Stopping early tells the server the session was abandoned, which is recorded but never counted.
- Data lives in one SQLite file under `DATA_DIR` (default `data/app.db`), created on first start, never committed.

## Data
- Exercise: built-in content, identified by a stable key; a tier (core or advanced) and an ordered list of levels. Each level has steps (text) and a session length. Not stored in the database.
- Session: which exercise and level, when it started, and how it ended (completed or abandoned). Only completed sessions count anywhere.
- Progress per exercise: the current level and the completions at that level. Derived from sessions where possible; the current level is stored once the owner accepts a next level.
- Today's plan: the day's date and the exercise keys and levels chosen, stored so the same day shows the same plan.
- Settings: whether the advanced tier is unlocked.
- Events (`EVENT_TYPES`): `session_started`, `session_completed`, `session_abandoned`, `level_advanced`, `tier_unlocked`, each with a timestamp. `bun run stats` reads completed sessions, not events, so the numbers match the progress view exactly.

## Boundaries
- No API keys and no outside services; the app works fully offline once open.
- No auth: single user, listens on localhost by default.
- `UNLOCK_CODE` comes from the environment (`.env`, never committed). With it unset, the advanced tier stays locked and the app says so when a code is entered. The code is compared on the server, never shipped to the browser.
- Nothing is deleted without a confirmation in the UI.

## Decisions deferred
- Reminders: settled after the window by whether days are missed from forgetting or from choosing not to.
- Owner-written exercises: settled by whether the built-in set runs out during the window.
- Multiple dogs: settled by whether a second owner from class asks for it.
- Payments: settled by whether anyone outside the household wants the advanced tier.
