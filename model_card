# Model Card: Auto Insurance Fraud Claim Scoring

**Team LexisNexis 1A** · Break Through Tech AI Studio, Fall 2026
Host company: LexisNexis Risk Solutions Group
Last updated: 2026-12-08

---

## What this is

A model that scores every incoming auto insurance claim on how likely it is to
be fraudulent, and ranks them so investigators start at the top.

It does not decide anything. It does not deny claims, flag people, or output a
yes or no. It produces an ordering, and a human reviews claims down that
ordering until they run out of time.

**The result in one line.** Reviewing the highest-scored 20% of 1996 claims
found 100 of the year's 213 frauds. Picking 20% at random would have found
about 43.

---

## How to read the numbers in this card

Four things come up repeatedly. Nothing else here needs a background in
statistics.

**Fraud caught in the top 20%.** Of all the fraud in the year, what share of it
was sitting in the claims we reviewed. If a year has 213 frauds and 100 of them
are in the reviewed pile, that is 46.9%. This is the number the whole project
is judged on, because it answers "how much fraud did we actually find."

**Precision.** The other direction. Of the claims we sent for review, what
share turned out to be fraud. 100 frauds out of 816 claims reviewed is 12.3%.
This is the number that tells investigators how much of their time is spent on
honest claims.

**PR-AUC.** A single score between 0 and 1 for how well the model orders the
whole year, not just the top of it. Guessing at random scores the same as the
fraud rate, which on 1996 is 0.0522. Higher is better. It is useful for
comparing models and useless for planning a workload, which is why both kinds
of number appear below.

**The 95% range.** Any single result could partly be luck, so we re-drew the
1996 claims at random 2,000 times and remeasured each time. The 95% range is
where the answer landed in all but the most extreme 5% of those re-draws. If a
range includes zero, the difference it describes could be chance.

---

## Limitations, read this first

These are listed before the results on purpose. Each one changes how the
headline number should be read.

### 1. It leans heavily on one column, and that column may be leakage

Leakage means the model is being given information it would not actually have
at the moment it scores a real claim. It makes results look better in testing
than they would be in use.

`Fault`, meaning who was found at fault for the accident, is by far the
strongest input. Remove it and the model finds 67 frauds instead of 100 in the
same 816 reviews, a drop from 46.9% to 31.5%. All 2,000 re-draws agree on the
direction.

The open question is **when `Fault` is recorded**. If the adjuster enters it
when the claim is first filed, the model is fine. If it is decided later,
during an investigation, then the model is being handed the answer to a
question it is supposed to be predicting, and 46.9% is optimistic.

The data cannot answer this. Someone at LexisNexis needs to confirm at which
step of claim handling the `Fault` field gets populated. Both numbers are
reported so that whichever answer comes back, the figure is already on the
table.

### 2. The fraud labels are partly a record of when investigations happened

Fraud nearly disappears from the data for blocks of months, and the blocks move
between years. October 1994 has 1 fraud case. October 1995 has 50. The
near-empty stretches run September to December 1994, April to August 1995,
January to March 1996, and December 1996.

A real seasonal pattern would land in the same months every year. A pattern
that moves is more likely a record of when the insurer's fraud unit was
resolving cases, with claims from the quiet stretches sitting in the data
marked not-fraud by default.

That means **some claims marked honest are probably fraud nobody checked**.
Every number in this card is measured against labels that undercount fraud, so
the model's true hit rate is probably lower than reported and the share of
flagged claims that are really fraud is probably higher. This is the single
biggest caveat on the whole project.

Both month columns were removed from the model because of it. Doing so improved
PR-AUC on the 1995 claims from 0.1002 to 0.1488, which was the largest single
improvement of the project.

### 3. Most flagged claims are honest

Precision in the flagged group is 12.3%. Roughly **7 of every 8 claims sent for
review turn out to be legitimate**.

That is normal for fraud work and it still beats the alternative, since picking
claims at random would find fraud in about 5.2% of them. But anyone planning
staffing around this should expect to open eight files to find one fraud, not
to receive a list of fraudsters.

### 4. A blank form field makes the model suspicious

70 of the 4,083 claims in 1996 have no age recorded for the policyholder. Those
claims get flagged at 35.7%, against 19.7% for everything else, and their real
fraud rate is 1.4%, roughly a quarter of the 5.3% average. The model is more
suspicious of them and the data says it should be less.

The cause is a duplicate. The dataset has a column for the policyholder's age
and a separate column for their age bracket, and all 320 rows with a blank age
fall in the "16 to 17" bracket. So one empty field sets two columns at once,
and the model reads it as two separate pieces of evidence. In the single
highest-scored claim of the entire test year, which is not fraud, those two
columns account for about 39% of why it ranked first.

In practical terms, about 25 of the 816 claims sent for review are there mainly
because a form field was left blank, and only 1 of those 70 claims is fraud.

This was found after the 1996 claims had already been scored, and was
deliberately not fixed. Changing the model after seeing the test results would
undo the point of holding those results back. It is the first thing to fix if
this work continues.

### 5. Fraud patterns shift from year to year

