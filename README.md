# Detecting Fraudulent Auto Insurance Claims

**Reviewing the highest-risk 20% of 1996 claims finds 100 of that year's 213
frauds.** Picking the same number of claims at random finds about 43, and a
two-column lookup table anyone could build in a spreadsheet finds 85.

Break Through Tech AI Studio, Fall 2026 · Host company: LexisNexis Risk
Solutions Group

---

## 👥 Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| Vraj Parikh | `@parikhv04` | Feature leakage audit, feature engineering, project coordination |
| Ayaan | `@` | Model explainability, boosting models |
| Aryan | `@Aryan158048` | Random forest development and tuning, lookup-table baseline |
| Keyah | `@keyahraje` | Exploratory data analysis, model comparison, model card |
| Everest Ibewuike | `@Everestii` | Data cleaning, notebook review across all milestones, final test run, SHAP analysis, documentation |
| Sean | `@` | Dataset acquisition, data cleaning, locked model specification |

## 🎯 Project Highlights

- Built a random forest that ranks auto insurance claims by fraud risk, so a
  review team works the highest-risk claims first instead of picking at random.
- On a completely held-out test year, reviewing the top 20% of claims found
  **46.9% of all fraud**, which is 100 of 213 cases in 816 reviews, roughly
  **2.4 times** what random review would find.
- Beat a deliberately simple two-column baseline by **7.2 percentage points**,
  a difference that holds up in 98.4% of 2,000 bootstrap re-draws, and beat
  logistic regression on the same 24 columns by 12 fraud cases.
- Found that two of the dataset's columns, the accident month and the claim
  month, record **when investigations happened rather than when fraud
  happened**. Removing them was the single largest improvement of the project,
  worth more than the entire difference between model types.
- Found that claims with a **blank age field** get flagged at nearly twice the
  rate of other claims while being roughly four times less likely to be fraud,
  a data-entry artifact that costs about 3% of the review budget.
- Documented every limitation, including a column that may be leakage, in a
  [model card](model_card.md) written for a reader who did not build the model.

## 👩🏽‍💻 Setup and Installation

Everything runs in Google Colab, which is what the team used, and no local
setup is needed.

**Option 1, Colab, recommended.** Open any notebook from `notebooks/` in Colab.
The first cell clones this repository, so the data comes with it. Run top to
bottom.

```python
!git clone -q https://github.com/Break-Through-Tech/LexisNexis-1A-detecting-fraudulent-insurance-claims.git
%cd LexisNexis-1A-detecting-fraudulent-insurance-claims
```

**Option 2, locally.**

```bash
git clone https://github.com/Break-Through-Tech/LexisNexis-1A-detecting-fraudulent-insurance-claims.git
cd LexisNexis-1A-detecting-fraudulent-insurance-claims
pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn shap
jupyter notebook
```

The dataset is already in `data/`, so nothing needs downloading. It originally
came from the Vehicle Insurance Claim Fraud Detection dataset on Kaggle.

Every model uses `random_state=42`, so results are deterministic. The numbers
printed by the notebooks should match the numbers in this README and in the
model card exactly.

### What is in this repository

| Path | What it is |
|---|---|
| [`selection.md`](selection.md) | The model, its settings and its columns, written down before the test year was scored |
| [`model_card.md`](model_card.md) | What the model does, how well it works, and everywhere it breaks |
| `data/data_dictionary.md` | What every column in the dataset means |
| `data/m2_task6_decision.json` | The same locked choices, machine-readable |
| `data/fraud_oracle.csv` | The original download |
| `data/fraud_oracle_cleaned.csv` | After cleaning |
| `data/fraud_oracle_engineered.csv` | What every modelling notebook actually loads |
| `data/model_features.json` | The 24 columns the model is allowed to see |
| `notebooks/` | The work, in milestone order |

The notebooks read in three stages. **Milestone 1** gets the data and sets a
baseline: loading and reviewing the dataset, cleaning it, auditing for leakage,
exploring it, and a first logistic regression to beat. **Milestone 2** picks a
model: feature engineering, class imbalance methods, random forests, gradient
boosting and tuning, then a comparison that chose the winner. **Milestone 3**
proves it:

