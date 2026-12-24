# Running Shuntyard on AWS, Azure and Google Cloud

**Where this stands:** the containers are tested end to end on a local machine. Each Terraform recipe passes `terraform validate` and its own tests against mock providers. None of them has been deployed to a live account yet, so expect some adjustment the first time.

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| API | Fargate, 2 tasks | Container App, 2 to 10 | Cloud Run, 1 to 10 |
| Workers | Fargate, 2 to 50 | Container App, 2 to 50 | Cloud Run worker pool, the number you set |
| Workers scale on | waiting and running questions per worker | the same, read from the database | by hand, using `/api/load` |
| Database | RDS, two zones | Flexible Server, two zones | Cloud SQL, regional |
| Keys | Secrets Manager | Key Vault | Secret Manager |
| Entry | internal load balancer | internal ingress | internal traffic only |

## Why not scale on CPU

A worker sends a question to a model and waits. It can be full while its CPU does almost nothing. So the recipes count the work itself: questions that are waiting or running, divided by the number of workers. When that goes above 70% of what a worker can hold, a worker is added.

When a worker has to go, it takes nothing new and finishes what it has. If it doesn't get the time, another one takes over.

## The rules every recipe has to keep

The tests that come with each recipe fail if one of these stops being true.

- Only workers can read the model key. The API can't.
- There is no public entry to the API.
- The database is private.

## AWS

![Shuntyard on AWS](diagrams/deploy-aws.svg)

Interactive version: [docs/interactive/deploy-aws.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-aws.html)

The API writes the load to its log in a format that CloudWatch turns into a metric. The running code needs no AWS rights of its own.

## Azure

![Shuntyard on Azure](diagrams/deploy-azure.svg)

Interactive version: [docs/interactive/deploy-azure.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-azure.html)

Container Apps asks the database how much work there is. Each part has its own identity, and gets access secret by secret, not to the whole vault.

## Google Cloud

![Shuntyard on Google Cloud](diagrams/deploy-gcp.svg)

Interactive version: [docs/interactive/deploy-gcp.html](https://shramanpadhalni-web.github.io/shuntyard/docs/interactive/deploy-gcp.html)

Google checks who is calling before Shuntyard sees the request. The worker pool doesn't grow by itself in this recipe.

## What you bring

A network with private subnets, a container registry, a certificate where the cloud needs one, the config file as a secret, and a key for your model provider.