The fraud rate falls every year in this data: 6.66% in 1994, 5.79% in 1995,
5.22% in 1996. Performance fell with it. The same model caught about 54% of
1995's fraud in its top 20% and 46.9% of 1996's.

Some of that drop is expected, since 1995 was the year used to pick the model
and its number was always going to be slightly flattering. The rest is the
patterns genuinely changing. A model built on 1994 to 1996 should not be
assumed to still work on claims from a later year without being measured again.

This is also why review capacity is defined as "the top 800 claims" rather than
"every claim scoring above 0.3". A fixed score cutoff tuned to flag 20% of 1995
flags 24.3% of 1996, because the scores drift along with the fraud rate.

### 6. Fairness questions around sex and age

`Sex` is one of the 24 columns the model reads, and it is a protected
characteristic.

It does not appear to be earning its place. Removing it and rescoring 1996
moved fraud caught up by 2.8 points, from 46.9% to 49.8%, but the 95% range
runs from -2.3 to +6.6 points. Since that range includes zero, the honest
reading is that it makes no detectable difference. On the 1995 claims it went
the other way, costing 3.3 points. Across two years there is no consistent
benefit.

A protected characteristic that is not buying measurable performance is a
reasonable thing to remove, and there is a good case for doing so. That is a
policy decision for the business to make and record as one, not a tuning step
picked because the 1996 number happened to look slightly better without it.

Age appears twice, as an exact age and as an age bracket, and both are in the
model. **Nobody has checked whether the model flags claims at different rates
for men versus women, or for younger versus older policyholders.** That work
has not been done, so this card makes no claim either way about whether the
model is fair.

---

## How well it works

Measured on the 1996 claims, which the model never saw while it was being built
or chosen. 4,083 claims, 213 of them fraud, so 5.22% fraud overall. Reviewing
the top 20% means opening 816 claims.

Two baselines are shown alongside it. **Random review** means picking 816
claims out of a hat. **The lookup table** is a deliberately simple alternative:
six numbers, being the historical fraud rate for each combination of policy
type and who was at fault. A claims team could build it in an afternoon in a
spreadsheet, with no machine learning at all. It is the honest bar to clear,
because if the model cannot beat six numbers in a spreadsheet, it is not worth
maintaining.

| | Fraud caught in top 10% | Precision @10% | Fraud caught in top 20% | Precision @20% | PR-AUC |
|---|---|---|---|---|---|
| Random review | 10.0% (21 frauds) | 5.2% | 20.0% (43 frauds) | 5.2% | 0.0522 |
| Lookup table | 19.8% (42 frauds) | 10.4% | 40.1% (85 frauds) | 10.5% | 0.1031 |
| **This model** | **28.2% (60 frauds)** | **14.7%** | **47.3% (101 frauds)** | **12.3%** | **0.1317** |

The headline figure quoted elsewhere in the project, 46.9% and 100 of 213,
comes from a slightly different way of handling claims that tie on the same
score. The difference between the two is worth less than one claim.

**Against random review**, the model finds about 2.4 times as much fraud for
the same amount of work. We simulated 10,000 random draws of 816 claims and not
one of them matched it. The luckiest random draw found 31.5%.

**Against the lookup table** is the comparison that matters.

| Model minus lookup table | Gap | 95% range | Model ahead in |
|---|---|---|---|
| PR-AUC | +0.029 | +0.011 to +0.054 | 100% of re-draws |
| Fraud caught, top 10% | +8.3 points | +2.7 to +14.0 | 99.9% |
| Fraud caught, top 20% | +7.2 points | +0.8 to +15.2 | 98.4% |

The model beats the lookup table at both review sizes, finding 16 more frauds
in the same 816 reviews and 18 more in the top 408. None of the three ranges
include zero, so none of these gaps look like luck.

Worth saying plainly that the top-20% margin only just clears. With only 213
fraud cases to measure against, the range runs from +0.8 to +15.2 points, so
the result holds but it is not comfortable. The top-10% margin sits on firmer
ground.

**Why the model is worth the extra complexity** is that it ages better. The
lookup table is six fixed rates that go stale as fraud patterns move. Its
top-20% capture fell 9.1 points between 1995 and 1996, from 49.2% to 40.1%.
The model, reading 24 columns instead of 2, fell 6.5 points, from 53.8% to
47.3%.

---

## What drives it

To see which columns actually move a claim's score, we used SHAP, a method that
splits a single claim's score into a contribution from each column. Positive
means that column pushed the score up, negative means it pushed it down, and
all the contributions add back up to exactly the score the model gave.

One wrinkle worth explaining. The model cannot read text, so a column like car
make gets split into one yes/no column per brand, 19 of them. Left like that,
each brand looks unimportant on its own. The numbers below add those pieces
back together so "car make" counts once.

Measured across 100 randomly chosen 1996 claims:

| Column | How much it moves the score, on average |
|---|---|
| Fault | 0.0889 |
| Base policy type | 0.0629 |
| Vehicle category | 0.0461 |
| Day of week of the accident | 0.0384 |
| Car make | 0.0356 |
| Policyholder age | 0.0349 |

