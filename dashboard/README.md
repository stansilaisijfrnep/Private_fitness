# Feed & Load dashboard

Live page: https://claude.ai/code/artifact/b7cdec67-42a2-4075-bd10-a4e797e91546
Works on phone and laptop when signed in to claude.ai. Private to the owner.

`index.html` is the page source (a fragment: the Artifact tool wraps it in doctype, head and body).
Republish it with the Artifact tool, passing the URL above as `url`, whenever the program or
targets change. Never publish without the URL, that creates a second page.

## Views
- **Dashboard** (first page): next session with a Start training button, rings for calories, protein
  and sessions this week, today's food numbers with macro bars and an expandable per-meal list with an
  Add meal form, 7-day tiles, bodyweight chart, strength chart (estimated 1RM per session, per lift),
  calories and protein for 14 days, a form to log bodyweight.
- **Calendar**: Outlook-style month grid. Each day shows its session as a chip (today, planned, done,
  skipped, sport). Tap a day to open it. "Coming up" lists the next five sessions.
- **Session**: the day's session as a structured overview (exercise, sets × reps, RIR, target load,
  last time) with a Start training button. Logging mode shows a timer, set counter, sleep / weight /
  energy fields, and a row per set for kg, reps, RIR. Save writes to the shared database. A selector
  changes the session type, and a sport session can be logged on any day.
- **Program**: the current block, targets, rules.

The schedule is a rolling order (Upper, Lower A, Push, Pull, Legs B), five sessions per week on any
day. The page computes the plan from the sessions already logged: the next session in the order is
projected onto the remaining days of the current week, weekdays first, weekend if the weekdays run
out. Past days in a finished week with fewer than five sessions show "Missed" on weekdays. No coach messages are shown on the page
by the athlete's request; coaching happens in chat.

## Database layout (artifact db, read with `read_db`, write with `write_db`)
| Collection / doc | Written by | Content |
|---|---|---|
| `sessions/<YYYY-MM-DD>_<dayKey>` | page | `{type:"lift", date, dayKey, name, week, sleep, bodyweight, energy, duration, notes, exercises:[{k, n, sets:[{load, reps, rir}], note}], savedAt}` |
| `sessions/<YYYY-MM-DD>_sport` | page | `{type:"sport", date, kind, minutes, rpe, note}` |
| `bodyweight/<YYYY-MM-DD>` | page or coach | `{date, weight, waist, source}` |
| `nutrition/<YYYY-MM-DD>` | coach after each meal, or page (Add meal) | `{date, kcal, protein, carbs, fat, note, source, meals:[{slot, time, name, kcal, protein, carbs, fat}]}`. `slot` is one of `breakfast, lunch, dinner, snack`. Totals are the sum of `meals`. The Food card groups the meals by slot with subtotals under "Where it came from". |
| `settings/targets` | coach | `{kcal, protein, carbs, fat, sleep, sessions}` overrides the page defaults |

dayKey is one of `upper, lowerA, push, pull, legsB`. Exercise keys (`k`) are in `index.html` under PROGRAM.

## Coach workflow with the dashboard
1. Start of every session: `read_db` the `sessions`, `bodyweight` and `nutrition` collections
   (query with `date >= last synced date`). Sync anything new into `logs/`, review it, then commit.
2. After estimating a meal in chat: read `nutrition/<date>`, append the meal to `meals` (slot, time, name,
   kcal, protein, carbs, fat), and write the totals as the sum of all meals.
3. After a bodyweight reading in chat: set `bodyweight/<date>`.
4. Calorie or protein change: update `settings/targets` and `profile/PROFILE.md`.
5. Program change: edit PROGRAM in `index.html` and `program/current.md`, republish with the URL.
6. Do not add messages, banners or coach notes to the page. The athlete wants numbers and inputs only.

## Set Log (shared input page)
https://claude.ai/artifact/4BuXS1xFJ7psogSJDJ7yuq — source `dashboard/set_log.html`, capability `db`.
Anyone with access saves a session (date, name, workout, bodyweight, per-set load/reps/RIR/comment,
notes per exercise) to collection `workouts`, doc id `<date>_<name-slug>`. Read it with ArtifactData
`list` on `workouts` at the start of a session and log new entries into `logs/training/`.

## Home Block (plan viewer)
https://claude.ai/artifact/59GoNJJcHSff64mSEiFWZB — source `dashboard/home_block.html`, no capabilities.
The four home sessions from `program/home_block.md` with an inline SVG drawing per exercise. Ticks are
stored in the browser only. When the plan changes, edit DAYS in the file and republish the same path.
