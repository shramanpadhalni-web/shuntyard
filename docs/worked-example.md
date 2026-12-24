# One question and its follow-up, call by call

This is a recorded run from the demo. Dana is the director of an invented auto insurance agency and may see all offices.

> Which carrier had the highest loss ratio this year, and does it accept drivers under 25?

![One question and its follow-up, call by call](diagrams/call-flow.svg)

Interactive version: [docs/interactive/call-flow.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/call-flow.html)

## 1. Route

The question has two parts that belong to different agents, so the free word rules step back. A small model makes the plan:

```json
{"steps": [
  {"agent": "figures", "question": "Which carrier had the highest loss ratio this year?", "needs": []},
  {"agent": "guide",   "question": "Does [Carrier Name] accept drivers under 25?", "needs": [1]}
]}
```

`needs: [1]` says that `guide` must wait for step 1. The model can't know the carrier yet, and it left a gap for it.

## 2. The figures, without a model

The word reader understands "carrier", "highest", "loss ratio" and "this year". That is every word that matters, so no model is called. Code writes the SQL and the sentence:

> Marrowbay General has the highest loss ratio from 1 Jan to 23 Dec 2026: 59.4%. Next are Bluefinch Auto (42.7%) and Tallpine Mutual (36.1%).

How that SQL looks is in [From a question to a number](figures.md).

## 3. The guide, which had to wait

`guide` gets its question and the sentence from step 2. It asks for a search:

```text
search_guide(topic: young drivers, carrier: Marrowbay General)   ->   page 19
```

> Drivers under 25 are accepted from the age of 18. Add 25 percent to the rate, or 15 percent with a completed safety course.

The model turns that into an answer. The page under the answer is put there by code, from what the search really returned.

## 4. The bill

| | |
|---|---|
| Model calls | 3: one to route, two for the guide |
| Tokens read | 1,432, of which the model server had 1,072 ready from before |
| Tokens written | 179 |
| Cost at the demo's example prices | $0.000118 |

## 5. The follow-up

> The first one by month

"The first one" is Marrowbay General, the first bar of the last answer. The period stays. Dana gets a line with twelve months, and the last one is marked as unfinished. No model, no cost.

## If something goes wrong

**The worker dies during step 3.** Another worker takes the question. The figures are already saved, so only `guide` continues.

**The guide can't be reached.** Dana still gets the figures. The part about young drivers says that it couldn't be answered.

**The budget is used up after step 2.** No further call is made. Dana gets the figures, and the reason why it stopped.

## When something would change

Maya, a producer, asks:

> Create a renewal call list for January 2027

This would write something, so it stops. The question leaves the worker and waits in the database, for a minute or for a week. Maya can't approve it herself. When Omar, the manager, does, any worker picks it up and makes the list. If he says no, the answer says that it was declined. That sentence comes from code, because in a test the model once claimed that the list had been made.
