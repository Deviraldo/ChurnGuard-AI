<<<<<<< HEAD
# One-day churn framing package

## Contents
- `01_ml_problem_framing_memo.md` — decision, target proposal, baseline, metrics, go/no-go.
- `02_responsible_data_card.md` — provenance, consent, fields, missingness, privacy, leakage, limitations.
- `03_risk_register.md` — harms, mitigations, owners, stop conditions.
- `04_baseline_notebook.ipynb` — reproducible profiling and majority-class baseline; intentionally no model training.
- `05_dataset_profile.csv` — column-level profile.

## Run the notebook
1. Install Python 3.10+ and `pandas`, `numpy`, `jupyter`.
2. Put `customer-churn-training.csv` beside the notebook.
3. Run `jupyter notebook` and open `04_baseline_notebook.ipynb`.

## Important source-file note
The uploaded `responsible-data-card-template.htm` does not contain a data-card template. Its contents are a RabTech Academy website homepage. The data card in this package was therefore prepared from the CSV and explicit unknowns, rather than pretending the HTML provided a template.

## Decision
No model training or customer-level deployment on the supplied 12-row CSV. Data collection, label definition, permission review, and leakage prevention come first.
=======
# ChurnGuard-AI
>>>>>>> 652fffeecbf540e5978dbe6f77ba0213d390839e
