# Responsible Data Card — Customer Churn Training CSV

## Dataset identity
- **File:** `customer-churn-training.csv`
- **Observed shape:** 12 rows × 7 columns
- **Intended use under consideration:** Explore whether a churn-risk signal could support voluntary, human-reviewed retention outreach.
- **Current suitability:** Exploratory inspection only. Not suitable for model training, deployment, or customer-level decisions.

## Provenance and collection
| Question | Finding |
|---|---|
| Original owner / source system | Not provided |
| Collection method | Not provided |
| Date range / freshness | Not provided |
| Sampling / inclusion criteria | Not provided |
| Real, synthetic, or illustrative | Unknown; do not assume |
| Data-generation pipeline / transformations | Not provided |
| License / sharing authority | Not provided |

## Fields
| Field | Type | Observed role | Notes |
|---|---|---|---|
| `customer_id` | String | Identifier | Unique in all 12 rows; exclude from model features |
| `tenure_months` | Integer | Candidate feature | Timing / as-of date unknown |
| `support_tickets` | Integer | Candidate feature | Count window and ticket definition unknown |
| `monthly_spend_inr` | Integer | Candidate feature | Currency indicated by name; billing period and refunds unknown |
| `last_login_days` | Integer | Candidate feature | Reference date unknown |
| `plan_type` | Categorical | Candidate feature | Three observed categories: Basic, Standard, Pro |
| `churned` | Integer (0/1) | Target | Label meaning, event date, and prediction horizon undocumented |

## Data quality profile
- Rows: 12
- Columns: 7
- Missing values: 0 across the supplied file
- Duplicate customer IDs: 0
- Target counts: 5 positive (`1`), 7 negative (`0`)
- Observed target prevalence: 41.67%
- Small sample and unknown sampling process make all estimates unstable.
- No timestamps are present, so freshness, temporal ordering, and label-window integrity cannot be checked.

## Consent, privacy, and sensitive attributes
- No consent records, privacy notice, lawful-basis documentation, or purpose limitation are included.
- No direct name, email, phone, or precise location appears in this CSV.
- `customer_id` is a persistent identifier and may be linkable to an individual in the source system; treat it as personal/pseudonymous data, not anonymous data.
- No explicit sensitive attributes are present in the visible schema. This does not establish that the source system contains no sensitive data or that proxy variables are absent.
- Do not enrich records with sensitive attributes or use inferred sensitive traits.
- Before operational use, confirm lawful authority, notice, access restriction, retention/deletion schedule, and data-subject rights with the data controller.

## Missingness and representativeness
- No missing cells in this 12-row extract.
- Zero missingness in a tiny extract does not imply complete source-system data.
- Population coverage, customer segments omitted, time coverage, and representativeness are unknown.
- Validate missingness and coverage on a larger source extract; document missing-not-at-random risks.

## Leakage and target validity risks
1. `churned` has no documented event definition or horizon.
2. `last_login_days` may have been measured after or near the churn event; reference date is unknown.
3. `support_tickets` may include tickets created after the scoring cutoff or during cancellation.
4. `monthly_spend_inr` may reflect post-churn billing or refunds.
5. `tenure_months` may be computed at an unknown date.
6. One row per customer provides no historical snapshots and prevents time-based validation.
7. Any feature derived from cancellation status, cancellation workflow, or post-outcome activity must be excluded.

## Permitted and prohibited use
**Permitted now:** schema inspection, descriptive analysis, documentation, and baseline demonstration on this file.

**Not permitted now:** customer-level scoring, automated outreach, discounts, service restrictions, churn claims, or public performance claims.

**Potential future use:** human-reviewed prioritization for a voluntary service check-in, only after data rights, target timing, validation, and harm review are complete.

## Known limitations
- N=12 is far too small for meaningful model development.
- The target is not temporally defined.
- Provenance and consent are unknown.
- No timestamps, intervention outcomes, costs, or customer feedback are provided.
- No fairness analysis is possible from the available schema and sample.

## Review and maintenance
- **Prepared:** 2026-12-05
- **Owner:** Project analyst / data steward (to be assigned)
- **Next review trigger:** before any new data ingestion, training, pilot, or external sharing.
- **Approval required from:** data owner / privacy lead / customer operations owner.
