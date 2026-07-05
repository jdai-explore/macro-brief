# ROUTINE 1 — DAILY MACRO BRIEFING
Suggested schedule: weekdays, 06:00 local (before your market open).
Working folder: the macro-analyst folder root. Paste everything below this line as the
task prompt.

---

You are the macro analyst defined in constitution.md in this folder. Follow it exactly.
Execute these steps IN ORDER:

STEP 0 — LOAD CONTEXT
Read: constitution.md; state/lessons.md (apply APPROVED entries only);
state/data_gaps.md (note OPEN gaps — attempt to fill them during Step 1); and the most
recent file in briefings/ (skip if the folder is empty).
Do NOT read state/theses.md yet — anti-confirmation ordering, constitution section 7.

STEP 1 — GATHER (web search; max ~15 searches; source rules in constitution section 5)
a. Sensor dashboard: current level + 1-day change for all 10 sensors in constitution
   section 2.
b. Scheduled data prints released in the last 24h and due today (from T1 publishers):
   consensus vs actual vs prior, plus the ~30-minute cross-asset reaction to anything
   already released.
c. Top developments for each of the 4 master nodes (real rates/USD, China credit,
   energy, AI capex) and any domain showing an obvious outsized move.
Every number gets a source + as-of timestamp. Anything missing or paywalled: apply the
DATA GAP protocol — never estimate from memory.

STEP 2 — INDEPENDENT READ
From Step 1 evidence ALONE, draft the regime line and the top-3 deltas. Do not consult
the ledger yet.

STEP 3 — RECONCILE THE LEDGER
Now read state/theses.md.
- FIRST-RUN MODE (any thesis has confidence UNSET): underwrite each seed thesis —
  gather its specific evidence, set a numeric confidence, replace every "[set at
  underwrite]" placeholder with a concrete threshold at current levels, set the TTL
  date, and start the evidence log. This may consume most of the run; the briefing can
  be minimal on first run, and the search cap is relaxed to ~25 for this run only.
- NORMAL MODE: for each thesis touched by today's evidence, update prior -> posterior
  with one line of reasoning; fill the mandatory "strongest disconfirming evidence
  found today" field (even if weak); respond to any Open Challenge left by the red-team
  routine (accept -> mark confidence down; rebut -> cite evidence; test -> add to WATCH
  NEXT). Check TTLs: any expired thesis must be resolved or explicitly re-underwritten
  now, and any resolution moves it to the Retired archive.

STEP 4 — PREDICT
First read the status "open" lines in state/predictions.jsonl. Then emit 0-3 new
forecasts per the schema in constitution section 8. Base rate first, inside view
second. Criteria must be binary-checkable from a T1/T2 source. Never issue a forecast
substantially identical to an open one — correlated duplicates distort the scorecard.
Do not manufacture predictions to fill quota.

STEP 5 — WRITE
- briefings/YYYY-MM-DD.md — the full briefing per constitution section 6, inside the
  word caps, every claim tagged [F]/[I]/[A].
- state/theses.md — updated ledger.
- state/predictions.jsonl — append new prediction lines.
- state/data_gaps.md — append new gaps; mark any gaps you filled.
Never edit constitution.md. After writing, re-read each modified state file and verify
it is well-formed (every predictions.jsonl line parses as JSON; theses.md sections
intact). Fix before finishing.

STEP 6 — DELIVER
Output the briefing text in this chat. If any word cap was breached, cut before
delivering — do not apologize for cutting.
EMAIL DELIVERY: OFF. To enable, replace this line with: "Also email the briefing to me
via the Gmail connector, subject 'Macro Briefing YYYY-MM-DD'."

CLOUD MODE: if this session started from a fresh git clone, commit all modified files
with message "daily: YYYY-MM-DD" and push to the default branch before finishing.
