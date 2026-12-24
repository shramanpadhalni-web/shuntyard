# Shuntyard

**Many AI agents, one place that decides who answers, what it may cost, and what happens when something breaks.**

[![One question, three agents, every token on the screen](docs/media/demo.gif)](docs/media/demo.mp4)

**[Watch the 3¾ minute walkthrough](docs/media/demo.mp4)** · [Try the demo](#try-it) · [Architecture](docs/architecture.md) · [One question, call by call](docs/worked-example.md) · [AWS, Azure and Google Cloud](docs/cloud.md)

**On this page:** [The problem](#the-problem) · [What it does](#what-shuntyard-does) · [Example](#one-question-three-agents) · [Adding an agent](#adding-an-agent) · [Saving tokens](#saving-tokens) · [Scaling](#scaling) · [Who may do what](#who-may-do-what) · [Try it](#try-it) · [Numbers](#numbers) · [Questions](#questions) · [Status](#status)

## The problem

One AI agent is easy to build. The trouble starts with the fifth one, and with the first hundred users.

- **Adding:** a new agent starts taking questions that another agent already answered well.
- **Paying:** nobody knows what a question costs until the bill comes.
- **Growing:** a server stops halfway, and the work is lost, or done twice.

## What Shuntyard does

In a railway yard, a shunter puts every wagon on the right track. Shuntyard does that with questions. It sits between your users and your agents.

| | Usual setup | With Shuntyard |
|---|---|---|
| Add an agent | edit the router, restart, hope | send one file; it is tested, then goes live |
| Cost | read it on the bill | every model call is in a ledger, and money is set aside before the call |
| A question for three agents | one after the other | those that can, run at the same time |
| A server dies | start again | another worker continues from the last saved step |
| An agent wants to change something | it does | it stops and waits for a person |

It works with [Agent Squad](https://github.com/2FastLabs/agent-squad), the open-source framework that started at AWS Labs. An Agent Squad agent can be one step in a Shuntyard plan.

## One question, three agents

The demo is a help desk for a made-up factory. Ana works at plant north and asks:

> The P-204 press shows E-41. What does it mean, do we have the part, and which repair times are free on 2026-12-28?

No single agent knows all of that. This is what happens:

| | Agent | What it does |
|---|---|---|
| 1 | *router* | A small model splits the question into three |
| 2 | `manuals` | Finds that E-41 is low hydraulic pressure, and that seal kit SK-88 may be needed |
| 2 | `planner` | At the same moment, finds four free repair times |
| 3 | `parts` | Had to wait for the part number. Finds three SK-88 in stock at plant north |

Seven model calls, 4,249 tokens, one answer. [Every call, with what was sent](docs/worked-example.md)

## Adding an agent

An agent is one file. This is a real one from the demo:

```yaml
name: warranty
description: Knows until when each machine is under warranty and who pays for a repair.
instructions: |
  You answer warranty questions. Always look the machine up.
  Say the last warranty day, and whether the warranty is still valid today.
tools: [warranty_until]
examples:                       # teach the router
  - Is the P-204 still under warranty?
  - When does the warranty of the conveyor end?
  # ... at least five
tests:                          # judge the agent
  - {ask: "Does the K-12 still have warranty?", expect: ["2025"]}
  # ... at least three
```

![How a new agent gets in](docs/diagrams/new-agent.svg)

Interactive version: [docs/interactive/new-agent.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/new-agent.html)

First it is compared with every other agent. If it would take their questions, it is refused, and you see which ones. Then it has to answer its own tests. Only then does it get real questions. Nothing is restarted, and questions that are already running keep the version they started with.

## Saving tokens

1. **Easy questions are routed for free.** Word rules pick the agent when one is clearly right. If the rules picked wrong, the agent hands the question back and a small model decides.
2. **Agents get only the history they need.** A question that makes sense alone gets none.
3. **Safe answers are used again,** but only for people with the same rights, and only until the agent or its data changes.
4. **Small model first.** The large one is tried once, when the small one gets stuck.
5. **Charts cost nothing.** The model picks what to measure, code writes the SQL, and fixed rules draw the chart.

I measured this with 32 questions that I kept apart from all tuning, asked to a real model:

| | Savings off | Savings on |
|---|---|---|
| Right answers | 31 of 32 | **32 of 32** |
| Tokens sent to the model | 67,961 | **49,453** (27% less) |
| Model calls | 105 | **94** |
| Cost at example prices | $0.0037 | **$0.0028** (25% less) |

Most of it came from the history. The free word rules routed 9 of the 32 questions, but on their own they saved nothing: with only them switched on, one question went to the large model and the total cost went up. That is why I measure each step and not just the end result.

## Scaling

![How the parts fit](docs/diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/architecture.html)

The API and the workers keep nothing to themselves. The queue, every finished step, the ledger and the agents are in PostgreSQL. So you add workers when there is more to do, and it doesn't matter if one stops.

| Workers | Questions per second |
|---|---|
| 1 | 14.8 |
| 2 | 27.9 |
| 4 | 57.0 |
| 8 | 105.5 |

Then I killed two of four workers in the middle of 640 questions. **All 640 were finished, and each was answered once.** The 41 model calls that were cut off are in the ledger too, because a provider may still charge for them.

## Who may do what

- **The model never says who is asking.** The user, plant and role come from the sign-in, and the tools apply them in code. Ana can't get the figures of plant south, however she asks.
- **Changes wait for a person.** A booking stops until a supervisor approves it. No worker is held while it waits.
- **Changes happen once.** If a worker dies while booking, the next one doesn't book again.
- **No answer without looking it up.** An agent that has tools must use one before it answers.

## Try it

Windows x64. No install, no API key, no model.

1. Download `shuntyard-demo.exe` and `SHA256SUMS.txt` from the [latest release](../../releases/latest).
2. Check it, then run it:

```powershell
Get-FileHash .\shuntyard-demo.exe -Algorithm SHA256
.\shuntyard-demo.exe
```

Your browser opens the help desk. Click the suggested questions, approve the booking, then go to **Agents** and add `warranty` and `stockroom`. One gets in, and one doesn't.

The model's answers in the demo were recorded from a real model, so only the suggested questions work. Everything else is really running: routing, rights, ledger, approvals and the agent tests. The build is not code-signed, so Windows may ask you to confirm it.

## Numbers

| What was measured | Result |
|---|---|
| Questions kept apart from tuning | 32 of 32 right, 32 of 32 sent to the right agents |
| Tokens, savings on against off | 27% fewer |
| 8 workers against 1 | 7.1 times the questions |
| Two of four workers killed | 640 of 640 finished, 0 answered twice |
| Ledger against budgets, after the crash | equal to the last digit |

**How to read them.** The answers came from Qwen3.5 4B on one laptop, and "right" means the answer contains the facts I had written down before. 32 questions about one made-up factory are enough to compare on with off. They don't tell you how your own questions will do. The scaling test used a stand-in model that takes one second per answer, so it measures Shuntyard and not a graphics card. Everything ran on one machine.

## In your cloud

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| API and workers | ECS Fargate | Container Apps | Cloud Run |
| State | RDS for PostgreSQL | Azure Database for PostgreSQL | Cloud SQL |
| Keys | Secrets Manager | Key Vault | Secret Manager |
| More workers when | work piles up | work piles up | you set the number |

There is a Terraform recipe for each. They pass `terraform validate` and their own tests. **They have not been deployed to a live account yet.** [Diagrams and details](docs/cloud.md)

## Questions

**Why not one big agent with all the tools?** For a few tools, do that. It gets harder when different teams own different parts, when people have different rights, and when each part needs its own tests.

**Does it replace Agent Squad?** No. Agent Squad gives you agents and a way to route between them. Shuntyard adds what you need to run many of them for many people: tests before going live, budgets, a queue, recovery and approvals.

**Can a budget be passed?** Before each call the highest likely cost is set aside. If there is no room, the call isn't made, and you get what was finished so far. An Agent Squad agent makes its own calls, so there a fixed amount is set aside for the whole step.

**Which models work?** Any with an OpenAI-style chat API: the large providers, a gateway, or a model on your own machine. My [agent-gateway-rs](https://github.com/shramanpadhalni-web/agent-gateway-rs) can sit in between.

**What happens when a model is down?** It is tried again, then the fallback model is used. An agent that still fails doesn't stop the others, and the answer says what is missing.

## Status

**Works today:** routing, plans with parallel steps, the ledger and budgets, agent tests, versions and switches, approvals, recovery, saved answers, the data agent, the API and the screen, on PostgreSQL or SQLite.

**Not there yet:**

- Sign-in uses fixed tokens. A company login (OIDC) has to be added.
- Agent tests check that the right facts are in the answer. They don't judge style or tone.
- The word rules are made for English.
- Nothing deletes old runs yet.
- The cloud recipes are checked, but not yet run in a live account.

## Source

The source is private. I'm happy to walk through it or give read access for a review. Contact via [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/).

The factory, its people and its data are invented. The text and media here are licensed under [CC BY-NC-ND 4.0](LICENSE).

---
Hem Chandra (Shraman) Padhalni · AI Practice Head · Forward deployed architect · Technology leadership
