# How the score was measured

A score only means something if you know how it could be wrong. This page shows the test, the maths and the parts that didn't work.

![Share of questions answered right](media/evaluation.svg)

## The result

100 new conversations with 272 questions, 246 of which can be answered from the data. All three systems used the same small model, Qwen3.5 4B, and the same judge.

| | Model writes the SQL | Shuntyard v0.2 | Shuntyard, new |
|---|---|---|---|
| Right, of 246 | 90 (36.6%) | 162 (65.9%) | **185 (75.2%)** |
| Wrong without a warning, of 272 | 144 | 85 | **32** |
| Wrong, but with a warning | 0 | 0 | 40 |
| Right, but with a warning | 0 | 0 | 33 |
| Answered without a model | 0 | 111 | **146** |
| Model calls | 335 | 331 | 694 |

26 questions can't be answered from the data. The new version said no to 13 and answered the other 13 with a warning. None went out as if it were fine.

The warnings have a price: about twice as many model calls, and 33 good answers that carry a warning they didn't need.

## The rules of the test

1. **The writers never saw the code.** Two AI agents wrote the questions, with a hand-checkable SQL query as the answer to each. They saw the tables and the list of measures, and nothing else.
2. **The set was sealed.** Its checksum was stored before the test, and it was not opened while the code was being changed.
3. **The plan came first.** What counts as the result, which tests are used and when a run may be repeated were written down before opening.
4. **One run.** After that the questions are used up, and only good for practice.

## The first attempt failed, and why that matters

On practice questions the new code reached 119 of 120. Then I opened the first sealed set of 50 conversations:

| | Practice | Sealed |
|---|---|---|
| New code, first version | 99.2% | **74.6%** |
| v0.2 | | 67.7% |

So most of the gain on practice was the code getting used to those questions. The gain over v0.2 was 6.9 points with p = 0.25, which is not proof of anything.

The errors led to one real design fault. After a question was declined, the router retold the next one in its own words and lost half of it. I fixed that and some gaps in the reading of periods and names, then had a second set written, twice as large, because 50 conversations can't settle a difference of 7 points. The table at the top is that second set.

## The maths

**A conversation is the unit, not a question.** If the first answer is wrong, the follow-ups often are too. Counting them as separate proof would make the result look surer than it is.

For each conversation $c$, take the difference in right answers between two systems, $d_c$. If the systems were equally good, each $d_c$ could just as well have the opposite sign. So flip the signs at random, many times, and see how often the total is at least as large as the real one:

$$p = P\left(\left|\sum_c s_c\, d_c\right| \ge \left|\sum_c d_c\right|\right), \qquad s_c = \pm 1$$

| Compared with | Gain | 95% interval | p, by conversation | p, by question |
|---|---|---|---|---|
| v0.2 | +9.3 points | +2.0 to +16.9 | 0.018 | 0.0004 |
| Model writes the SQL | +38.6 points | +27.8 to +48.9 | below 0.0001 | below 0.0001 |

The last column is the exact McNemar test, which treats every question as separate. It looks 40 times surer. The stricter one is the one to quote. The intervals come from drawing whole conversations again, 20,000 times.

**Knowing when it is unsure.** If the model had to read a question, it is read four more times with some randomness. Let $a$ be the share of those readings that mean the same as the first one. The answer gets a warning if $a < 0.75$, or if the question has a word that nobody here knows.

| Answers | Wrong |
|---|---|
| Without a warning, 184 | 17.4% |
| With a warning, 73 | 54.8% |

A warning means about three times the risk. Answers without one were wrong in 32 of 184 cases. If each were separate, the true rate would be below 22.6% with 95% confidence.

## What this does not show

- **A quarter of the answers still aren't right.** That is why each one shows its period, its filters and its SQL.
- **24 of the 32 silent errors came from the word reader, not from the model.** It knew every word and still misread the question. The warning only covers questions that a model had to read, so this is the next thing to fix.
- **A larger model didn't help much.** On the first sealed set, Qwen3.5 9B got 99 of 130 right, against 97 for the 4B. With the 9B, the model that writes SQL got 47. I have not tested the large hosted models.
- **The questions were written by AI agents,** about invented data. Real people will ask other things.
- **The judge is strict.** An answer that compares the same dates of two years is marked wrong if the reference compares whole years.
- **The judge changed once,** before the second set was opened: a comparison of two periods may be shown in one row instead of two. It applies to all three systems.
- **17 short follow-ups were not unique,** such as a plain "by office". The same words had occurred in older sets. None of the first questions had.
- **I don't compare speed here,** because the systems didn't run under the same load.
