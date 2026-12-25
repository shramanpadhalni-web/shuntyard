# Tests and load

## Levels

| Level | Tests | What it proves |
|---|---|---|
| Unit | 185 | each rule by itself |
| Integration | 280 | the parts together, on SQLite and PostgreSQL: crashes, budgets, rights, protocols and 80 attack checks |
| System | 26 | the containers from outside, over HTTP, also while parts are killed |
| Load | 3 profiles | right answers in time, with many people |

On top of that: the rules of the three cloud setups, every alert, and [412 questions that must not get worse](evaluation.md). A release runs all of this in about four minutes. How the answers were measured is on [its own page](evaluation.md).

## Load

25 December 2026, on one laptop: one API process, three workers, one gateway and PostgreSQL. The replies of the model are recorded, so this measures the service and not a model. **Each answer is checked**, not only counted.

**60 people for 60 seconds, all of one company:**

| Question | Answers | 95 of 100 within | Wrong |
|---|---|---|---|
| A figure | 939 | 0.21 s | 0 |
| Two agents, with a model | 79 | 3.1 s | 0 |

The three seconds are the recorded time of the model.

**More and more people:**

| People | Answers a second | Figures, 95 of 100 within | Wrong |
|---|---|---|---|
| 50 | 15 | 0.32 s | 0 |
| 100 | 29 | 0.23 s | 0 |
| 150 | 45 | 1.65 s | 0 |
| 200 | 41 | 3.68 s | 0 |

The limit is about 150 busy people. Then the single API process is busy asking the database for news for every viewer, and the answers come later. They were still right. Repeats with 200 people gave 2.3 to 4.1 seconds, so take it as a rough number.

## What the new tests found

Seven faults, each fixed and each with a test that fails without the fix:

| Fault | What happened |
|---|---|
| Two people used the same request key | the question of the second one was lost |
| The database was restarted | the next requests failed, one for each old connection |
| A machine vanished in the middle of a transaction | nobody of that company could ask anything until the network gave up |
| A company's row was locked for a moment | a worker took this for "no work". With 60 people, 1 in 20 figures took 4 seconds instead of 0.2 |
| A new agent killed its worker during its test | it stayed in testing for ever |
| An underscore in a company's name | a new limit also changed that of another company |
| Quiet connections were closed after 5 seconds | now and then a request was lost, seen once in 905 |

## Not tested

A live cloud account, several API processes, a month of operation, and an attack by an outside person.
