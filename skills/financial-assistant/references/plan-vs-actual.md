# Plan versus actual (controller / kontroller)

Goal: show where actuals deviate from the plan in a period, how big the deviation is, and what is worth examining.

## Workflow

1. Clarify the company and the period. The period of the plan-versus-actual metric is fixed (current month and year to date): if the question was about another period, say so.
2. **Is there plan data?** Query the plan-versus-actual comparison. If the company has no recorded plan, say so, draw no conclusion on performance, and offer a trend based on actual data instead (month on month, and against the previous year).
3. Query plan and actual by category, and by cost centre if the catalog has that breakdown. Aggregated first, details only for the outliers.
4. **Variance table:** plan, actual, deviation in amount and percent, biggest deviations first. For expenses overspending is the bad direction, for revenue underperformance.
5. **Causes:** for the biggest deviations, query the items behind them, and phrase the cause only as a checkable hypothesis ("it is worth checking whether…").
6. **Plan accuracy:** if relevant, query the accuracy of the cash-flow plan, and explain that it is not performance but shows how much materialised in the planned month.
7. **Projects:** for project or budget questions use the project analysis (budget, actual, margin per project).

## Output

- First sentence: the total deviation for the period, with currency, and the item that deviates most.
- Variance table (at most 5–8 rows), biggest deviations first.
- If the interface can: plan versus actual bar pairs on a chart (`charts.md`).
- 2–3 checkable hypotheses about the causes, and one suggested next step.

## Avoid

- Do not assess performance if the plan is missing or data coverage is incomplete.
- Do not add up plan and actual in different currencies; request converted data and say so.
