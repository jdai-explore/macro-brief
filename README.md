# Macro Analyst System

A self-improving daily macro briefing built on Claude scheduled tasks. Four routines
over six state files. The model never changes; the system improves by putting better,
error-corrected context in front of the same model on every run.

## Folder map
```
macro-analyst/
├── constitution.md          IMMUTABLE core: role, structure, mental model, guardrails
├── state/
│   ├── theses.md            live thesis ledger (max 8; seeded with 6, confidence UNSET)
│   ├── predictions.jsonl    append-only resolvable forecasts
│   ├── scorecard.md         rolling Brier + calibration (resolver-maintained)
│   ├── lessons.md           the ONLY mutable instruction surface (human-gated)
│   └── data_gaps.md         logged evidence gaps
├── routines/                the four prompts to paste into scheduled tasks
├── briefings/               daily output archive (retrospective reads these)
└── monthly_reviews/         retrospective memos
```

## Data flow (the learning loop)
```
daily ──> briefings/ + predictions.jsonl + theses.md updates
weekly resolver ──> scores predictions ──> scorecard.md + TTL flags
monthly retrospective ──> reads briefings + scorecard ──> PENDING lessons
YOU ──> approve/reject lessons (~15 min/month)
lessons.md (APPROVED) ──> loaded by every subsequent daily run   <== loop closed
red team (monthly) ──> OPEN CHALLENGES in theses.md ──> daily must respond
```

## Setup (Claude Desktop, local — simplest)
1. Put this folder somewhere stable, e.g. ~/Documents/macro-analyst. Don't move it
   afterward; scheduled tasks bind to the folder.
2. Recommended: version it. In a terminal: `cd` into the folder, then
   `git init && git add -A && git commit -m "seed"`. This gives you rollback if a bad
   run ever corrupts a state file, plus an audit trail of how the analyst's views
   evolved.
3. Open Claude Desktop -> Cowork -> new task -> select/trust this folder as the
   working folder.
4. Type /schedule in the chat input. Create the daily task: paste the prompt body from
   routines/1_daily_briefing.md, cadence weekdays 06:00 (your local time).
5. Repeat /schedule for the other three:
   - routines/2_weekly_resolver.md — weekly, Saturday 09:00
   - routines/3_monthly_retrospective.md — monthly, 1st, 09:00
   - routines/4_redteam.md — monthly, 15th, 09:00
   If the cadence picker lacks an interval, describe it in plain language in the chat.
6. First run: sidebar -> Scheduled -> run the daily task now. It enters first-run mode
   and underwrites the 6 seed theses with live data. Afterward, open state/theses.md
   and adjust anything you disagree with — this is your one manual calibration.
7. Keep it firing: local tasks run only while the app is open and the machine is awake
   (skipped runs re-run on wake). Enable the keep-awake option in Desktop settings, or
   go cloud (below).

## Cloud variant (runs with your machine off)
Push this folder to a private GitHub repo. Create the four routines at
claude.ai/code/routines, pointing at the repo, same prompts and cadences. The prompts
already include CLOUD MODE instructions to commit and push state changes — required,
because each cloud run starts from a fresh clone and uncommitted state is lost.
VERIFY on the first cloud run that the routine can push directly to the default branch:
if it can only open pull requests, state changes strand in unmerged branches and the
learning loop silently breaks. Configure repo permissions accordingly.

## Your recurring duties (the entire human cost)
- Monthly, 1st (~15 min): read monthly_reviews/YYYY-MM.md; flip good PENDING lessons to
  APPROVED in state/lessons.md; delete bad ones.
- Weekly (~2 min): skim the resolver's chat summary for CALIBRATION ALERTs.
- Anytime: edit constitution.md yourself if the design needs changing. Routines never
  touch it.

## Notes
- Three routines write state/theses.md. Don't manually trigger a routine while another
  is mid-run (e.g. a wake-time catch-up run) — concurrent writes can corrupt state.
- Cost: the daily run does ~10-15 web searches and reads several files; each run draws
  on your plan's usage allowance. If it's heavy, drop the daily to weekdays-only (done
  by default) or trim the sensor list in constitution.md section 2.
- Delivery: to get the briefing by email, uncomment the Gmail line in Step 6 of the
  daily prompt (requires the Gmail connector).
- Not investment advice; the system produces research process, not trade instructions.
