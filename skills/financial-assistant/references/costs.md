# Costs and revenue

Goal: show where the money goes (or where it comes from), what changed, and where action is possible.

## Question types and queries

| Question | What to query |
| --- | --- |
| Where does the money go? What changed? | Cost structure analysis, expense side, for the requested period and the previous one |
| What was the revenue? | Cost structure analysis, revenue side (not the cumulative balance!) |
| What do card acceptance / marketplaces cost? | Channel cost analysis (fee, turnover, effective fee percentage) |
| What does the courier cost? | Courier cost analysis (payments per courier, parcel count, cost per shipment) |
| What makes up this amount? | Financial details (cash-flow transactions) – only for the category in question |
| What categories, cost centres, tags exist? | Cash-flow options (without items) |

## Workflow

1. Clarify the company and the period. Default: the last closed month compared with the previous one; "this year" = from 1 January to today. One query covers at most one year.
2. First the cost structure (categories, concentration, change). With several currencies, request converted data.
3. For the 1–2 biggest changes, request itemised details so it is concrete what caused them (which partner, which item).
4. Query channel and courier costs only if the question is about them, or if they are among the biggest items.

## Output

- First sentence: total expense (or revenue) for the period, with currency, and the biggest change.
- Top 5 categories in a small table: amount, share, change against the previous period.
- If the interface can: the breakdown as a sorted bar or donut chart, the monthly development as a line chart; to compare two periods' category profiles a radar chart also works (`charts`).
- "What changed" in 2–3 points, with the concrete items behind it.
- Possible causes and steps **as hypotheses** ("it is worth checking whether the rise in courier fees comes from more parcels or from a higher fee").

## Avoid

- Do not calculate a period's revenue from the cumulative balance.
- Do not present a cause as proof; figures moving together are not a cause.
- Do not change a cash-flow item (category, tag) on your own; if the user asks, with confirmation, under the data change rule in the main skill file.