`Fault` moves the score about 1.4 times as much as the next column down. That
agrees with the test in limitation 1, where removing `Fault` cost 33 frauds,
even though the two methods have nothing in common. Two independent checks
pointing the same way is worth more than either on its own.

Nothing suspicious sits near the top. No month column, no policy number, no ID
of any kind. That is the specific check this kind of review exists to run,
because an ID number showing up as important would mean the model had found a
shortcut rather than a pattern.

**Individual claims can look nothing like the average.** In the highest-scored
true fraud of the test year, the biggest single contributor was a $500
deductible at +0.1813, and deductible does not make the top ten overall. In
that same claim, `Fault = Third Party` pushed the score **down**. The model
caught a fraud despite its strongest column arguing against it.

The clearest failure runs the other way. The lowest-scored real fraud in 1996
scored 0.0000, meaning all 500 of the model's internal decision trees voted not
fraud. The biggest reason was `BasePolicy = Liability` at -0.1122. Liability
claims run between 0.19% and 0.79% fraud in the training years, so the model
has effectively ruled the whole category out. It did not find that fraud
difficult. It could not see it at all.

---

## How it was built

**The model.** A random forest, which means 500 separate decision trees each
trained on a different random slice of the data, with the final score being the
average of their votes. It was set to treat fraud and non-fraud as equally
common while learning, so that the rare case does not get ignored, and the
trees were allowed to grow without a depth limit. 24 input columns.

**The data.** The Vehicle Insurance Claim Fraud Detection dataset from Kaggle.
15,420 claims from 1994 to 1996, of which 923 are fraud. Cleaning removed one
row (index 1516, which had a "0" where the day and month of the claim should
be, and was not a fraud case), corrected four misspelled car brands (Accura,
Nisson, Porche and Mecedes), and marked the 320 rows with a blank age rather
than inventing a number for them. That leaves 15,419 claims.

**The split.** By year, not at random. Train on 1994, check on 1995, test on
1996. Splitting rows at random would let the model learn from 1996 claims in
order to predict 1995 ones, which is not a situation that can happen in real
life and would make the results look better than they are. The final model was
rebuilt on 1994 and 1995 together before scoring 1996.

**Nine columns were left out, and why.**

| Column | Reason |
|---|---|
| `Month`, `MonthClaimed` | The label problem in limitation 2 |
| `PolicyType` | Policy type and vehicle category pasted together, so a duplicate of two columns already in the model |
| `PolicyNumber` | Runs in order by year, so it secretly encodes the date |
| `RepNumber` | Which of the 16 claims reps handled it. Fraud rates are flat across all 16, so nothing is lost |
| `NumberOfSuppliments` | Supporting documents accumulate after filing, so the final count is not known at the time a claim would be scored |
| `PoliceReportFiled`, `WitnessPresent`, `AddressChange_Claim` | Same timing worry as `Fault`, and it could not be confirmed from the data. Dropping all three cost about 0.001 PR-AUC, which was judged cheaper than the risk of leaving leakage in |

**The test year was scored once.** The model, its settings, the column list and
the review capacity were written down in `selection.md` and
`data/m2_task6_decision.json` before the 1996 claims were loaded, and nothing
was changed afterwards. The versions without `Fault` and without `Sex` were run
to answer the questions in this card, not to go back and re-pick the model.

1996 was also scored once in September, for a simple baseline model that
reached a PR-AUC of 0.0947. That run was not used to choose anything.

---

## What it should not be used for

- Deciding whether to pay or deny a claim. It orders a work queue, nothing more.
- Any decision about a person rather than a claim.
- Any conclusion about why fraud happens. The numbers above describe how the
  model behaves, not what causes someone to commit fraud.
- Use on live claims as it stands. At minimum the `Fault` timing question needs
  an answer from the business, and the blank-age problem needs fixing.

## If someone picks this up

In order:

1. **Confirm with LexisNexis at which point in claim handling the `Fault` field
   is filled in.** Everything else depends on the answer.
2. **Fix the blank-age double count.** Most likely the "age is missing" flag
   comes out, since the age bracket column already carries the same
   information.
3. **Decide about `Sex` as a policy question** and write the decision down.
4. **Test `VehicleAgeApprox`.** Vehicle age is currently stored as text
   brackets, which throws away the fact that 7 years is older than 3. A numeric
   version was built during the project but never tested.
5. **Ask whether `PoliceReportFiled`, `WitnessPresent` and `AddressChange_Claim`
   are recorded when a claim is filed.** If they are, all three go back in and
   the results change.
6. **Run a fairness check**, comparing how often the model flags claims across
   sex and age groups. Nobody has done this.

## Where everything is

| | |
|---|---|
| The locked choices, written before testing | `selection.md`, `data/m2_task6_decision.json` |
| The 1996 test run | `notebooks/LexisNexis1A-M3-Task2.ipynb` |
| The baseline comparison | `notebooks/LexisNexis1A_M3_Task3.ipynb` |
| The SHAP work behind "what drives it" | `notebooks/LexisNexis1A_M3_Task4.ipynb` |
| What every column in the data means | `data/data_dictionary.md` |
