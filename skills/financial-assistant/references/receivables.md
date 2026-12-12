# Receivables and collection

Goal: say how much money is outstanding, with whom, since when, and with whom the user should start collecting.

## Workflow

1. Clarify the company. Ageing is always measured to today.
2. Query the **receivables ageing** (customer side), converted for the whole company if there are several currencies. Pass on Finistic's assessment (status, severity, reasoning) without reinterpreting it, in your own words.
3. Query the **overdue, unpaid invoices** (invoice number, partner, due date, days overdue) with a large enough limit (for example 50) to get the full list. If the list is incomplete, say so. Take the aggregate figure from the ageing, not from the list: the two calculate differently and may differ.
4. If the user is interested in partners' payment habits or asks for priorities: **partner analysis** (who pays how, how much turnover depends on them). Say that the amounts here contain invoices in every currency, at the rate of their issue date.
5. **Priority:** group the overdue invoices by partner (a partner may have several invoices), and rank the partners by overdue amount and oldest delay. For foreign-currency invoices use the HUF value and say it is converted; if the partner analysis shows someone regularly pays late, flag it. Justify the ranking with one short sentence each.
6. If the user asks, prepare a **payment reminder draft** based on `assets/payment-reminder`, with the queried invoice data. One letter per partner. Write it in the partner's language (Hungarian by default for Hungarian partners), or in the language the user asks for.
7. **The letter's route.** Show the draft and wait until the user finalises the text. Then check what is available in this conversation, and offer:
   - **Finistic:** if the Finistic connection has a mail-sending tool, ask whether Finistic should send the letter.
   - **Another email app:** if another email app is connected in the conversation (for example Gmail / Google Workspace, Outlook / Microsoft 365), offer to create it there as a draft or send it from there. Offer the draft by default; send only if the user explicitly asks for that.
   - If both are available, offer both and let the user choose. If neither, the user copies and sends it.
   - **Recipient:** from the user, or from the connected email app's contacts, confirmed by the user. Do not invent a recipient. Finistic does not share partners' contact details.
   - One letter is addressed to one partner, and only the queried invoice data may go into it.
   - **Before sending**, state in one sentence the recipient, the subject and that the final text goes out, and wait for a yes.
   - Through another app, the partner's name and the invoice data also reach that provider (for example Google or Microsoft): tell the user so, and use it only at their request.
   - Afterwards, say what happened: a draft was created or the letter was sent, and in which app. Say it was sent only if the app confirmed it.

## Output

- First sentence: the total overdue receivables, with currency, and Finistic's assessment.
- Ageing buckets in a small table (1–15, 16–30, 31–60, 61–90, over 90 days: amount, count); if the interface can, also as a bar chart.
- "Call first" list: at most 5 partners, each with amount, oldest delay in days, one-sentence reason.
- Offer: reminder drafts for the partners on the list, and, if available, creating the draft or sending it.

## Avoid

- Do not call a partner a "bad payer": state the fact (average delay, overdue amount).
- If the relation between invoice value and delay comes up: correlation, not cause.
- Do not mark an invoice as paid on your own from this workflow; if the user asks, follow the invoice processing rules (`invoice-processing`), with confirmation.
