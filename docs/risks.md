# Risks

What I would tell a customer before the first pilot, sorted by how much I would worry.

| | Weakness | What can happen | What I would do |
|---|---|---|---|
| 1 | **Nothing is ever deleted** | the database grows, and personal data stays longer than allowed | a daily job with a limit for each table |
| 2 | **The cloud setups never ran in a live account** | surprises that only a real account shows | one deployment to a test account |
| 3 | **The word reader is sure and wrong** in some questions: 24 of the 32 silent mistakes came from it | a wrong figure without a warning | read a sample a second time with a model and compare |
| 4 | **Text planted in a guide can change an answer**, 12 of 40 tries with a small model | a wrong phone number in an answer | treat the right to edit the guide like the right to publish |
| 5 | **One database** | it is down, so is everything | two zones, as in all three setups, and a restore that was practised. It was not practised yet |
| 6 | **No limit for a flood** of requests by a person who is signed in | the queue of that company fills up | a limit for each person in front of the API |
| 7 | **A manager may approve their own call list** | the second pair of eyes is missing. New agents always need a second person | the same rule for tools |
| 8 | **A request that nobody approves waits for ever** | old requests pile up | an end date |
| 9 | No gateway and no alarms in the Azure setup | partners can't connect there | the same shape as on Google Cloud |

## What breaks first

| Load | What breaks first | What I would do |
|---|---|---|
| Today, about 150 busy people | the one API process: it asks the database for every viewer, seven times a second | one question for all viewers, or let the database wake them |
| 10 times | the row of the company, which three transactions lock for every request | count without a row that everybody changes |
| 10 times | the number of connections | a pooler in front of PostgreSQL |
| 100 times | one PostgreSQL | write events together, split the tables by month, own databases for large companies |

Only the first row is measured. The others are what I expect from the design.