| Notebook | What it answers |
|---|---|
| M3 Task 2 | How does the locked model do on 1996, and what happens without `Fault` or `Sex` |
| M3 Task 3 | Could a six-number lookup table do just as well |
| M3 Task 4 | Which columns drive the score, and why did these three specific claims score the way they did |

## 🏗️ Project Overview

AI Studio BTT Challenge Project, built over three milestones from 
September to December 2026 by a team
of students working with a Challenge Advisor from the host company.

The host company is **LexisNexis Risk Solutions Group**, which provides data
and analytics to the insurance industry.

**The problem.** An insurer receives far more claims than it has investigators.
Every claim that gets investigated costs staff time and delays payment to the
claimant, and every claim that does not get investigated is a chance for fraud
to go through. Reviewing everything is impossible and reviewing at random wastes
most of the effort.

**The objective.** Build a model that scores each claim on how likely it is to
be fraud and ranks them, so investigators spend their limited time on the
claims most likely to be worth opening. The model decides nothing. It produces
an ordering and a person works down it.

**Why it matters.** Getting the ordering right pulls in two directions at once.
Catching more fraud reduces losses that eventually reach honest customers
through premiums. Flagging fewer honest claims means fewer people waiting on
money they are owed after an accident. A ranking that is better than random
improves both at the same time, which is why the measure used throughout this
project is how much fraud is found inside a realistic review budget rather than
raw accuracy.

## 📊 Data Exploration

**The dataset.** Vehicle Insurance Claim Fraud Detection, from Kaggle. A single
CSV of 15,420 auto insurance claims from 1994 to 1996, with 33 columns covering
the policy, the policyholder, the vehicle and the incident. 923 claims are
labelled fraud, so **6% of the data is the class we care about**. Most columns
are categorical, and several that represent numbers (vehicle age, policy age,
past claims) are stored as text brackets like "more than 7" rather than values.

**Cleaning.** One row, index 1516, had a "0" where the day and month of the
claim should be, and was dropped, leaving 15,419. Four car brands were
misspelled in the source (Accura, Nisson, Porche, Mecedes) and were corrected,
with the brand count staying at 19 before and after to confirm nothing was
merged by accident. 320 rows record an age of 0, which is a placeholder for
"not recorded" rather than a real age; those were blanked and marked with a
flag rather than filled with an invented number.

**What exploration turned up.**

*Fraud is extremely concentrated.* Almost all of it sits in two combinations:
policy-holder-at-fault claims on All Perils or Collision cover. When the third
party is at fault, fraud is rare whatever the policy. This single observation
became the baseline that every model had to beat.

*The month columns are a trap.* Fraud nearly disappears for blocks of months,
and the blocks move between years. October 1994 has 1 fraud case and October
1995 has 50. A real season would land in the same months every year, so this
looks like a record of when the fraud unit was resolving cases rather than
anything about the claims. Removing both month columns improved validation
PR-AUC from 0.1002 to 0.1488, the largest single gain of the project. It also
means **the labels themselves undercount fraud**, which is the project's
biggest caveat.

*The policy number encodes time.* `PolicyNumber` runs in order by year and
correlates with the year at 0.937, so a model given it can read the calendar
off an ID. It was removed.

*Two age columns disagree.* The exact age and the age bracket contradict each
other on roughly 45% of rows, and the data cannot say which is right.

*Fraud rates drift downward every year*, from 6.66% in 1994 to 5.79% in 1995 to
5.22% in 1996, which is why performance was expected to fall on the test year
and why review capacity is defined as "the top N claims" rather than a fixed
score cutoff.

**Assumptions and challenges.** The largest assumption is that every column in
the feature set is known at the moment a claim is filed. For four columns this
could not be confirmed from the data alone, and three of them were removed as a
precaution. The fourth, `Fault`, was kept because removing it costs a third of
the model's performance, and it remains an open question for the host company.

Charts live in the notebooks. `data/m3_task4_shap_importance.png` shows what
drives the model.

### Exploratory Data Visualizations

![Labeled fraud prevalence by year](data/eda_fraud_by_year.png)

**Figure 1.** Observed fraud prevalence decreased from
6.66% in 1994 to 5.22% in 1996, illustrating changes
in the dataset over time and motivating chronological
validation.

![Monthly fraud counts across years](data/eda_monthly_fraud.png)

