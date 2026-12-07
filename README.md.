# Delivery Earnings Analysis — Nov 2026

**Question:** When does delivery actually pay $150/day, and what kills the day?

**Tools:** SQL, Excel, Power BI (PL-300 project)
**Data:** `delivery_earnings_nov2026.csv` — Javier's own reported DoorDash / Favor Runner earnings, Nov 2–23, 2026, Houston area. Only reported numbers are used. Blank = not reported, not zero. `0` = did not go out that day.

## What the data shows (from reported numbers only)

- Best closes: Nov 3 — $136 (4:05–9:30 p.m.), Nov 8 — $129 (1:27–9:30 p.m.)
- Best dinner block: Nov 21 — $107 vs $80 target (+$27)
- Closest dinner to target: Nov 18 — $76 vs $80 (-$4)
- Worst dinner gap: Nov 9 — $47 vs $75 (-$28), aborted at 9:58 p.m.
- No-out days: Nov 12, Nov 14, Nov 20, Nov 23 — 4 days with $0, none of the planned tiers happened
- Pace: Nov 3 ~$25/hour, Nov 7 $20/hour (2 hrs), Nov 8 ~$16/hour (8 hrs)

## Analysis to build in Power BI

1. **Page 1 — Overview:** total reported, days out vs no-out, closes vs targets
2. **Page 2 — Dinner block (5–9 p.m.):** actual vs target by date, variance $
3. **Page 3 — What kills a day:** start time vs earnings/hour, no-out rate, aborted/early-end days

### DAX to practice
- `Total Reported = SUM(earnings)`
- `Dinner Variance = SUM(reported) - SUM(target)` for dinner blocks
- `Days Out = COUNTROWS(FILTER(dates, went_out = "yes"))`
- `Avg $ / Hour (closed days only) = DIVIDE([Total Reported], [Hours Worked])`

### SQL to practice
```sql
-- Dinner variance by date
SELECT date, reported_amount_usd, block_target_usd,
       reported_amount_usd - block_target_usd AS variance_usd
FROM delivery_earnings
WHERE block = 'dinner' AND amount_type = 'dinner_block_17-21';

-- No-out rate
SELECT COUNT(*) FILTER (WHERE went_out = 'no') * 1.0 / COUNT(*) AS no_out_rate
FROM delivery_earnings;
```

## Limitations (say this in interviews — recruiters like honesty)
- Small sample: 14 days, Nov 2–23 only
- Most rows are checkpoints / dinner blocks, not full day totals — only Nov 3 and Nov 8 have closing totals
- No deliveries count, miles, tips, or platform split in the source messages — do not invent them
- Targets changed during the month ($200 → $150 goal on Nov 19)

## Files
- `delivery_earnings_nov2026.csv` — cleaned source data
- This README — project story, in English for US employers

---
*Nota para Javier (español): este es el Proyecto 1 de tu portafolio. Cuando terminemos Power BI en la Semana 5, este CSV es el que vas a conectar. No inventamos entregas ni millas — solo lo que tú reportaste.*
