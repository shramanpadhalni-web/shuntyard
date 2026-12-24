# Getting into production, and back out

![Two ways into production, and the way back](diagrams/promotion.svg)

Interactive version, for an agent: [docs/interactive/promotion.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/promotion.html)

An agent system changes in two ways. The program changes with a release. An agent is one file, and it changes while everything runs. Most trouble comes from the second one, because a small edit in a prompt looks harmless.

## A new version of an agent

1. **It answers its own tests,** and it may not take questions from other agents.
2. **A second person approves it.** Never the one who wrote it.
3. **It gets 10% of the conversations.** A conversation keeps its version from start to end.
4. **After every answer the evidence is looked at.** It goes live, or it goes back by itself.

An answer is bad if it failed, if there was a fault on the way, or if a person said it was wrong. The version on trial gets no saved answers. Otherwise one good answer would be counted many times.

### An example that happened

Someone wants a faster guide and sets a limit of 1.2 seconds. It looks sensible, and all three tests pass. What nobody saw is that long lists take 1.6 seconds.

| | |
|---|---|
| Tests before the trial | 3 of 3 right |
| On trial | 5 of 15 answers bad |
| Allowed, measured on the old version | 6.0% |
| Evidence that it is worse | 53, and 20 is enough |
| What happened | it went back by itself, and the timeline shows the call that was cut off |

You can play this in the demo: go to **Agents**, send a normal day, add `guide_faster` and approve it. Which conversations get the new version is chance, so your numbers will differ a little.

### The maths

The obvious way is an ordinary test at 5%, looked at after every answer. That is wrong. Someone who looks often enough will see a fine version look bad at some point, by chance alone.

Let $q$ be the highest share of bad answers that is allowed. It is set before the trial, from the old version: the upper end of its 95% interval, plus 5 points. After $n$ answers with $k$ bad ones, compare every worse rate $p$ with $q$ and take the average:

$$E_n = \frac{1}{|G|}\sum_{p \in G} \frac{p^k (1-p)^{n-k}}{q^k (1-q)^{n-k}}, \qquad G \subset (q, 1)$$

If the version is allowed, $E_n$ is expected to be at most 1 at every moment. Ville's inequality then says that the chance that it *ever* reaches 20 is at most 1 in 20. So you may look after every answer, and stop whenever you like. The same with all rates below $q$ gives the evidence that a version is fine.

2,000 simulated trials for each row, with up to 300 answers and $q$ = 9.5%:

| True share of bad answers | Sent back, ordinary test | Sent back, this one | Half were caught within |
|---|---|---|---|
| 4%, fine | 0.3% | 0.2% | |
| 9.5%, just allowed | **20.7%** | **2.1%** | |
| 12%, a little worse | 61.4% | 9.6% | |
| 20%, twice as bad | 100% | 98.4% | 77 answers |
| 30%, broken | 100% | 100% | 19 answers |

The price is in the third row: something only a little worse is rarely caught in a trial. After 500 answers without a decision, a person is asked.

**What it assumes:** that answers fail independently of each other. If the same person asks the same failing question ten times, that counts as ten. And it only sees answers that fail or that people report. A wrong answer nobody notices is found by the [question score](evaluation.md), not here.

## A release of the program

One command, the same on a laptop and in CI. This is a real run on a laptop. On a GitHub runner, everything up to "ready" takes about 3 minutes:

| Step | Time | Result |
|---|---|---|
| Tests, on SQLite and PostgreSQL | 38 s | 246 passed |
| Attacks | 25 s | 80 passed |
| 412 questions without a model | 4 s | not worse than the last release |
| Alert rules | 1 s | each fires when it should, and only then |
| Secrets in the whole history | 2 s | none |
| Known holes | 1 s | 0 in 62 packages |
| Parts list, signature | 3 s | signed together with the evidence |
| Staging, whole story | 35 s | 12 checks. One worker is killed in the middle, and all 60 questions still finish |
| **From commit to "ready"** | **about 80 s** | many steps run at the same time |
| A second person approves | | with another key |
| Production | 4 s | the first question is answered |

- **Built once.** The image is named by its checksum, and that same image goes to staging and to production. It is built from the commit, not from the open folder.
- **Every part is pinned** by checksum, the base image too.
- **Two keys.** One signs what was built and its evidence. The other signs the approval. Production checks both, for exactly this image.
- **The first question decides.** Production is asked one before anyone else. If the answer doesn't come, the version before takes over.

A stop that was never tried is only a hope. So there is a drill, and each of these has to be refused:

| Tried | Result |
|---|---|
| An image that nobody signed | stopped: no valid signature |
| Signed, but not approved | stopped: no valid approval |
| The author approves alone | stopped |
| Signed and approved, but it doesn't work | the version before answers again |

The gate also stopped me. The first image had 53 serious known holes from its base system, none with a fix. A smaller base brought that down to 4, all with a fix, and the pipeline refused the release until they were in. Now it has none.

## Not there yet

- In CI it stops at "ready". Approval and production have only run on a laptop.
- Staging and production are two separate setups on one machine. The same steps have not run against a cloud account yet.
- Production is replaced in one go. Only agents get a small share first.
- Going back changes the program, not the data. Every change to the tables so far only adds, so the version before can still read them.
