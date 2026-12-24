# Seeing what the agents do

![What you see is what was saved](diagrams/watching.svg)

Interactive version: [docs/interactive/watching.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/watching.html)

## One source

Most systems do the work and report on it in two different places. When a server dies, the two stop agreeing.

Shuntyard already saves every step, every model call and every price, because that is how another worker can continue after a crash. Traces and numbers are made from that same record. So:

- **A crash loses no numbers.** The worker that takes over counts the request.
- **Each request is counted once.** The count and the mark "counted" are written in one transaction. In the test, 8 threads count 40 requests at the same time and the sum is 40.
- **The monitoring may be down.** Requests go on, and their traces are sent when it is back. Sending one twice does no harm, because the same step always gets the same id.

## One question, as a timeline

Under every answer the desk shows where the time went: the wait for a worker, the plan, each agent, each model call, each tool and the query. The same timeline goes out as an OpenTelemetry trace, so it can be read by any product that speaks it. If a request comes through the gateway, the trace starts there. If the caller sent its own trace id, it is kept.

**What is not in it:** the question, the answer and what was handed to a tool. A trace names agents, tools and models, and holds times, token counts, prices and errors. A test puts a secret in each of those places and looks for it in what is sent.

## The dashboard

![The dashboard while a new version is on trial](media/dashboard.png)

Answers, failures, waiting time, cost for 100 answers, warnings, what people called wrong, bad answers for each version, and the evidence in a running trial. The numbers are in Prometheus format, behind their own token.

## The alerts

Each one says what to do first.

| Alert | When | First step |
|---|---|---|
| Answers fail | more than 5% in 10 minutes | open a failed request, switch off the agent that stands out |
| Answers are slow | 1 in 20 takes over 20 seconds | waiting time means more workers, model time means the provider |
| Queue is stuck | a request waits over 30 seconds | workers first, then the database |
| Cost jumps | three times the usual, and over $1 an hour | see which agent. Budgets still hold |
| Many warnings | an agent is unsure about half of its questions | read them. New words belong in the data description |
| A version was sent back | once | nothing is broken. Look at the bad answers |
| No numbers | 2 minutes | without them, no other alert can fire |

The alerts are tested like code: a healthy hour has to stay quiet, and a bad one has to raise them. The first version of the cost alert failed that test, because on the first day everything is three times the usual.

## Not there yet

- It runs next to the demo setup on one machine. It has not watched a system with real users.
- An alert is raised, but not sent to a phone or a chat. That depends on what a company uses.
- The traces keep every request. For a lot of traffic you would keep the failed and slow ones and a sample of the rest.
