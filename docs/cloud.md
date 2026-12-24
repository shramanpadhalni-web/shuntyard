# Running Shuntyard on AWS, Azure and Google Cloud

**Where this stands:** the containers are tested end to end on a local machine. Each Terraform recipe passes `terraform validate` and its own tests against mock providers. None of them has been deployed to a live account yet, so expect some adjustment the first time. The tests run in every release.

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| API | Fargate, 2 tasks | Container App, 2 to 10 | Cloud Run, 1 to 10 |
| Gateway for other systems | Fargate, 2 tasks | not in the recipe yet | Cloud Run, 1 to 10 |
| Workers | Fargate, 2 to 50 | Container App, 2 to 50 | Cloud Run worker pool, 2 to 50 |
| Workers scale on | waiting and running questions per worker | the same, read from the database | the same, set by a small job every minute |
| Models without a stored key | Bedrock, by role | Azure OpenAI, by identity | Vertex AI, by service account |
| A bad version | is rolled back by ECS | stays, you go back | stays, the pipeline goes back |
| Alarms | 4 | not in the recipe yet | 2 |
| Database | RDS, two zones | Flexible Server, two zones | Cloud SQL, regional |
| Keys | Secrets Manager | Key Vault | Secret Manager |
| Entry | internal load balancer | internal ingress | internal traffic only |

## Why not scale on CPU

A worker sends a question to a model and waits. It can be full while its CPU does almost nothing. So the recipes count the work itself: questions that are waiting or running, divided by the number of workers. When that goes above 70% of what a worker can hold, a worker is added.

When a worker has to go, it takes nothing new and finishes what it has. If it doesn't get the time, another one takes over.

## The rules every recipe has to keep

The tests that come with each recipe fail if one of these stops being true.

- Only workers can call a model, by key or by role. The API and the gateway can't.
- The secrets of other systems stay in the gateway.
- On AWS, workers may call the models you listed, through their profile, and nothing else. A profile that leaves the area needs a second yes.
- There is no public entry to the API.
- The database is private.

## AWS

![Shuntyard on AWS](diagrams/deploy-aws.svg)

Interactive version: [docs/interactive/deploy-aws.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-aws.html)

**Follow one question.** It comes in through the internal load balancer. The API checks the login and puts the question into PostgreSQL. A free worker takes it, works out the steps, and signs each call to Bedrock with the role of its task. No key is stored anywhere. Bedrock computes it in one of the regions of the profile. The worker saves each step, and the answer goes back as a live event.

**Another system** comes in on port 8443. The gateway checks the signature and that the request wasn't used before, then calls the API by a name that only exists inside the network.

- The API writes the load to its log in a format that CloudWatch turns into a metric, and Auto Scaling follows that.
- Four alarms: a question waits too long, the API answers with errors, the disk gets full, Bedrock turns calls away. If no news comes from the queue, that is an alarm too.
- The rights for Bedrock are made from your list of models. [What they look like, and why](models.md#across-regions-on-amazon-bedrock)

## Azure

![Shuntyard on Azure](diagrams/deploy-azure.svg)

Interactive version: [docs/interactive/deploy-azure.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-azure.html)

Container Apps asks the database how much work there is. Each part has its own identity, and gets access secret by secret, not to the whole vault. If you name an Azure OpenAI resource, the workers call it with their identity.

## Google Cloud

![Shuntyard on Google Cloud](diagrams/deploy-gcp.svg)

Interactive version: [docs/interactive/deploy-gcp.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-gcp.html)

**Two sign-ins, one after the other.** Google checks who is calling before Shuntyard sees the request. Then Shuntyard checks its own login. The gateway shows Google its own service account when it calls the API.

**The workers.** A Cloud Run worker pool doesn't scale by itself. So a scheduler starts a tiny job every minute. It reads the queue and sets the number: up at once, because people wait, and down slowly, because the next wave often comes soon. It may change this one pool and nothing else. If the job fails, there is an alarm. For load that jumps within seconds, set the lowest number higher.

**Models.** With Vertex AI, the worker's own account is enough, so there is no key. If the first region is full, the next one you named gets the call.

## From the pipeline to the cloud

```text
python deploy/pipeline.py cloud <digest> --to deploy/aws --image <registry>/shuntyard --vars my.tfvars
```

1. The signature, the evidence and the approval of this digest are checked.
2. The image is copied to your registry together with its signatures, and checked again there. It is never built a second time.
3. Terraform makes a plan. Without `--yes`, it stops here and shows it.
4. If the plan would delete something, such as a database, it stops, also with `--yes`.
5. The plan is applied, and the new version is asked a question.
6. If it doesn't answer, the digest from before comes back.

I ran these steps with the real tools, from one registry to another on my machine, with a tiny Terraform file instead of a cloud. The way back is tested with stand-ins. The steps before it, up to staging, run for real in every release. [How a release is made](releases.md)

## What you bring

A network with private subnets, a container registry, a certificate where the cloud needs one, the config file as a secret, and a model provider: a key, or the cloud's own models.
