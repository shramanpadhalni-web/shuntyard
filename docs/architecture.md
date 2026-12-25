# Architecture

![How the parts fit](diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/architecture.html)

There are four parts. The **API** takes questions and shows what is happening. The **gateway** lets other systems in. **Workers** do the work. **PostgreSQL** keeps everything that must survive. The first three are the same container image, started with a different word.

## The two doors

**People** sign in with the company login (OIDC). The API checks the signature, the issuer, the audience and the time of each token. Person, office and role come from there and from nowhere else.

**Other systems** go through the gateway. Each one has its own secret and signs the method, the path, the time, a number that is used once, and the body. So nobody can change a request or send it again. Each system has a list of what it may call, a limit per minute, and fixed rights. The gateway then gives the API a pass that is valid for one minute. It sends live events on as they come.

**Two open protocols** end at the same place. An MCP client can use `ask` and `result`, and another agent can send a task over A2A. Both are only another way to put a question into the queue, with the same sign-in and rights. [The mesh](mesh.md)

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

## Questions about figures

The model doesn't write SQL. A question becomes a small form, and code does the rest: the checks, the SQL, the rights, the sentence and the chart. The last form of a conversation is stored, and a follow-up changes it. [How that works](figures.md)

## Prompts and the provider's cache

What is the same for every question comes first: tools, then instructions. The date, the facts and the question come last. Providers can keep the first part ready, for five minutes or for an hour, at different prices. Every five minutes Shuntyard counts in the ledger how often that part was used in the last hour, and picks the cheapest: no cache, five minutes or an hour. A part that is too short for the provider is never marked. [Providers, prompts and regions](models.md)

## New agents

![How a new agent gets in](diagrams/new-agent.svg)

Interactive version: [docs/interactive/new-agent.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/new-agent.html)

A new agent is checked against the tests of every other agent. If it would take one of their questions, it is refused. Its own tests then run through the same queue and workers as real questions, with a budget of their own. Tools that change something only pretend to. The worker that finishes the last test decides.

A new version of an agent that is already in use then needs a second person and a trial with 10% of the conversations. [How that is decided](releases.md)

## Traces and numbers

Both are made from the saved record, not beside it. [What you see, and what is left out](observability.md)

## What was tested

[The levels, the load and what the tests found](testing.md)

- 491 tests in three levels, many of them on SQLite and on PostgreSQL: figures against hand-written SQL, follow-ups, rights, budgets under 30 calls at once, crashes between steps, late writes from a dead worker, double approvals, false and repeated signatures
- The containers from end to end: a follow-up answered by another worker, a worker killed while 60 questions were running, a repeated and a forged request at the gateway
- Killing two of four workers in the middle of 640 questions
- [272 new questions](evaluation.md) against the same model writing SQL
- The official MCP and A2A SDKs against Shuntyard, and the official MCP server against its client
- [Attacks](security.md) with a model that does what the attacker wants
