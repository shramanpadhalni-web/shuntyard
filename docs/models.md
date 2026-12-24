# Models, static prompts and regions

An agent never names a provider. Its file says `small` or `large`, and the config says what that is today. So you can move from one provider to another without touching an agent, and one can stand in for the other.

**Where this stands:** each format, sign-in and error is tested against stand-ins that check what is sent. The signature for AWS is compared with the one Amazon's own library makes. Real answers so far come from a model on my own machine. No live account of a cloud provider has been used yet.

## The providers

| Kind | What it is | Sign-in without a stored key | What is special |
|---|---|---|---|
| `openai` | OpenAI | no, a key | the newer names for limits, no temperature, a key that brings equal prompts together |
| `azure` | Azure OpenAI | yes, the identity of the container | your own address |
| `gemini` | Gemini API | no, a key | signs its tool calls and gets the signature back |
| `vertex` | Gemini on Vertex AI | yes, the service account | regions you name, tried in order |
| `claude` | Claude API | no, a key | says how long to keep a prompt, reads and writes are counted apart |
| `bedrock` | Amazon Bedrock | yes, the role of the task | cross-region profiles, and also says how long to keep a prompt |
| `compatible` | your own server, such as vLLM or llama.cpp, or a company gateway | if you like | the plain chat format |

```yaml
models:
  small: {kind: bedrock, id: eu.vendor.small-model, regions: [eu-west-1, eu-central-1], usd_in: 0.25, usd_cached: 0.025, usd_write: 0.31, usd_write_long: 0.50, usd_out: 1.25, fallback: other}
  other: {kind: azure, id: my-deployment, url: "https://NAME.openai.azure.com/openai/v1", area: eu, usd_in: 0.30, usd_cached: 0.03, usd_out: 1.20}
tenants:
  larkfield: {month_usd: 500, area: eu}
```

The names and prices here are examples.

If a provider is down, the call is tried again, then the fallback gets it. If the line is cut in the middle, nobody knows whether the provider will charge for it. Then the call isn't repeated there, and its full price is counted.

## How static prompts save money

![How the fixed part of a prompt saves money](diagrams/prompts.svg)

Interactive version: [docs/interactive/prompts.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/prompts.html)

A prompt has a part that never changes, the tools and the instructions, and a part that is new each time: the date, the facts and the question. Providers can keep the beginning of a prompt ready and charge about a tenth for reading it again. That only works if the beginning is the same down to the last character. So:

1. **The fixed part is written once,** in the agent's file. It goes out in the same order every time.
2. **Nothing that changes may stand in front of it.** Even the date comes after the mark. One date at the top of a prompt would make every day, or every minute, a new prompt.
3. **The way to keep it depends on the provider.** Bedrock and Claude want a mark and a time: five minutes or an hour. OpenAI, Azure and Gemini do it by themselves, so there it is enough to keep the beginning the same.
4. **Storing costs extra, so it has to pay.** Every five minutes Shuntyard counts in its ledger how many questions used these instructions in the last hour, and picks the cheapest of three: don't store, five minutes, an hour.

| Questions per hour with the same instructions | Cheapest | Cost of that part, against no caching |
|---|---|---|
| fewer than 1 | don't store it | 100% |
| 5 | store it for 1 hour | 11% |
| 60 | store it for 1 hour | 10%, against 11% for 5 minutes |
| 85 or more | store it for 5 minutes | 10% |

This is calculated, for questions that arrive at random and with these prices against normal input: reading 0.1, storing for 5 minutes 1.25, storing for 1 hour 2. **A common trick is to send small calls just to keep the store warm.** I worked that out too. It never came out cheaper, so there are none.

A start that is too short for the provider isn't marked. And the best prompt is the one that isn't sent: in the test, 146 of 272 questions needed no model.

## Across regions on Amazon Bedrock

![One model call on Amazon Bedrock, across regions](diagrams/cris.svg)

Interactive version: [docs/interactive/cris.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/cris.html)

Bedrock can compute a call in another region than the one you ask. AWS calls it cross-region inference, or CRIS. You use it by calling a profile instead of a model:

| Profile | Where your text may go |
|---|---|
| `us.` `eu.` `apac.` and so on | regions of that area |
| `global.` | any commercial region of AWS. About 10% cheaper |

**You can't see the switch in the answer.** AWS decides behind the address you call. If your log shows only one region, that doesn't mean it isn't working. The region that did the work is in CloudTrail, as `inferenceRegion`. Shuntyard's trace shows the region it asked.

What Shuntyard adds:

- **A rule for where text may go.** A tenant can have an area. A model outside it is never called for this tenant, not as a fallback either, and not in the tests of a new agent. A model whose area nobody stated counts as outside. If the config says `eu` and the profile is `global.`, it doesn't start.
- **The next region at once.** A profile helps with a full region, but the limit belongs to your account and the region you ask. If that one says "too many requests" or breaks, the next region in your list gets the call without waiting. After five failures in a row, a region rests for 20 seconds.
- **It counts the limit the way Bedrock does.** Before the call, the question plus the longest possible answer is taken from the limit. After it, what wasn't used is given back. Text read from the prompt store doesn't count. So a high maximum for answers can make you hit the limit with little real use.
- **Rights for exactly this.** The AWS recipe writes the policy from the list of models. This is the part people get wrong:

```text
eu. profile      the profile, in each region you call
                 + the model, in EVERY region the profile may use, only through that profile
global. profile  the profile, only in your region
                 + the model in your region, only through that profile
                 + the model with NO region in its name, only through that profile
```

The recipe refuses a global profile until you say yes a second time, and it adds a rule that denies all others.
