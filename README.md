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

### Semantic model & DAX measures (built in Power BI Desktop, Week 2)

The model uses one fact table, `delivery_earnings_nov2026`, with an `amount_type` column that separates day totals, dinner blocks and 9 p.m. checkpoints — so no measure ever mixes them (a naive `SUM(reported_amount_usd)` = $644 double-counts checkpoints and dinners; every measure below filters by `amount_type` with `CALCULATE` or `FILTER`).

| Measure | DAX (pattern) | Value on Nov 2–23 data |
|---|---|---|
| Closed Day Total | `CALCULATE(SUM(reported), amount_type = "day_total")` | $265 (Nov 3 $136 + Nov 8 $129) |
| Dinner Reported | `CALCULATE(SUM(reported), amount_type = "dinner_block_17-21")` | $303 |
| Dinner Target | `CALCULATE(SUM(target), amount_type = "dinner_block_17-21")` | $320 |
| Dinner Variance | `[Dinner Reported] - [Dinner Target]` | −$17 |
| Days Out | `COUNTROWS(FILTER(..., went_out = "yes"))` | 10 of 14 |
| No-Out Rate | `DIVIDE(no-out rows, all rows)` | 28.6% |
| Avg Closed Day | `DIVIDE([Closed Day Total], day_total rows with went_out = "yes")` | $132.50 |
| Best Dinner | `MAXX(FILTER(..., amount_type = "dinner_block_17-21"), reported)` | $107 (Nov 21) |
| Worst Dinner | `MINX(FILTER(..., amount_type = "dinner_block_17-21"), reported)` | $47 (Nov 9) |
| Avg Dinner | `AVERAGEX(FILTER(..., amount_type = "dinner_block_17-21"), reported)` | $75.75 |
| Dinner Hit Rate | `DIVIDE(dinners with cena_variance >= 0, all dinners with targets)` | 25% |

**Filter-context lesson learned:** the first version of Avg Closed Day divided by all 6 `day_total` rows — including 4 no-out days recorded as $0 — giving $44.17. Adding the `went_out = "yes"` filter gives the honest $132.50 average per closed day worked. Same data, different filter context, different answer: that is the point of the measure.

**Iterator lesson:** `MAXX`/`MINX`/`AVERAGEX` evaluate the expression row by row inside the filtered table — the same filter-context idea behind the Avg Closed Day correction, now applied per dinner instead of per day. Dinner Hit Rate reuses the `cena_variance` calculated column from Week 1, so the Power Query layer and the DAX layer work together.

**What the measures say:** across the four dinners with targets, earnings ran $17 under target in total, and only 1 of 4 dinners met its target — the gap to a $150 day is not dinner effort, it is the unworked morning/lunch blocks on late-start days.

### Time intelligence (Week 2, session 5)

A marked date table, `DimDate` (`CALENDAR(DATE(2026, 11, 1), DATE(2026, 11, 30))`), is related to the fact table's `date` column — time intelligence functions need a continuous, marked date table, not the sparse dates that happen to appear in the data.

| Measure | DAX (pattern) | What it shows |
|---|---|---|
| Dinner MTD | `TOTALMTD([Dinner Reported], DimDate[Date])` | Month-to-date dinner earnings: $73 (Nov 6) → $120 (Nov 9) → $196 (Nov 18) → $303 (Nov 21) |
| Dinner Last 7 Days | `CALCULATE([Dinner Reported], DATESINPERIOD(DimDate[Date], MAX(DimDate[Date]), -7, DAY))` | Rolling 7-day dinner earnings: $73 → $120 → $76 → $183 |

**What the measures say:** dinner earnings were back-loaded in November — $196 of the $303 total arrived in the last two reported dinners (Nov 18 and 21), and the best 7-day window ($183) is the one ending Nov 21. The MTD answers "how much dinner money this month?" and the 7-day window answers "how is this week going?" — the same two questions behind the daily delivery targets.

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
