# Engineering

- **One command checks everything:** `bun run check` runs type checks and every test. Every change keeps it green.
- **Tests:** every behavior change comes with a test that fails without it. Tests are `*.test.ts` beside the code, run by `bun test`. Plan selection and level progression are tested as pure functions with table-style cases; API tests use a temporary `DATA_DIR`; the stats command is tested against a seeded database.
- **Runs everywhere:** commands and scripts work on Windows, macOS and Linux, and CI runs the checks on Linux and Windows. No bash-only scripts in the app, and no hard-coded paths or path separators. Tests close every file and database handle before deleting their temporary folders (Windows refuses to delete an open file).
- **Dependencies:** add one only when it removes real work. Say why in the pull request.
- **Data:** never commit the `data/` folder; schema changes are additive.
- **Only completed sessions count:** any code path that reports sessions, streaks or days trained reads completed sessions only. A test covers each such path with an abandoned session present.
- **Time is explicit:** every function that depends on "today" or "now" takes the time as a parameter so tests can pin it; day boundaries use the owner's local date.
- **Content is data:** exercises and levels live in one content file and are validated by a test (unique keys, at least one level, a session length between 30 seconds and 15 minutes).
- **Failures are never silent:** a save or load that fails shows the user an error and keeps what they typed. Once the user's data is saved, the request succeeds even if a follow-up write (an event) fails; log that failure instead of reporting the save as failed, so a retry never duplicates data.
- **UI state follows the server:** after each request, update the screen from what the server returned (or a functional state update), never from a copy taken before the request, so two quick actions can't overwrite each other.
- **Event and status names live in one list** (`EVENT_TYPES` in `src/server/db.ts`); code imports it rather than typing the strings.
- **Secrets:** `UNLOCK_CODE` is read from the environment and listed in `.env.example` with a fake value; the app starts and passes `bun run check` without it.
- **UI:** every screen works at 390 px wide with no horizontal scrolling; the timer's start and stop controls are large enough to hit with a thumb; controls are keyboard-reachable; deletes ask for confirmation.
- **Small changes:** one outcome per pull request.