**Figure 2.** Monthly fraud counts vary substantially
across years. October recorded 1 labeled fraud case
in 1994, 50 in 1995, and 19 in 1996. These inconsistent
patterns suggest that month variables may capture
investigation timing rather than stable fraud seasonality.

*Source: data/fraud_oracle_cleaned.csv
(15,419 claims after preprocessing).*

## 🧠 Model Development

**Models compared**, all on 1994 for training and 1995 for validation:

| Approach | Why it was tried |
|---|---|
| Lookup table (policy type × fault) | The simplest credible alternative, six numbers, no machine learning. The bar to beat |
| Logistic regression | A straight-line model, interpretable, the starting baseline |
| Logistic regression, class weighted | To test whether rebalancing helps on rare-class data |
| Random forest, tuned | Grid search over depth and leaf size |
| Random forest, 500 trees, fully grown | No depth or leaf limit, class weighted |
| Gradient boosting, default and tuned | Trees built in sequence, each correcting the last |

**Handling the class imbalance.** With only 6% fraud, both class weighting and
SMOTE were tested. Neither meaningfully improved the *ranking* of claims, which
is what matters here. They shift where a probability cutoff lands, and this
project does not use a probability cutoff.

**Feature selection.** The 24 inputs came out of a leakage audit in Milestone 1
and feature testing in Milestone 2. Nine columns were excluded, each for a
stated reason recorded in [`model_card.md`](model_card.md). The final list
lives in `data/model_features.json`, and every notebook reads it from there so
that no two notebooks can drift onto different feature sets.

**Tuning.** `GridSearchCV` with preprocessing inside the pipeline, so imputation
and encoding refit on each fold rather than leaking across them. Worth
recording honestly: the tuned random forest scored *worse* on validation than
the untuned one. The cause is that cross-validation shuffles the 1994 claims
randomly, so settings that win on a random slice of one year do not
necessarily win on the next year.

**Training setup.** Split by year, not at random. Train on 1994 (6,141 claims),
validate on 1995 (5,195), test on 1996 (4,083). Splitting rows at random would
let a model learn from 1996 claims in order to predict 1995 ones, which cannot
happen in real life and makes results look better than they are. The final
model was refit on 1994 and 1995 combined (11,336 claims) before scoring 1996.

**Evaluation.** The primary measure is the share of a year's fraud found inside
the top 20% of claims by score, because that is the question a review team
actually asks. The top 10% is reported alongside it. PR-AUC, precision, recall
and F1 are reported as supporting measures. Accuracy is not used: a model that
says "not fraud" every time scores about 95% accurate and catches nothing.

**The test year was scored once.** Every choice was written to
[`selection.md`](selection.md) and `data/m2_task6_decision.json` before the 1996
claims were loaded, and nothing was changed afterwards.

## 📈 Results & Key Findings

On 1996, which the model never saw during training or selection. 4,083 claims,
213 fraud. Reviewing the top 20% means opening 816 claims.

| | Fraud caught, top 20% | Frauds found | Precision | Fraud caught, top 10% | PR-AUC |
|---|---|---|---|---|---|
| Random review | 20.0% | 43 | 5.2% | 10.0% | 0.0522 |
| Lookup table, 2 columns | 40.1% | 85 | 10.5% | 19.8% | 0.1031 |
| Logistic regression, 24 columns | 41.3% | 88 | 10.8% | 20.7% | 0.1118 |
| **Random forest, 24 columns** | **46.9%** | **100** | **12.3%** | **28.2%** | **0.1317** |

**Against random review**, the model finds about 2.4 times as much fraud for
the same work. Across 10,000 simulated random draws of 816 claims, none matched
it; the luckiest found 31.5%.

**Against the lookup table**, which is the comparison that matters, the model is
ahead by 7.2 points at the top 20% and 8.3 points at the top 10%. Neither 95%
range includes zero. The 20% margin runs +0.8 to +15.2 though, so it clears but
not comfortably, and the 10% margin sits on firmer ground.

**Most of the distance comes before the machine learning.** Random review to a
six-number lookup table is worth 20 points. Everything after that, including
the whole modelling effort, is worth another 7. The feature work and the
year-based split mattered more than the choice of model.

**The model earns its place by ageing better.** Between 1995 and 1996 the lookup
table lost 9.1 points of capture while the model lost 6.5. Six fixed rates go
stale; 24 columns lose less ground.

