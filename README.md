# Shuntyard

**Ask your company's data a question in plain words, and get a number you can check. Behind it is a team of AI agents, and one place that decides who answers, what it may cost and who may see it.**

[![A question, a follow-up and a chart, without a model](docs/media/demo.gif)](docs/media/demo.mp4)

**[Watch the walkthrough, 6 minutes with chapters](docs/media/demo.mp4)** · [Try the demo](#try-it) · [From a question to a number](docs/figures.md) · [Architecture](docs/architecture.md) · [Watching it](docs/observability.md) · [Releases](docs/releases.md) · [Security](docs/security.md) · [How it was measured](docs/evaluation.md) · [Tests and load](docs/testing.md) · [Decisions](docs/decisions.md) · [Risks](docs/risks.md) · [One question, call by call](docs/worked-example.md) · [Models, prompts and regions](docs/models.md) · [The mesh, Agent Squad and n8n](docs/mesh.md) · [AWS, Azure and Google Cloud](docs/cloud.md)

**On this page:** [The problem](#the-problem) · [What it does](#what-shuntyard-does) · [Example](#a-short-talk) · [How a number is made](#how-a-number-is-made) · [Two agents](#one-question-two-agents) · [Adding an agent](#adding-an-agent) · [Who may see what](#who-may-see-what) · [Models](#any-model) · [Saving tokens](#saving-tokens) · [The mesh](#the-mesh) · [Agent Squad or n8n?](#agent-squad-n8n-or-this) · [Scaling](#scaling) · [Watching it](#watching-it) · [When a new version is worse](#when-a-new-version-is-worse) · [Under attack](#under-attack) · [Results](#results) · [Try it](#try-it) · [In your cloud](#in-your-cloud) · [Questions](#questions) · [Status](#status)

## The problem

Many tools let a language model write SQL and draw a chart from it. In a demo that looks great. In daily use, three things go wrong:

- **Wrong:** a wrong number comes in the same clean chart as a right one. Nobody notices.
- **Forgetful:** you ask about March, then "what about Fenwick?", and March is gone.
- **Leaky:** who may see which rows is written in a prompt, or an answer saved for the director is shown to somebody else.

## What Shuntyard does

In a railway yard, a shunter puts every wagon on the right track. Shuntyard does that with questions.

| | Usual setup | With Shuntyard |
|---|---|---|
| The SQL | written by the model | written by code. The model at most fills gaps in a small form |
| A follow-up | the chat is sent again, and the model guesses | the last form is kept, and only what you said is changed |
| The chart | picked by the model | picked by fixed rules, with the reason under it |
| Rights | in the prompt, or a filter added later | in every part of the SQL, taken from the sign-in |
| Add an agent | edit the router, restart, hope | send one file. It is tested, then goes live |
| Cost | read it on the bill | every model call is in a ledger, and money is set aside before the call |
| The model provider | built in | one line in the config: OpenAI, Azure OpenAI, Gemini, Vertex AI, Claude, Bedrock or your own server |
| A server dies | start again | another worker continues from the last saved step |
| A new version is worse | users tell you | it gets 10% of the conversations, and goes back by itself |
| Something is slow or wrong | read logs | open the timeline of that one answer |

## A short talk

The demo is an auto insurance agency. The agency, its people, carriers and numbers are invented. Dana, the director, asks:

| Dana asks | What happens | Model calls |
|---|---|---|
| How many policies did we sell in Marlow in March? | 72 | 0 |
| What about Fenwick? | 69. Still policies, still March, another city | 0 |
| by carrier | five bars, Tallpine Mutual first with 25 | 0 |
| compare with last year | the same bars next to March 2025: 25 against 21 | 0 |
| Premium in Riverside this year | asks back: Riverside is an office and also a city | 0 |

What is still in force is shown as small labels above the chart. If one is wrong, you click it away.

## How a number is made

![From a question to a number](docs/diagrams/figures.svg)

Interactive version: [docs/interactive/figures.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/figures.html)

1. **A word reader looks first.** It knows the measures, names and dates of your data. If it understands every word, it fills in the form by itself.
2. **A small model fills the gaps.** It only sees the names that can matter for this question, and it returns the form, never SQL or a number.
3. **Code checks the form.** Did the model leave out something you said, or add something you didn't? Then the form goes back with the reason.
4. **Code writes the SQL.** Two things that are counted in different tables are added up apart, so a policy with twelve payments is not counted twelve times.
5. **Fixed rules write the sentence and pick the chart.** Ask for a pie of conversion rates and you get bars, because rates don't add up to a whole. It tells you so.

If something doesn't exist or isn't allowed, it says that. Under every answer you can open the form, the SQL, the model calls and the cost. [More, with the real SQL](docs/figures.md)

## One question, two agents

> Which carrier had the highest loss ratio this year, and does it accept drivers under 25?

| | Agent | What it does |
|---|---|---|
| 1 | *router* | A small model splits the question |
| 2 | `figures` | Finds Marrowbay General with 59.4%. No model needed |
| 3 | `guide` | Had to wait for the carrier. Finds the rule on page 19 of the underwriting guide |

Three model calls, 1,432 tokens read, one answer, with the page it came from. Steps that don't need each other run at the same time. [Every call](docs/worked-example.md)

## Adding an agent

An agent is one file. This is a real one from the demo:

```yaml
name: complaints
description: Explains what to do when a customer complains, step by step and with the deadlines.
instructions: |
  You help staff with customer complaints. Always search the guide for complaints first.
tools: [search_guide]
examples:                       # teach the router
  - A customer is angry about the service, what now?
  - Where does a complaint about a claim go?
  # ... at least five
tests:                          # judge the agent
  - {ask: "How many days do we have to answer a complaint?", expect: [five]}
  # ... at least three
```

![How a new agent gets in](docs/diagrams/new-agent.svg)

Interactive version: [docs/interactive/new-agent.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/new-agent.html)

First it is compared with every other agent. If it would take their questions, it is refused, and you see which ones. Then it has to answer its own tests. Only then does it get real questions. A new version of an agent that is already in use has a [longer way](#when-a-new-version-is-worse). Nothing is restarted, and questions that are already running keep the version they started with.

## Who may see what

- **The model never says who is asking.** Person, office and role come from the sign-in. Maya is a producer and sees her own sales. If she asks for a colleague's, she gets a no, in words.
- **Saved answers are kept per meaning and per rights.** "Sales in 2025?" and "policies sold in 2025" are the same question, but Maya never gets the director's answer.
- **Changes wait for a person.** A renewal call list stops until a manager approves it. It is made once, even if a worker dies while making it.
- **Two doors.** People sign in with the company login (OIDC). Other systems go through the gateway: each request is signed, including its body, and works only once.

## Any model

An agent says `small` or `large`. The config says what that is: **OpenAI, Azure OpenAI, Gemini, Vertex AI, Claude, Amazon Bedrock,** or your own server. If one is down or full, another takes over.

- **Without a stored key** on Bedrock, Azure OpenAI and Vertex AI: the machine signs in as itself.
- **Data stays where it must.** A customer can have an area, such as the EU. A model outside it is never called for them, not even as a fallback.
- **Bedrock across regions (CRIS).** If a region is full, the next one gets the call at once. The recipe writes the exact rights, and a global profile needs a second yes.

![One model call on Amazon Bedrock, across regions](docs/diagrams/cris.svg)

Interactive version: [docs/interactive/cris.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/cris.html)

Each provider is tested against a stand-in, not yet a live account. [Providers and regions in detail](docs/models.md)

## Saving tokens

![How the fixed part of a prompt saves money](docs/diagrams/prompts.svg)

Interactive version: [docs/interactive/prompts.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/prompts.html)

1. **The best call is no call.** In the test below, 146 of 272 questions needed no model at all.
2. **Agents get only the history they need.** A question that makes sense alone gets none.
3. **Safe answers are used again,** until the data or the agent changes.
4. **Small model first.** The large one is tried once, when the small one gets stuck.
5. **The fixed part of a prompt comes first, so the provider can keep it ready.** That costs extra to store, so it only pays if the next question comes in time. Shuntyard looks at the ledger and picks:

| Questions per hour with the same instructions | Cheapest | Cost of that part, against no caching |
|---|---|---|
| fewer than 1 | don't store it | 100% |
| 5 | store it for 1 hour | 11% |
| 60 | store it for 1 hour | 10%, against 11% for 5 minutes |
| 85 or more | store it for 5 minutes | 10% |

This is calculated for questions that arrive at random, with these prices against normal input: reading 0.1, storing for 5 minutes 1.25, storing for 1 hour 2. Extra calls that only keep the store warm never came out cheaper, so there are none. OpenAI, Azure and Gemini store by themselves, so there it is enough that the beginning never changes. [More](docs/models.md#how-static-prompts-save-money)

## The mesh

![Shuntyard in an agentic mesh](docs/diagrams/mesh.svg)

Interactive version: [docs/interactive/mesh.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/mesh.html)

Agents and tools can live anywhere. Shuntyard uses them, and lets itself be used, over two open protocols: **MCP** for tools and **A2A** for agents. Whichever way a question comes in, it meets the same sign-in, rights and budgets. Whatever goes out is checked, paid for and traced in the same place.

- A tool on another server waits for a person, until you say that it only reads.
- An agent elsewhere gets the question, never the name of who asked.
- I checked it with the official SDKs of both protocols.

## Agent Squad, n8n or this?

| | Good at |
|---|---|
| [n8n](https://n8n.io) | connecting apps, with steps you draw. Hundreds of things Shuntyard can't do |
| [Agent Squad](https://github.com/2FastLabs/agent-squad), started at AWS Labs | building agents in code, and picking the right one |
| Shuntyard | answers about company data for many people: right, allowed, within a budget, and safe to change |

**They fit together.** Shuntyard uses Agent Squad as a library: one of its agents, or a whole team, can be a step in a plan. The example team writes customer letters, and each of its model calls has its own line in the ledger. n8n can ask Shuntyard over MCP or the API when a flow needs a number that has to be right. [The full comparison, with what each does better](docs/mesh.md#shuntyard-n8n-or-agent-squad)

## Scaling

![How the parts fit](docs/diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/architecture.html)

The API, the gateway and the workers keep nothing to themselves. The queue, every finished step, the last question, the ledger and the agents are in PostgreSQL. So you add workers when there is more to do, and it doesn't matter if one stops.

| Workers | Questions per second |
|---|---|
| 1 | 14.9 |
| 2 | 28.5 |
| 4 | 54.5 |
| 8 | 107.4 |

Then I killed two of four workers in the middle of 640 questions. **All 640 were finished, and each was answered once.** The 38 model calls that were cut off are in the ledger too, because a provider may still charge for them. This test used a stand-in model that takes one second per answer, so it measures Shuntyard and not a graphics card. It ran on one laptop.

## Watching it

Under every answer you see where the time went: the wait, the plan, each agent, each model call and the query. The same timeline goes out as an OpenTelemetry trace, without the question or the answer in it.

![The dashboard while a new version is on trial](docs/media/dashboard.png)

Everything is counted from the record that also makes a crash harmless. So a dead server loses no numbers, and nothing is counted twice. Seven alerts say what to do first, and they are tested like code. [More](docs/observability.md)

## When a new version is worse

Someone wants a faster guide and gives it a limit of 1.2 seconds. It passes all its tests. In daily use, it cuts off every long answer.

![A new version is approved, goes on trial, and is sent back](docs/media/trial.gif)

![Two ways into production, and the way back](docs/diagrams/promotion.svg)

Interactive version, for an agent: [docs/interactive/promotion.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/promotion.html)

A second person has to approve it, and then it gets 10% of the conversations. In one run, 5 of its first 15 answers were bad, and **it went back by itself**. The timeline shows the call that was cut off.

The evidence is looked at after every answer. With an ordinary test, that would send a version that is just good enough back in 21 of 100 trials. The method used here did it in 2. [The maths, and how a release gets to production](docs/releases.md)

## Under attack

In the tests, the model belongs to the attacker and does whatever it is told. 80 checks run on every release. They found five real faults, which are fixed now.

One thing gets through: a sentence planted in your own documents can change the wording of an answer. A small model followed it in 12 of 40 cases. It could not show other people's figures or change anything. [What was tried, what was found, what is open](docs/security.md)

## Results

100 new conversations with 272 questions. Two AI agents wrote them, with the SQL to check each one, and could not see the code. The set was sealed until the test, and I ran it once. All sides used the same small model, Qwen3.5 4B.

| | Model writes the SQL | Shuntyard v0.2 | Shuntyard now |
|---|---|---|---|
| Right, of 246 that can be answered | 90 (37%) | 162 (66%) | **185 (75%)** |
| Wrong without a warning, of all 272 | 144 | 85 | **32** |
| Answered without a model | 0 | 111 | **146** |
| Model calls | 335 | **331** | 694 |

![Share of questions answered right](docs/media/evaluation.svg)

**How to read this.** The gain over v0.2 is 9 points (95% interval 2 to 17). When the model is unsure, the answer now comes with a warning and the other way to read the question. That costs about twice the model calls. And 32 answers were still wrong without a word, so every answer shows its period, its filters and its SQL.

My first attempt scored 99% on practice questions and 75% on new ones. [That story, the maths and the limits](docs/evaluation.md)

## Try it

Windows x64. No install, no API key, no model.

1. Download `shuntyard-demo.exe` and `SHA256SUMS.txt` from the [latest release](../../releases/latest).
2. Check it, then run it:

```powershell
Get-FileHash .\shuntyard-demo.exe -Algorithm SHA256
.\shuntyard-demo.exe
```

Your browser opens the desk. Some things to try:

- Ask about policies, premium, claims, quotes or goals in your own words, then follow up with "by month" or "what about Fenwick?".
- Switch to Maya and ask the same again.
- Ask for a renewal call list, and approve it as Omar.
- Go to **Agents** and add `complaints` and `numbers`. One gets in, and one doesn't.
- There, also send a normal day of questions, add `guide_faster`, approve it, and send another day. Watch it go back.

There is no model inside the demo. Questions that the word reader understands work freely. Where a model is needed, replies recorded from a real one are played back, so there only the suggested questions work. The rest is really running: SQL, rights, ledger, approvals and the agent tests. The factory help desk from version 0.1 is still there: `.\shuntyard-demo.exe demo --pack factory`. The build is not code-signed, so Windows may ask you to confirm it.

## In your cloud

![Shuntyard on AWS](docs/diagrams/deploy-aws.svg)

Interactive version: [docs/interactive/deploy-aws.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-aws.html) · [the same on Google Cloud](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-gcp.html)

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| API, gateway, workers | ECS Fargate | Container Apps, no gateway yet | Cloud Run |
| State | RDS for PostgreSQL | Azure Database for PostgreSQL | Cloud SQL |
| Models without a key | Bedrock | Azure OpenAI | Vertex AI |
| More workers | when work piles up | when work piles up | when work piles up, once a minute |

There is a Terraform recipe for each, and one command takes an approved release there: check the signatures, copy the image, show the plan, apply it, ask a question, go back if there is no answer. The recipes pass `terraform validate` and their own tests. **They have not been deployed to a live account yet.** [How each one works](docs/cloud.md)

## Questions

**Why not let a strong model write the SQL?** It will be right more often. But when it is wrong, you still can't see it, and rights in generated SQL are hard to prove. A form with seven fields can be checked, and shown to the person who asked.

**What if my question doesn't fit the form?** Then it says so. The form knows measures, splits, filters, periods, comparisons, order and limits. It can't do forecasts or free statistics.

**How do I describe my own data?** In one YAML file: tables, how they are joined, measures, the words people use for them, and who may see which rows.

**Does it replace Agent Squad?** No. [Agent Squad](https://github.com/2FastLabs/agent-squad), the open-source framework that started at AWS Labs, gives you agents and a way to route between them. One of its agents, or a whole team, can be a step in a Shuntyard plan. Shuntyard adds tests before going live, budgets, a queue, recovery and approvals.

**Can a budget be passed?** Before each call the highest likely cost is set aside. If there is no room, the call isn't made, and you get what was finished so far. An Agent Squad agent that makes its own calls gets a fixed amount for the whole step. In a team built for Shuntyard, every call is checked by itself.

**Which models work?** OpenAI, Azure OpenAI, Gemini, Vertex AI, Claude, Amazon Bedrock, and any server with an OpenAI-style chat API. If a model is down, it is tried again, then the fallback model is used.

**Is the new part in the demo?** The demo shows the desk. It also answers over MCP and A2A at `/mcp` and `/a2a` with the token `demo-dana`, so you can point your own client at it. It has no provider keys.

## Status

**Works today:** the figures desk with follow-ups and charts, routing, plans with parallel steps, the ledger and budgets, agent tests and versions, approvals, recovery, saved answers, company login, the gateway, traces, dashboard and alerts, trials of new versions, signed releases, seven kinds of model provider, area rules, MCP and A2A in both directions, Agent Squad teams, the API and the screen, on PostgreSQL or SQLite.

**Not there yet:**

- Follow-ups in very loose language are the weakest part, as the results show.
- The word reader is made for English.
- The model providers in the cloud and the company login are tested against stand-ins, not live accounts.
- The cloud recipes are checked, but not yet run in a live account. The one for Azure has no gateway and no alarms yet.
- MCP and A2A send whole answers, not a stream. n8n itself has not been connected yet.
- Monitoring and the release steps have run on one machine, not with real users.
- No outside person has attacked it.
- Nothing deletes old runs yet.

## Source

The source is private. I'm happy to walk through it or give read access for a review. Contact via [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/).

All companies, people and data in the demos are invented. The text and media here are licensed under [CC BY-NC-ND 4.0](LICENSE).

---
Hem Chandra (Shraman) Padhalni · AI Practice Head · Forward deployed architect · Technology leadership
