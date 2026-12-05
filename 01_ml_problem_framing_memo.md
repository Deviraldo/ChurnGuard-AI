# ML Problem-Framing Memo — Customer Churn

**Project status:** One-day framing completed; model training intentionally blocked  
**Source dataset:** `customer-churn-training.csv` (uploaded)  
**Decision:** Do not train or deploy a machine-learning model on the supplied data.

## Executive decision

The business question is whether a subscription business should proactively contact customers who are at risk of cancelling. This is a potentially useful decision, but the supplied CSV is not sufficient to validate a predictive model. It contains only 12 customer rows, no event timestamps, no documented label horizon, no data dictionary, and no provenance or consent documentation. A model trained on it would be highly vulnerable to overfitting and could not be evaluated on a credible time-based holdout.

Use a transparent, low-risk operational baseline and improve data collection first. Revisit ML only after the acceptance conditions below are met.

## 1. Decision and prediction specification

| Item | Proposed definition | Status |
|---|---|---|
| Business decision | Which active customers should receive a voluntary retention check-in? | Proposed |
| Prediction target | Whether a customer will churn within the next 30 days | Proposed; current `churned` label horizon is undocumented |
| Unit of observation | One customer at a weekly scoring date (customer-week snapshot) | Proposed; CSV has one row/customer and no snapshot date |
| Action window | Human-reviewed outreach within 7 days after scoring | Proposed |
| Features available at scoring time | Tenure, support-ticket count in a defined lookback, monthly spend, days since last login, plan type | Columns exist, but lookback and as-of timing are undocumented |
| Excluded field | `customer_id` | Identifier; do not use as a predictive feature |
| Non-ML baseline | No automated targeting initially; use a documented service rule or voluntary customer feedback. For a numeric reference, predict the majority class (no churn) and report its limitations. | Implemented in baseline notebook |
| Permitted action | Offer a helpful, non-coercive service check-in; human review required | Proposed |
| Prohibited action | Automatic cancellation blocking, price discrimination, punitive treatment, or denial of service | Guardrail |

**Important:** The CSV's `churned` column does not say when churn occurred or what period it refers to. It cannot currently be interpreted as a 30-day-ahead target. Obtain a data dictionary and event timestamps before constructing labels.

## 2. Evidence from the supplied data

- 12 rows and 7 columns.
- 5 churned labels (41.67%) and 7 non-churned labels (58.33%).
- No missing cells in the 12 supplied rows.
- `customer_id` is unique for all 12 rows.
- Churned rows have descriptive averages of 4.2 tenure months, 3.8 support tickets, ₹619 monthly spend, and 18.8 days since last login.
- Non-churned rows have descriptive averages of 17.86 tenure months, 1.14 support tickets, ₹1,127.57 monthly spend, and 3.71 days since last login.

These differences are descriptive only. They do not establish causality, predictive validity, or representativeness. With 12 rows, even a simple train/test split would be unstable.

## 3. Why ML is not justified yet

1. **Sample size:** 12 observations cannot support reliable model fitting, calibration, subgroup checks, or generalization estimates.
2. **No time information:** no snapshot date, churn event date, or feature lookback period. Temporal leakage cannot be ruled out.
3. **Undefined target:** the meaning and time horizon of `churned` are not documented.
4. **Unknown provenance:** collection system, sampling method, date range, and whether records are real, synthetic, or illustrative are unknown.
5. **Unknown rights and consent:** no evidence is supplied about notice, lawful basis, permitted purpose, retention, or access controls.
6. **No deployment context:** no retention intervention, capacity constraint, or measured intervention effect is provided.

A high training score on this file would not overcome these limitations.

## 4. Business and model metrics

### Business metrics (measure after a controlled pilot)
- Incremental 30-day retention versus a randomized or otherwise credible comparison group.
- Incremental gross margin retained, net of outreach and incentive costs.
- Cost per incremental retained customer.
- Customer complaint / opt-out rate and contact burden.
- Outreach capacity: number of customers a team can responsibly review each week.

### Model metrics (only after a valid, time-based dataset exists)
- Recall for churners: missed churners matter because a useful intervention opportunity is lost.
- Precision / positive predictive value: false alarms consume staff time and may annoy customers.
- PR-AUC: useful when churn prevalence is imbalanced; report prevalence alongside it.
- Calibration / Brier score: risk estimates should correspond to observed frequencies.
- Confusion matrix at a pre-agreed action threshold.
- Performance by relevant, lawful, sufficiently sized groups, where collection and review are justified.

### Provisional error-cost assumptions
- False negative (missed churner): cost weight **5** — missed opportunity to offer support and retain a customer.
- False positive (unnecessary outreach): cost weight **1** — staff time, possible annoyance, and unnecessary incentive cost.
- These are planning assumptions, not measured rupee costs. Validate them with finance, customer support, and customer research before selecting a threshold.
- Do not infer that a high-risk score means a customer should automatically receive a discount.

## 5. Non-ML baseline

The baseline notebook implements a majority-class classifier that predicts `not churned` for every row. On this tiny dataset it achieves 58.33% accuracy, but 0% recall for churners. This is a deliberately simple reference, not a useful retention policy.

Do not tune a feature threshold on these same 12 labels and present the result as validation. Any apparent perfect separation would be a post-hoc fit to a tiny dataset, not evidence of future performance.

## 6. Conditions before any model training

- Obtain a documented source and data-generation / sampling description.
- Confirm consent or other appropriate lawful basis, notice, purpose limitation, retention, and access controls with the responsible organization.
- Define churn operationally and specify an exact prediction horizon.
- Create timestamped customer snapshots with features measured strictly before the prediction cutoff.
- Define feature lookback windows and label windows; prevent post-outcome fields from entering features.
- Collect enough historical periods and customers to create a chronological train / validation / test split.
- Establish a human-reviewed, low-risk intervention and measure its incremental effect.
- Agree error costs, thresholds, subgroup checks, monitoring, and rollback criteria.
- Start with simple baselines; compare ML against them. Train only if it adds meaningful, stable business value without unacceptable harm.

## 7. One-day completion plan

| Time block | Work | Deliverable |
|---|---|---|
| 09:00–10:00 | Inspect schema, labels, missingness, identifiers | Dataset profile |
| 10:00–11:00 | Specify decision, target, unit, action window | This framing memo |
| 11:00–12:00 | Assess provenance, consent, sensitivity, leakage | Responsible data card |
| 13:00–14:00 | Define error costs and baseline | Baseline notebook |
| 14:00–15:00 | Identify harms, mitigations, owners, stop conditions | Risk register |
| 15:00–16:00 | Review go/no-go gates and package evidence | Project handoff |

## Final recommendation

**NO-GO for model training or deployment on the supplied CSV. GO for a data-quality and measurement phase.** A transparent service baseline can be piloted with human oversight, but the current file does not establish that ML can make a reliable or fair customer-level decision.
