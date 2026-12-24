# One question, call by call

This is a recorded run from the demo. Ana works at plant north. She has no special role.

> The P-204 press shows E-41. What does it mean, do we have the part, and which repair times are free on 2026-12-28?

![One question, call by call](diagrams/call-flow.svg)

Interactive version: [docs/interactive/call-flow.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/call-flow.html)

## 1. Route

The question has three parts that belong to different agents, so the free word rules step back. A small model makes the plan:

```json
{"steps": [
  {"agent": "manuals", "question": "What does fault code E-41 mean on the P-204 press?", "needs": []},
  {"agent": "parts",   "question": "Do we have the part required for fault code E-41 on the P-204 press in stock?", "needs": [1]},
  {"agent": "planner", "question": "Which repair times are free on 2026-12-28 for the P-204 press?", "needs": []}
]}
```

`needs: [1]` says that `parts` must wait for step 1. The other two can start.

## 2. Two agents at the same time

| `manuals` | `planner` |
|---|---|
| calls `search_manual(E-41, P-204)` | calls `free_slots(2026-12-28)` |
| gets the manual page | gets `08:00, 10:00, 13:00, 15:00` |
| "Low hydraulic pressure. Check the oil level, then check seal kit SK-88 for leaks. The repair takes 2 hours." | "The free repair times are 08:00, 10:00, 13:00, and 15:00." |

## 3. The one that had to wait

`parts` gets its question and the answer from `manuals`. It doesn't get the free times, because it doesn't need them.

```text
find_part("SK-88")   ->   3 in stock at plant north, $140
```

The model sent only the part number. The plant was added from Ana's sign-in. If Sam at plant south asks the same thing, the answer is 0 in stock and 4 days for delivery.

## 4. The bill

| | |
|---|---|
| Model calls | 7: one to route, two for each agent |
| Tokens read | 3,815, of which the model server had 3,264 ready from before |
| Tokens written | 434 |
| Cost at the demo's example prices | $0.000261 |

## If something goes wrong

**The worker dies during step 3.** Another worker takes the question. The answers of `manuals` and `planner` are already saved, so only `parts` continues.

**The parts database is down.** You still get the meaning of E-41 and the free times. The part about stock says that it couldn't be answered.

**The budget is used up after step 2.** No further call is made. You get the two finished answers, and the reason why it stopped.

## Then she books

> Book a repair for the P-204 on 2026-12-28 at 10:00 to replace the seal kit

The word rules send this to `planner` for free. It checks the time, then asks for:

```text
book_repair(machine: P-204, day: 2026-12-28, slot: 10:00, work: replace the seal kit)
```

This would change something, so it stops here. The question leaves the worker and waits in the database, for a minute or for a week. When a supervisor approves it, any worker picks it up and books it.
