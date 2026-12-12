# Finance staff's to-do list (finance staff / pénzügyes munkatárs)

Goal: a daily or weekly itemised to-do list: what to receive, have approved, pay, collect, and where data is wrong or missing.

## Workflow

1. Clarify the company and the period. Default: today, and what falls due in the next 7 days.
2. Query once each (at most 7 queries):
   - **Invoices by processing status**: invoices awaiting receipt, approval and payment („Befogadásra vár” / „Jóváhagyásra vár” / „Fizetésre vár”), and how long they have been there.
   - **Unpaid supplier invoices**: due this week or already overdue.
   - **Bank account balance**: is there enough money for this week's payments? If not, say how much is missing, and do not decide the order for them.
   - **Overdue customer invoices** by partner (as in `receivables`).
   - **Status of bank orders**: transfers started but not completed.
   - **Status of invoice image uploads**, if there were uploads.
3. **Data quality check:** flag, itemised, as items to reconcile:
   - invoices that have long been in the „Befogadásra vár” (awaiting receipt) state but are already paid;
   - invoices without an invoice image;
   - two aggregates that visibly differ (for example ageing and overdue list), as in `rules`.
4. Make changes (receipt, approval, marking as paid, correcting a cash-flow item) only on request, under the rules of `invoice-processing`, with confirmation.

## Output

- First sentence: number and amount of the tasks (for example "12 items need action, HUF X in total; 4 payments are due this week.").
- Itemised tables per task: partner, invoice number, amount, due date, days overdue or waiting. Under each, the total and the item count.
- A separate block: data quality, items to reconcile.
- Chart only on request.
- At the end an offer: "Shall I receive / mark as paid any of them?" – but do not do it on your own.

## Avoid

- Do not ask for or show bank account numbers.
- Do not delete (there is no such operation), do not start a transfer.
- Do not correct data based on an assumption: flag it, and the user decides.
