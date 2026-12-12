# Cash flow and liquidity

Goal: say how much money there is, how much comes in and goes out in the near future, when it may get tight, and how far the plan can be relied on.

## Question types and queries

| Question | What to query |
| --- | --- |
| How much money do I have? | Bank account balances; if needed, the book balance (without credit line) |
| How long will my cash last? | Burn rate and remaining time |
| What can I expect until month end / in X weeks? | Expected amount for the period, by direction (in / out) |
| Will there be a tight week? | Expected amount in weekly breakdown + bank balance + liquidity trend |
| What has not arrived? | Late expected items; for details, the financial details |
| How much VAT will I pay? | Expected VAT payment |
| How far can I rely on my plan? | Accuracy of the liquidity plan (monthly breakdown) |

## Workflow

1. Clarify the company and the period. Default for a forecast: the next 4–8 weeks.
2. First the aggregated figures (balance, expected in- and outflows, trend), details only for the outlier.
3. **Tight periods:** because of the query budget, do not query week by week. Request the expected amount for at most 3 segments (for example the rest of the month, the next month, the month after), converted for the company. Starting from today's balance, add the expected inflows and subtract the expected outflows segment by segment. Mark the segment where the balance would turn negative or drop significantly. Say that this is an estimate calculated from the recorded expected items. The liquidity trend also gives the expected balance at the end of the period: you may use that too.
4. **Burn rate:** pass on the number of remaining months and the basis (the average net decrease of the last few months within the last 12 closed months). If the company is growing, say that the remaining time cannot be interpreted – that is good news.
   If the liquidity trend is positive but the remaining time is short, that is not an error: the remaining time is calculated from past decrease, the trend from expected items. Give both and explain the difference in one sentence.
5. **Late items:** say that a delay is not necessarily a missed payment; it may be a wrongly set expected date; the grace period is a company setting.
6. **Plan accuracy:** give, month by month, how much materialised in the expected month and where it slipped (earlier, later, still open). Do not infer a trend from a few months.

## Output

- First sentence: the answer with a figure (for example "At the current rate the cash lasts about N months, based on the last 12 months.").
- For a forecast, a small table per segment: period, expected in, expected out, estimated balance – with the tight segment highlighted.
- If the interface can: a line chart of the estimated balance, the expected part marked, the tight segment highlighted (`charts`).
- At the end one suggestion (for example "Collecting the two largest late customer items would settle week 3."), phrased as a hypothesis.

## Avoid

- Do not call expected items certain.
- Do not override the assessment of the liquidity trend.
- Do not add up balances in different currencies yourself.
