# The mesh: agents and tools from anywhere, one set of rules

In a company, agents end up in many places: one team uses Agent Squad, another has a tool server, a partner has an agent of their own. An agentic mesh lets them work together. The open question is who checks rights, money and data on the way. In Shuntyard it is one place, for everything that comes in and everything that goes out.

![Shuntyard in an agentic mesh](diagrams/mesh.svg)

Interactive version: [docs/interactive/mesh.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/mesh.html)

## Two open protocols, in both directions

| | Shuntyard uses others | Others use Shuntyard |
|---|---|---|
| **MCP**, for tools | a tool on another server looks to an agent like one of ours | `ask` and `result`, for any assistant or editor that speaks MCP |
| **A2A**, for agents | an agent elsewhere is a step in a plan | a public card, and tasks you can send, follow and cancel |

It speaks the current versions, MCP `2026-07-28` and A2A `1.0`, and also the older MCP with a handshake. **The official SDKs of both projects were used to check it,** in both roles for MCP and as the caller for A2A.

## The rules on the way out

- **Only what you name.** Servers, tools and agents are listed in the config. Nothing is found on the net and trusted.
- **A foreign tool waits for a person,** until your config says that it only reads. What the other side says about itself doesn't count. It could say anything.
- **A tool that changed can be shut out.** You can pin a tool to what it was when you looked at it. If its description or its fields change later, it is left out.
- **They never learn who asked.** A tool gets its arguments, an agent the question and the facts it needs. No name, no office.
- **An agent elsewhere has a price,** which is set aside before it is asked, like for a model. It also has an area, like a model.
- **What comes back is data.** It never counts as an instruction, and it is cut at a sensible length.

## The rules on the way in

Every door has the same sign-in, the same rights, the same queue and the same budget. There is no tool to approve something. A change that comes in over MCP or A2A still waits for a person. A message that arrives twice is one task. A web page from an unknown address is refused, even with a valid sign-in.

**Two Shuntyards, one question.** In one test, a factory asks an insurance agency, over A2A:

| The factory asks | The agency answers |
|---|---|
| How many policies did we sell in March? | Policies sold in Mar 2026: 71 policies. |
| Premium of Tom Okafor this year | You can only see figures for producer Maya Lind. |

The factory signs in at the agency as Maya, a producer. So the second question gets a no, and the factory can't do anything about it.

## With Agent Squad

[Agent Squad](https://github.com/2FastLabs/agent-squad) is an open-source framework that started at AWS Labs. It gives you agents of many kinds and a classifier that picks one. Shuntyard uses it as a library, in three ways:

1. **Any Agent Squad agent can be a step in a plan.** It makes its own calls, so a fixed amount is set aside for it.
2. **A whole team can be one agent.** The example writes letters to customers. Three Agent Squad agents, for renewals, missed payments and claims, and its classifier between them. Every model call inside the team goes through Shuntyard. So each one has its own line in the ledger, the data rule holds, and the team runs on any provider in the config.
3. **Free rules in front of the classifier.** If the request is clear, no model is asked who should answer.

With a real small model, the team wrote eight letters I had made up. All eight came from the right writer, four without a routing call. That is a check that it works, not a measurement of quality.

One detail that matters if you build on it: Agent Squad's `route_request` turns an error into a normal-looking answer. "Over budget" would then be sent as the reply. The team here calls the two steps underneath, so an error stays an error.

## Shuntyard, n8n or Agent Squad?

They do different jobs, and they fit together. Checked against the official n8n documentation on 24 December 2026. n8n moves fast, so look again before you decide.

| | n8n | Agent Squad | Shuntyard |
|---|---|---|---|
| **Made for** | connecting apps, with steps you draw | building agents in code, and picking one | questions to company data by many people, with proof |
| **Who builds with it** | nearly anybody | a developer | a developer once, then one file per agent |
| **Ready-made links to other apps** | **very many. The clear winner here** | few | MCP servers, and what you write |
| **A person approves one tool call** | yes | you build it | yes, and it is done once, even after a crash |
| **Limit in money** | for its new agents: per session and per month, in preview | you build it | per question, person and tenant, set aside before the call |
| **Who may see which rows** | you build it in the flow | you build it | from the sign-in, in every query |
| **Figures** | your choice: a query you wrote, or one from a model | you build it | code writes the SQL, a model at most fills in a form |
| **Tests before going live** | evaluations with a data set, the full version in paid plans | you build it | always. An agent also may not take questions from another |
| **A new version is worse** | you go back | you go back | it gets 10% first, and goes back by itself |
| **Many at once** | workers with Redis | inside your own program | workers with only PostgreSQL |
| **MCP** | both ways | uses MCP tools | both ways |
| **A2A** | I found nothing in its documentation | you build it | both ways |

**Take n8n** if the job is "when a mail comes in, put it into the CRM and tell the team". Shuntyard can't do that, and doesn't try.

**Take both** if a step in such a flow needs a figure or an answer that has to be right and allowed. n8n can call Shuntyard as an MCP server or over its API. I have not tried that with a running n8n yet, only with the official MCP client.

**Take Agent Squad alone** if you write one program with a few agents, and you don't need a queue, budgets or rights.
