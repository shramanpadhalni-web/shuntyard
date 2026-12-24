# Architecture

![How the parts fit](diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/architecture.html)

There are three parts. The **API** takes questions and shows what is happening. **Workers** do the work. **PostgreSQL** keeps everything that must survive. The API and the workers are the same container image, started with a different word.

## The queue

A question becomes a row in the database, and a free worker claims it. Two rules decide which one is next:

- Work that a dead worker left behind goes first.
- After that, the tenant with the fewest running questions. One tenant with a thousand questions can't block another with two.

A claim lasts 15 seconds, and the worker keeps renewing it. If the worker dies, the claim runs out and another worker takes over. Each claim has a number that goes up by one. A slow worker that wakes up later has an old number, and the database refuses what it writes. A question whose worker dies three times is stopped, so it can't bring down one worker after another.

## Planning

1. **Word rules.** Each agent brings example questions. If one agent is clearly right, and the question has only one part, it gets the question. No model is called.
2. **A small model.** Otherwise the model splits the question into at most five steps, and says which step needs the answer of an earlier one.
3. **Checks.** A plan with an unknown agent isn't used. A step can only wait for earlier steps, so a plan can never go in circles.

A step starts the moment everything it needs is there. If one fails, only the steps that need it are left out.

## The ledger

Every model call goes through one function: routing, answers, retries and tests of new agents.

1. Work out the most the call is likely to cost.
2. Set that amount aside in three budgets at once: this question, this user, this tenant. If one has no room, nothing is set aside and the call isn't made.
3. Make the call.
4. Replace the amount with the real cost.

If the connection breaks before the answer comes, nobody knows whether the provider will charge for it. Shuntyard then counts the full amount. Money is kept in whole billionths of a dollar, so sums are exact.

## Tools and rights

A model can only name a tool and its arguments. The worker then checks:

- Is this tool given to this agent, and does the user have the role for it?
- Are the arguments complete, known and of the right type?
- Does the tool change something? Then a supervisor has to approve it first.

The user and plant come from the sign-in and go straight to the tool. If an argument makes no sense, the tool says so and the model can correct it. An empty result would look like an answer. I learned that one the hard way: during testing a wrong date format dropped a whole month from a total.

## Questions about data

The model doesn't write SQL. It picks a measure, such as downtime hours, and a grouping, such as month, from a short list. Code builds the query and always adds the user's plant. Fixed rules then pick the chart: months give a line, everything else gives bars. The chart goes straight to the screen.

## New agents

![How a new agent gets in](diagrams/new-agent.svg)

Interactive version: [docs/interactive/new-agent.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/new-agent.html)

A new agent is checked against the tests of every other agent. If it would take one of their questions, it is refused. Its own tests then run through the same queue and workers as real questions, with a budget of their own. Tools that change something only pretend to. The worker that finishes the last test decides.

## What was tested

- 69 tests, on SQLite and on PostgreSQL: budgets under 30 calls at once, crashes between steps, late writes from a dead worker, double approvals, one user trying to read another's questions
- The containers from end to end, with a worker killed while 60 questions were running
- Killing two of four workers in the middle of 640 questions
