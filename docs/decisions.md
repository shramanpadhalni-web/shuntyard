# Decisions

Each one with what it costs and when I would look at it again.

## One database is the queue, the record and the ledger

Taking a request, counting it against a company and setting money aside belong together. In two systems, one of them can be right and the other wrong. In one PostgreSQL, it is a single transaction, and a crash leaves nothing to compare by hand.

**The price.** Workers have to ask for work, and the database is the one part that doesn't grow by adding more. The load test shows it: the polling and the locked row of a company are today's limit.

**Again when:** now, in a small way. PostgreSQL can wake the workers itself, and the lock can be shorter. Neither needs a second system.

## A worker owns a request for 15 seconds, with a number

A worker that doesn't answer may be dead or only slow. So it has to renew its claim every 5 seconds, and each claim has a higher number. If a slow worker wakes up after another one took over, its number is old and its writes are refused.

**The price.** Up to 15 seconds until somebody takes over, and a model call that was running is paid twice.

## Money is set aside before a model is called

If thirty calls check a budget at the same time, all thirty see the same free money. So the most a call can cost is reserved first and settled afterwards, for the request, the person and the company at once. There is a single way to a model, so no new feature can forget it.

**The price.** Two more transactions for each call. A call may be refused although its real cost would have fitted.

## A model fills in a form, it never writes SQL

A wrong number looks just like a right one. I built both ways and measured them with the same small model on 246 questions that can be answered: 185 right with the form, 90 right when the model wrote the SQL. [How it was measured](evaluation.md)

**The price.** Only what is described can be asked, and a new measure needs an entry in that description.

## Code reads first, a model second

Every word understood? Then no model is needed. In the sealed test that was true for 146 of 272 questions.

**The price.** 24 of the 32 silent mistakes came from this reader: it knew each word and still misread the question. This is the weakest point today. It also reads English only.

**Again when:** before a second language.

## A change waits for a person, and carries a key

A model can be talked into things. So a tool that changes something is marked by the configuration, never by the tool or the model. The request waits, holds no worker, and survives restarts. When it runs, it has a key that stays the same on a repeat.

**The price.** "Exactly once" is only true if the tool respects that key.

## Traces come from the saved record

If each process reports what it does while it does it, the trace has a hole exactly where one died. Here they are made from the record afterwards, so they are complete.

**The price.** A request that is still running is not in the traces yet. The timeline in the desk shows it.

## The evidence decides about a new version

A new version of an agent gets 10% of the conversations. After each answer, a sequential test asks how much better "worse than allowed" explains what was seen. It may be looked at after every answer. An ordinary test may not: in 2,000 simulated trials, looking each time sent back a fine version in 24% of the cases instead of 2.3%.

**The price.** A version that is only a little worse is rarely caught. And it can only count mistakes that somebody noticed.

## One image, two keys

The image is built once. One key signs that it was tested, another one that a person approved it. Production checks both.

**The price.** Keys to look after. In a company they belong into a key service.

## The same SQL on two databases

The demo needs no server, because it runs on SQLite. Production uses PostgreSQL.

**The price.** Only what both can do. And tests on SQLite prove nothing about locks: all faults of that kind showed up on PostgreSQL only, so the tests start one.

## Other systems come through a gateway of their own

A website has no person who signs in. Its requests are signed, can't be repeated and may only call what is on its list. The gateway gives them a pass for one minute, so the secrets of partners never lie where the agents run.

**The price.** One more process and two more transactions.
