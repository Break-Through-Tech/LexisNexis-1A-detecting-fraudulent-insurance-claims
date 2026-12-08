# Model Selection

Written before the 1996 test year was scored. Nothing below was changed after
1996 was loaded.

Last updated 2026-12-08, to set the review capacity to 20% and to record the
open question about `Fault`. Neither change touches the model or the feature
list.

---

## Review capacity

**Primary: investigators review the top 20% of claims.**
**Secondary: the top 10% is reported alongside it.**

Results are reported at these two cutoffs, not as recall at a 0.5 probability
threshold. At a 6% fraud rate almost nothing crosses 0.5, so that threshold
tells you about where a model happens to place its probabilities rather than
how well it ranks claims.

How the number was arrived at:

- M2 Task 6 recommended 10%, because that was the only cutoff where the
  forest's advantage over the lookup-table baseline held up under resampling.
- Stephanie set it to 20% on 2026-12-01, on the grounds that review capacity is
  how many claims investigators can realistically work and should be set
  independently of how the model performs. Reviewing 20% also catches more
  fraud in total.
- Both are reported. 20% is the headline, 10% sits next to it, since that is
  where the forest is most clearly worth having over the baseline.

`data/m2_task6_decision.json` originally recorded 0.10 and was updated to match.
The original recommendation is kept inside that file so the change is visible
rather than silent.

## Model

Random forest (`RandomForestClassifier`), fully grown, with class weights:

| Setting | Value |
|---|---|
| `n_estimators` | 500 |
| `class_weight` | "balanced" |
| `max_depth` | None (no depth limit) |
| `min_samples_leaf` | 1 (no leaf limit) |
| `random_state` | 42 |

Chosen in M2 Task 6 over tuned gradient boosting, two logistic regressions, a
tuned random forest, and a six-row lookup table. Gradient boosting had the
better PR-AUC on 1995, 0.1901 against 0.1556, but that advantage did not appear
at either review capacity. It orders the whole year better without putting more
fraud at the top of the list, and the top of the list is the only part anyone
reviews.

**On the seed.** Across seeds 0 to 9 on 1995 the forest's top-20% capture runs
49.7% to 53.5% and PR-AUC runs 0.1491 to 0.1580. Seed 42 sits at the top of
that range. The range is the fairer description of a typical forest, and it
should be reported that way rather than quoting seed 42 alone.

## Features (24 columns)

Source of truth: `data/model_features.json`. Nothing reads this list from here.

| | | |
|---|---|---|
| 1. WeekOfMonth | 9. NumberOfCars | 17. BasePolicy |
| 2. DayOfWeek | 10. AccidentArea | 18. Deductible |
| 3. WeekOfMonthClaimed | 11. Fault | 19. DriverRating |
| 4. DayOfWeekClaimed | 12. Sex | 20. AgentType |
| 5. Make | 13. MaritalStatus | 21. Days_Policy_Accident |
| 6. VehicleCategory | 14. Age | 22. Days_Policy_Claim |
| 7. VehiclePrice | 15. Age_missing | 23. PastNumberOfClaims |
| 8. AgeOfVehicle | 16. AgeOfPolicyHolder | 24. ClaimLagMonths |

## Open question on `Fault`

Flagged after the mock presentation. It is recorded here rather than acted on,
because changing the feature set after seeing 1996 would undo the point of a
held-out test.

`Fault` is the model's single strongest input. Removing it drops top-20%
capture on 1996 from 46.9% to 31.5%, which is 33 fewer frauds found in the same
816 reviews, and every bootstrap resample agrees on the direction.

The question is whether `Fault` is known when a claim is filed or only decided
later during an investigation. If it is decided later, the model is using
information it would not have at scoring time, and the 46.9% is optimistic.
The data cannot answer this, so it has to come from the host company.

Both numbers are reported, with and without `Fault`. Whichever answer comes
back, the number to use is already on the table rather than something we would
have to go and generate afterwards.

## What is locked and what is not

**Locked.** The model, its settings, the 24 feature columns, and the training
split (1994 + 1995 for the final fit, 1996 scored once).

**Not locked, and reported for discussion only.** The variants without `Fault`,
without `Sex`, and without both. These exist to answer the leakage and fairness
questions. They are not candidates to re-pick the model from after seeing 1996.

If the team decides to drop `Sex`, that is a policy decision to be recorded as
one, not a tuning step chosen because the 1996 number happened to be slightly
higher without it.
