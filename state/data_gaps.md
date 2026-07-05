# DATA GAPS
Logged by the daily routine whenever the DATA GAP protocol fires (constitution.md
section 4). Each daily run checks OPEN gaps and attempts to fill them before gathering
new data. The monthly retrospective reviews recurring gaps and proposes alternative
sources.

Format:
G-### | date | status (OPEN/FILLED/UNFILLABLE) | what is missing | what would resolve it | resolution note

---
G-001 | 2026-07-05 | FILLED (2026-07-05 update) | 10y TIPS real yield level | FRED DFII10, refreshes Mon Jul 6 | DFII10 = 2.25% on Jul 2 2026 (+2bp); source: FRED via web search Jul 5.
G-002 | 2026-07-05 | OPEN (partial) | 5y5y forward breakeven daily level | FRED T5YIFR, Mon Jul 6 | Monthly avg 2.17% for June 2026 obtained; daily Jul 2 print still pending FRED refresh.
G-003 | 2026-07-05 | OPEN | HY OAS level (qualitative only: wider/cautious per T. Rowe) | FRED BAMLH0A0HYM2, Mon Jul 6 | FRED page 403'd on WebFetch Jul 5; TradingEconomics also 403'd. Retry Mon.
G-004 | 2026-07-05 | FILLED (2026-07-05 update) | XBI level (T-6 baseline) | any quote source at Mon open | XBI = $156.55 on Jul 2 2026; source: Yahoo Finance via web search Jul 5.
G-005 | 2026-07-05 | OPEN | ACM term premium estimate (T-5 precision) | NY Fed ACM page | Not attempted this update; retry Mon Jul 6.
G-006 | 2026-07-05 | OPEN | China May/June TSF values (T-3 precision) | PBOC release ~Jul 10-15 | Awaiting scheduled PBOC release.
