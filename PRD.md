# Sit Stay: five minutes a day, and always know what to train next

> **Release:** first release · **Kind:** web app · **Owner:** perryny

## Problem

A dog owner training at home wants a well-behaved dog, but training happens in bursts: a few sessions after a class or a video, then days with nothing. When they do sit down with the dog, they are unsure which exercise to work on, for how long, and when to move to the harder version. Weeks later they cannot tell whether the sit-stay is any better than it was.

## Evidence

- The owner's own pattern: sessions happen inconsistently, "what should we do today" is undecided every time, and progress is invisible (owner's statement, 2 December 2026).
- Today's tools: YouTube videos and books remembered during the session, and in-person classes whose homework between weekly meetings is unstructured (owner's statement).
- Assumption: a session the app picks and times takes under five minutes from opening the app to logging it, and that is short enough to happen most days. Validate with `bun run stats` during the first week of the window.
- Assumption: other owners from class share the pattern. Validate after the window by giving the app to two of them for a week.

## Why build it, and why now

Videos and books explain how to teach an exercise, but not what to do today, for how long, or whether it is working. A class gives structure for one hour a week. Sit Stay puts structure into the other six days: open it, it says which exercise, the timer runs the session, and the log shows the streak and the progress. Now, because the owner is in classes and the homework gap is live, and the bootcamp provides a factory to build it with.

## Users and the job

- **Primary user:** a dog owner training at home, phone in one hand and treats in the other, five to ten minutes at a time. The owner is the first user.
- **Job:** When I have a few minutes with my dog, I want to be told what to work on and have the session timed and logged, so I can train most days and see the dog improve.
- **Not for:** professional trainers running a business, or owners facing serious behaviour problems (aggression, separation anxiety) who need a professional, not an app.

## The bet

- **Hypothesis:** If we ship Sit Stay, the owner will complete a timed training session on at least 10 of 14 days, because the app decides what to train and a timed session is a five-minute commitment instead of an open-ended one.
- **Signal:** days with at least one completed session in the last 14 days, completed sessions per day, and the current streak.
- **Command:** `bun run stats` prints exactly these five lines (zeros when there is no data):
  ```
  Sit Stay stats (last 14 days)
  days trained: <n> of 14
  sessions completed: <n>
  current streak: <n> days
  sessions per day, oldest first: <14 numbers separated by ", ">
  ```
  Phase 1 builds this command.
- **Threshold:** `days trained` is at least 10 of 14.
- **Window:** the 14 days starting the day after Phase 3 merges.
- **Wrong if:** `days trained` is 5 of 14 or fewer, or the second week has fewer than half the completed sessions of the first week (the habit did not hold).

## Outcome

- The owner opens the app and sees today's plan: which exercises, each with its steps and a timer.
- A session is one tap to start, runs for the exercise's duration, and is logged when it ends.
- The owner sees a streak, days trained, and per-exercise progress: the level reached and sessions completed.
- Exercises come in levels; the app offers the next level once the current one has been completed enough times.
- Advanced classes exist as a locked tier, unlocked with a code.

## Invariants

- No account and no sign-in; all data stays on the owner's machine.
- Works offline: the timer, the exercises and the log never depend on a network call.
- Every screen is usable at 390 px wide.
- Nothing the owner logged is deleted without a confirmation.

## Acceptance

- [ ] Opening the app on a new day shows a plan of 2 to 4 exercises chosen from the owner's current levels, with no input from the owner.
- [ ] Starting an exercise's timer and letting it run to the end logs one completed session, visible in today's log and counted by `bun run stats`.
- [ ] Stopping a timer early does not count as a completed session, and the screen says so.
- [ ] After an exercise's level has been completed five times, the next plan offers the next level, and the progress view shows the level reached.
- [ ] Advanced class exercises are listed as locked and cannot be started until the unlock code is entered; after that they can.
- [ ] Stopping and restarting the app keeps every logged session, level and the unlock.
- [ ] At 390 px wide, today's plan, the timer and the progress view show no horizontal scrolling.

## Phases

The factory files one phase at a time. Each phase leaves the product working.

### Phase 1: One exercise, timed and logged

