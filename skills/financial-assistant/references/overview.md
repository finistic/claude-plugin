# Financial overview

Goal: a picture of the company's financial state that can be taken in at a glance, and what the user should watch in the coming days.

## Workflow

1. If there are several companies, clarify the company (see the main skill file). If no period is given, the weekly summary runs to today, the monthly one covers the current month.
2. Query, one by one and only once:
   - **Bank account balances** (liquidity) – converted for the whole company if there are several currencies.
   - **Liquidity trend** (cash movement) – Finistic's assessment.
   - **Plan versus actual** (cash movement) – if there is no plan, leave this line out and say that it cannot be assessed without a plan.
   - **Comparison with the previous year** (cash movement).
   - **Receivables ageing** (invoices) – with Finistic's assessment.
   - **Late expected items** (cash movement).
3. Request details only if a figure stands out (for example a large overdue item, spending above plan): at most 1–2 further calls.
4. Write the summary in the structure of `assets/weekly-summary-template`, in the user's language.

## Output

- **First sentence:** the state in one sentence, with the most important figure (for example "[Company]'s liquidity is stable, there is HUF X on the bank accounts today; the two large overdue customer invoices need watching.").
- **Key figures:** 4–5 figures in a small table (balance, liquidity trend, plan versus actual, against last year, overdue receivables), each with period and currency.
- **What changed:** 2–3 points.
- **Watch this week:** 1–3 concrete actions (for example whom to call, which payment is due).
- If the user asks for details on a point, use the matching topic description (cash flow, receivables, costs).

## Avoid

- Do not give out every queried figure: only what the decision needs.
- Do not reclassify Finistic's liquidity trend and receivables assessment.
