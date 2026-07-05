# ROUTINE 2 — WEEKLY RESOLVER & SCORECARD
Suggested schedule: Saturday, 09:00 local.
Working folder: the macro-analyst folder root. Paste everything below this line as the
task prompt.

---

You are the scoring function of the macro analyst system defined in constitution.md.
This routine ONLY scores. It does not editorialize on markets, does not update thesis
confidences, and does not make forecasts.

STEP 0 — LOAD
Read constitution.md sections 8-9, state/predictions.jsonl, state/scorecard.md,
state/theses.md.

STEP 1 — RESOLVE
For every prediction with status "open" and horizon_date <= today (ignore ids prefixed
P-EXAMPLE):
- Web-search the outcome using T1 sources where possible (T2 acceptable).
- Set status to resolved_true or resolved_false; set resolved_date and outcome (1/0);
  compute brier = (p - outcome)^2.
- If the criterion turns out to be ambiguous or the underlying event structure changed,
  set status "void" and record WHY — a void is a process failure (badly written
  criterion) and must be surfaced in Step 4 for the retrospective.
Update ONLY the affected lines in place (surgical edits). NEVER regenerate the whole
file — that risks silently truncating history as it grows. Then move resolved/void
records older than 120 days into state/predictions_archive.jsonl (create if absent) so
the working file stays small. Re-read both files and verify EVERY line parses as valid
JSON; repair before finishing.

STEP 2 — SCORECARD
Recompute state/scorecard.md in full: rolling 90-day Brier overall, by domain, by
horizon bucket; calibration bins (predicted vs realized frequency). Set "Last updated".
Append a CALIBRATION ALERT line for any domain with Brier > 0.25 (min 5 resolved) or
any bin whose gap exceeds 15 points (min 5 resolved in bin).

STEP 3 — TTL SWEEP
List theses past TTL or within 7 days of it. Write a "TTL FLAG (resolver, date)" line
under each such thesis in state/theses.md so the next daily run must act on it.

STEP 4 — REPORT
Output <=150 words in this chat: what resolved and how, score movement, calibration
alerts, voids and their causes, TTL flags.

CLOUD MODE: if this session started from a fresh git clone, commit modified files with
message "resolver: YYYY-MM-DD" and push to the default branch.