- **Proves:** a picked exercise and a timer produce a logged session the owner can see again.
- **Outcome:** the owner opens the app, picks one of a few built-in exercises, starts its timer, lets it run to the end, and sees the completed session in today's log; it is all still there after a restart.
- **Acceptance:**
  - [ ] The app starts with one command, and on one screen the owner can pick one of at least three built-in exercises, start its timer, watch it count down to the end, and see the completed session in today's log, start to finish.
  - [ ] Stopping the timer early adds no completed session, and the screen says so.
  - [ ] Completed sessions are still listed after the app is stopped and started again.
  - [ ] `bun run stats` exists and prints its five lines even when every number is zero; completing one session makes it print `sessions completed: 1` and `days trained: 1 of 14`.
  - [ ] One command runs every test, and CI runs it on every pull request.
- **Before Phase 2 is filed:** Phase 1 is merged, and the owner completes one session by hand and `bun run stats` shows `sessions completed: 1`.

### Phase 2: Today's plan and levels

- **Proves:** the app decides what to train, so the owner never has to.
- **Outcome:** each exercise has levels with steps and a duration; the app shows today's plan of 2 to 4 exercises at the owner's current levels, and offers the next level after enough completions.
- **Acceptance:**
  - [ ] Opening the app shows "Today" with 2 to 4 exercises chosen from the owner's current levels, with no input; opening it again the same day shows the same plan.
  - [ ] Each exercise shows its level's steps and session length before the timer starts.
  - [ ] After an exercise's level has been completed five times, the plan offers the next level, and the owner can accept it or stay.
  - [ ] Every completed session records which exercise and which level it was.
  - [ ] At least six exercises with three levels each are built in.
- **Before Phase 3 is filed:** Phase 2 is merged, and completing one exercise five times by hand makes the next plan offer its next level.

### Phase 3: Progress and the advanced tier

- **Proves:** progress is visible, and advanced content can be gated without payments.
- **Outcome:** a progress view with the streak, days trained and per-exercise level and count; advanced class exercises shown locked and unlocked with a code.
- **Acceptance:**
  - [ ] A progress view shows the current streak, days trained in the last 14, and for each exercise the level reached and sessions completed; the streak and days trained match `bun run stats`.
  - [ ] Advanced class exercises appear in the exercise list marked locked and cannot be started.
  - [ ] Entering the unlock code unlocks them; the unlock survives a restart, and an unlocked advanced exercise can appear in today's plan.
  - [ ] A wrong code is refused with a message and nothing changes.
  - [ ] At 390 px wide, today's plan, the timer and the progress view show no horizontal scrolling.
- **Before the bet's window starts:** Phase 3 is merged, and the owner unlocks the tier by hand and sees an advanced exercise offered.

## Non-goals

- Real payments or subscriptions: the upgrade is an unlock code this release.
- Accounts, sign-in, or sync between devices.
- Hosting video: an exercise may link to a video elsewhere, nothing more.
- AI coaching or generated training plans.
- Multiple dog profiles: one dog this release.
- Reminders or push notifications (later release).
- Exercises written by the owner (later release); this release ships built-in content only.

## Open questions

- [ ] Confirm: the product is called Sit Stay.
- [ ] Confirm: a session counts as completed only when the timer runs to its end; stopping early logs nothing the owner has to clean up.
- [ ] Confirm: session length is set by each exercise level's content, between 2 and 5 minutes.
- [ ] Confirm: five completions at a level before the next level is offered; the owner can decline and stay.
- [ ] Confirm: today's plan picks the 2 to 4 exercises least recently trained among the owner's current levels, and is fixed for the day once shown.
- [ ] Confirm: the built-in exercises are sit, down, stay, come, leave it, loose-leash walking, and place (go to your mat); advanced classes start with heel, distance stay, drop on recall, and settle in public.
- [ ] Confirm: the unlock code is set by the person running the app; with no code configured, the advanced tier stays locked.
- [ ] Confirm: the dog has no profile this release, so the dog's name appears nowhere in the app.
- [ ] Whether other owners share the pattern: settled by giving the app to two owners from class after the window.
