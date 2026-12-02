# Direction

Sit Stay is a local web app for a dog owner training at home: it says which exercise to train today, times the session, logs it, and shows the streak and the progress.

## It is
- A daily plan: 2 to 4 exercises picked from the owner's current levels, with no input needed.
- A session timer: one tap to start, runs for the exercise's duration, logged when it ends.
- Built-in exercises in levels, each with steps and a session length, that progress after enough completions.
- A progress view: streak, days trained, and per-exercise level and count, feeding `bun run stats`.
- An advanced tier of exercises, locked until a code unlocks it.

## It is not
- A payment or subscription product; the upgrade is an unlock code this release.
- A multi-user or account-based app; no sign-in and no cloud sync.
- A video host; an exercise may link out to a video, nothing more.
- An AI coach or plan generator.
- A multi-dog app; one dog, no profile, this release.
- A reminder or notification service (later release).
- An exercise editor; content is built in this release (owner-written exercises later).

## Principles
- Fewer decisions beats more options: the app picks today's exercises; the owner just starts.
- A session is five minutes: short enough to happen on an ordinary day.
- Only a finished timer counts: the stats never flatter the owner.
- Phone in hand with the dog: every screen works at 390 px wide, offline.
- Data stays on the owner's machine.

## Current release
See `PRD.md`.
