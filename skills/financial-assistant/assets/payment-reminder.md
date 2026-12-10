# Payment reminder – template

Use the partner's language: the Hungarian version for Hungarian partners by default, the English version otherwise or when the user asks for it.

Tone: polite, factual, partner-like. Friendly for a first reminder; firmer but not threatening for delays over 30 days. Mention legal consequences only if the user asks.

---

## Magyar változat

**Tárgy:** Fizetési emlékeztető – [számlaszám(ok)]

Tisztelt [partner neve]!

Szeretnénk emlékeztetni, hogy az alábbi számlá(k) fizetési határideje lejárt:

| Számlaszám | Esedékesség | Összeg | Késés |
| --- | --- | --- | --- |
| [számlaszám] | [dátum] | [összeg, pénznem] | [nap] nap |

Kérjük, szíveskedjenek a fennálló [összesen, pénznem] összeget [határidő]-ig rendezni. Ha a kifizetés időközben megtörtént, kérjük, tekintsék levelünket tárgytalannak.

Kérdés esetén keressenek bizalommal.

Üdvözlettel:
[a felhasználó neve, cégneve]

---

## English version

**Subject:** Payment reminder – [invoice number(s)]

Dear [partner name],

We would like to remind you that the payment deadline of the following invoice(s) has passed:

| Invoice number | Due date | Amount | Overdue |
| --- | --- | --- | --- |
| [invoice number] | [date] | [amount, currency] | [days] days |

Please settle the outstanding amount of [total, currency] by [deadline]. If the payment has been made in the meantime, please disregard this letter.

Please do not hesitate to contact us with any questions.

Kind regards,
[user's name, company name]

---

Note for the model: only queried invoice data may go into the table. Do not write a bank account number into it; if the user wants one, they add it. One letter is addressed to one partner. The recipient is given by the user or chosen from the email app's contacts; do not invent it. You send the letter or create it as a draft only at the user's explicit request and after they approved the final text (Finistic or a connected email app); the steps are in `references/receivables.md`.
