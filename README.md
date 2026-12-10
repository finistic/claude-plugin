# Finistic

Finistic is a financial management platform for Hungarian small and medium-sized businesses. This plugin turns Claude into a financial assistant that answers from your own Finistic data, in Hungarian or English.

## What it contains

- **The Finistic connector** at `https://mcp.finistic.hu/mcp`. It is the same server as the Finistic connector in the Claude directory, so you get one set of tools, not two.
- **The financial assistant skill.** It covers an overview and weekly summary, bank balance and runway, cash-flow forecast, receivables, cost trends, supplier invoice receipt and approval, and a strategic review. It adapts its focus and level of detail to your role: owner, managing director, finance staff, controller or accountant. It asks your role once, and saves it in Finistic only if you agree.

## Requirements

- A Finistic account with the AI connection add-on.
- The AI connection enabled for the company and for your user, for Claude.

## What it sends and changes

- The plugin talks only to the Finistic server, over OAuth. It contains no local code and calls no other service.
- If an email connector (for example Gmail or Microsoft 365) is also connected, the assistant can offer to create a drafted payment reminder there as a draft, or send it — only when you ask, and only after you confirm the recipient and the text. The plugin itself sends nothing.
- Your Finistic data changes only when you explicitly ask for a change and confirm it. The assistant never deletes data and never starts payments.
- Partner contact details and bank account numbers are not shared; names of private individuals are masked.
- You can revoke the connection at any time in Finistic.

## Links

- Guide: https://www.finistic.hu/en/ai-connector-guide/
- Contact: https://www.finistic.hu/en/contact/
- Privacy policy: https://www.finistic.hu/adatkezeles/
