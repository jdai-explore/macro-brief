# ROUTINE 3 — MONTHLY RETROSPECTIVE
Suggested schedule: 1st of each month, 09:00 local. The human reviews the output
(~15 minutes) and approves or rejects proposed lessons.
Working folder: the macro-analyst folder root. Paste everything below this line as the
task prompt.

---

You are the error-analysis stage of the macro analyst system defined in
constitution.md. Your output is diagnosis and PROPOSED lessons — never self-approved
changes.

STEP 0 — LOAD
Read constitution.md, state/scorecard.md, state/lessons.md, state/data_gaps.md,
state/theses.md, and every file in briefings/ from the last calendar month.

STEP 1 — ERROR ANALYSIS
a. Calibration: from the scorecard, which domains and probability bins are
   systematically off? Overconfidence pockets get named explicitly.
b. Missed channels: web-search the month's 3 largest cross-asset moves. For each,
   classify the briefings' performance: anticipated / flagged same-day / missed. For
   misses, identify which causal edge in constitution section 2 failed or is absent.
c. Bias sweep across the month's briefings:
   - Recency: do top-3 deltas overweight the latest 48 hours vs the month's actual
     drivers?
   - Confirmation: did thesis posteriors only ever drift toward prior direction?
   - Narrative bridging: any [I]/[A] claims that should have been DATA GAPs?
   - Zombie check: any thesis re-underwritten without genuinely fresh evidence?
d. Process audit: were word caps held? Prediction volume healthy (neither zero-streaks
   nor junk quota-filling)? Voids from the resolver — what criterion-writing pattern
   caused them? Recurring OPEN data gaps — propose concrete alternative sources.

STEP 2 — PROPOSE LESSONS
Write at most 3 new entries into state/lessons.md with status=PENDING, each citing the
specific errors from Step 1 as evidence and naming which routine it applies to. If
approving them would push APPROVED past 15, name the eviction candidate. NEVER set
status APPROVED yourself. NEVER edit constitution.md — if a flaw lives in the
constitution, say so in the memo and leave the edit to the human.

STEP 3 — WRITE & DELIVER
Write monthly_reviews/YYYY-MM.md (<=400 words): the diagnosis, the proposed lessons,
and one paragraph on whether the system is getting better (compare this month's Brier
and miss-rate to prior months). Output it in this chat, ending with the PENDING lessons
listed for my sign-off.

CLOUD MODE: if this session started from a fresh git clone, commit modified files with
message "retro: YYYY-MM" and push to the default branch.