**What drives it.** Exact Tree SHAP on 100 randomly sampled 1996 claims, with
one-hot columns grouped back to their source feature:

| Column | Mean absolute contribution |
|---|---|
| Fault | 0.0889 |
| Base policy type | 0.0629 |
| Vehicle category | 0.0461 |
| Day of week of accident | 0.0384 |
| Car make | 0.0356 |

Nothing suspicious is near the top. No month column, no ID number, which is the
leakage check this analysis exists to run.

**Fairness.** `Sex` is in the feature set and is a protected characteristic.
Removing it and rescoring 1996 moved capture up 2.8 points, but the 95% range
runs -2.3 to +6.6, so there is no detectable effect. On 1995 it went the other
way, costing 3.3 points. Across two years it is not buying measurable
performance, which is a reasonable argument for removing it as a policy
decision. **A group-level fairness audit has not been run.** Nobody has checked
whether flagging rates differ by sex or age group, so this project makes no
claim that the model is fair.

**The honest caveats.** Three, in short, with the full version in
[`model_card.md`](model_card.md).

1. `Fault` drives the model more than anything else and may be leakage. Without
   it the result drops from 100 frauds to 67. Whether it is known when a claim
   is filed, or only decided during an investigation, has to be confirmed by the
   host company.
2. The labels undercount fraud, for the reason described in Data Exploration.
   Some claims marked honest are probably fraud nobody checked.
3. Precision is 12.3%, so roughly 7 of every 8 flagged claims are legitimate.
   That beats random review's 5.2% but it is a work queue, not a list of
   fraudsters.

## 🚀 Next Steps

**Limitations.** The three above, plus two more. The model is measured on a
single test year of 213 fraud cases, which is thin enough that the 95% range on
the headline figure is about 13 points wide. And fraud patterns drift year over
year, so a model built on 1994 to 1996 should not be assumed to still work on
later claims without being measured again.

**With more time**, in priority order:

1. **Confirm when `Fault` is recorded.** Everything else depends on the answer.
2. **Fix the blank-age double count.** The "age is missing" flag and the
   "16 to 17" age bracket carry identical information, because all 320 blank-age
   rows fall in that bracket, so the model counts one empty field twice. Claims
   with no age get flagged at 35.7% against 19.7% for everything else, while
   being roughly four times less likely to be fraud. It was found after the test
   year was scored and deliberately left unfixed, since changing the model after
   seeing test results would undo the point of holding them back.
3. **Run the group-level fairness audit** and decide `Sex` as a written policy.
4. **Test a numeric vehicle age.** It is currently text brackets, which throws
   away the fact that 7 years is older than 3. A numeric version was built but
   never tested.
5. **Ask the host company about `PoliceReportFiled`, `WitnessPresent` and
   `AddressChange_Claim`.** All three were dropped on an unconfirmed timing
   worry. If they are recorded at intake, they go back in.

**Data and techniques worth exploring.** More years of claims would address the
single biggest weakness, which is that drift can only be observed across three
years. Cost-sensitive learning, where the model is told what a missed fraud
costs against an unnecessary review, would connect the model to the business
decision more directly than a review budget does. Calibrating the scores would
let them be read as probabilities rather than only as a ranking. A small
Streamlit demo would make the ranking usable by someone who does not open
notebooks.

## 📝 License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE).

## 📄 References

- Vehicle Insurance Claim Fraud Detection dataset, Kaggle.
- Lundberg, S. and Lee, S. (2017). *A Unified Approach to Interpreting Model
  Predictions.* The SHAP method used in Milestone 3 Task 4.
- Saito, T. and Rehmsmeier, M. (2015). *The Precision-Recall Plot Is More
  Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced
  Datasets.* The reason PR-AUC is reported here rather than ROC-AUC.
- scikit-learn documentation, for `Pipeline`, `ColumnTransformer`,
  `RandomForestClassifier` and `GridSearchCV`.

## 🙏 Acknowledgements

Thank you to **Stephanie Le**, our Challenge Advisor at LexisNexis Risk
Solutions, whose reviews repeatedly pushed this project toward the harder and
more honest version of its own results, and to **Ananya Devarakonda**, our AI
Studio Coach, for guidance throughout all three milestones.

Thank you to LexisNexis Risk Solutions Group for hosting the challenge, and to
Break Through Tech AI for the program.
