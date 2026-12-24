# From a question to a number

![From a question to a number](diagrams/figures.svg)

Interactive version: [docs/interactive/figures.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/figures.html)

## The form

Every question about figures becomes one small form. This is the real one for "Which carrier had the highest loss ratio this year":

```json
{"measures": ["loss_ratio"], "by": ["carrier"], "where": [], "time": "this year", "compare": "", "order": "high", "limit": 0, "chart": ""}
```

Everything after this point is code. If the form is right, the number is right.

## Who fills it in

**The word reader** comes first. It knows the measures and the words people use for them, all names in the data, and a small grammar for time: "last month", "March", "the first half of 2025", "the week before that". If it understands every word that matters, no model is called.

**A small model** gets the rest. What the reader already understood is fixed, so the model can't change it. Its choices are limited to names that can matter for this question. Then code looks at what comes back:

| Check | Example |
|---|---|
| Left something out | you said "new customers", the form has no such filter |
| Added something | the form has a city that nobody mentioned |
| Doesn't exist | "I do not know Brookhaven. It is not in the figures." |
| Looks into the future | there are no forecasts, and it says so |

If a check fails, the form goes back with the reason, at most twice. The last try goes to the larger model.

## Follow-ups

The last form is kept with the conversation, as a form and not as text. A follow-up changes only what was said:

| Said | time | where | by | compare |
|---|---|---|---|---|
| How many policies did we sell in Marlow in March? | 2026-03 | city: Marlow | | |
| What about Fenwick? | 2026-03 | city: **Fenwick** | | |
| by carrier | 2026-03 | city: Fenwick | **carrier** | |
| compare with last year | 2026-03 | city: Fenwick | carrier | **last year** |

"The first one" and "that week" are read from the last answer too. After the loss ratio question above, "The first one by month" becomes Marrowbay General, by month, this year.

A form can be shown. The person sees the period and the filters, and can click one away. With a chat history in a prompt, nobody can see what the model still remembers.

## The SQL

Written by code, for the same question:

```sql
WITH claims_part AS (
  SELECT COALESCE(p.carrier, 'not recorded') AS k0, SUM(t.paid_cents) / 100.0 AS claims_paid
  FROM claims t JOIN policies p ON p.policy = t.policy JOIN offices o ON o.office = p.office
  WHERE t.opened_on >= ? AND t.opened_on < ?
  GROUP BY 1),
payments_part AS (
  SELECT COALESCE(p.carrier, 'not recorded') AS k0, SUM(t.cents) / 100.0 AS collected_premium
  FROM payments t JOIN policies p ON p.policy = t.policy JOIN offices o ON o.office = p.office
  WHERE t.paid_on >= ? AND t.paid_on < ?
  GROUP BY 1),
groups_part AS (
  SELECT k0 FROM claims_part UNION SELECT k0 FROM payments_part)
SELECT groups_part.k0, 100.0 * claims_part.claims_paid / NULLIF(payments_part.collected_premium, 0) AS loss_ratio
FROM groups_part
LEFT JOIN claims_part ON claims_part.k0 = groups_part.k0
LEFT JOIN payments_part ON payments_part.k0 = groups_part.k0
```

- **Nothing is counted twice.** Joining claims and payments directly would count each claim once per payment. Here each table is added up first.
- **Rates are divided after adding up.** The average of five offices' rates is not the rate of the company.
- **A carrier without claims stays in the list,** because the groups come from both tables.
- **Values never become part of the text.** Dates and names are sent apart from the SQL.

For a producer, `AND p.producer = ?` is added inside every part, and the value comes from the sign-in. No part of the question can take it out. The connection to the figures is read-only.

## The chart

| The answer has | Shown as | Because |
|---|---|---|
| one number | a number | it reads best that way |
| months or weeks | a line | a line shows the direction |
| names | bars, longest first | sizes are easy to compare |
| parts of a whole, and you ask for it | a pie | only if the parts really add up |
| two measures of a different kind | two charts | one chart with two scales misleads |

You can ask for another chart. If it would mislead, you get the right one and the reason. A month that isn't over is marked as unfinished.

## Saved answers

The key is the form, the rights of the person, the version of the data and the day. So another wording of the same question finds the answer, and a person with other rights never does. A saved answer from the guide keeps its page numbers.
