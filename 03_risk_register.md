# Risk Register — Customer Churn Decision

| ID | Risk | Likelihood / impact | Mitigation | Owner | Stop condition |
|---|---|---|---|---|---|
| R1 | Tiny sample creates overfit and misleading scores | High / High | No model training; collect longitudinal data; chronological holdout | ML lead | N remains too small for stable evaluation |
| R2 | Churn label has no defined horizon | High / High | Define event and 30-day label window with data owner | Product + data owner | Label cannot be reconstructed reliably |
| R3 | Temporal / target leakage | High / High | Timestamp every feature; enforce cutoff; audit feature lineage | Data engineer | Any feature is measured after cutoff |
| R4 | Unknown provenance or permission | High / High | Verify source, lawful basis, notice, and permitted purpose | Data owner / privacy lead | No documented authority to use data |
| R5 | Customer identifier is exposed or misused | Medium / High | Exclude ID from features; restrict access; pseudonymize in working extracts | Security / data steward | Unauthorized access or re-identification |
| R6 | False negative misses a retention opportunity | Medium / Medium | Track recall and missed churn; use service baseline; do not automate decisions | Customer operations | Miss rate exceeds approved tolerance |
| R7 | False positive causes unwanted contact or discount waste | Medium / Medium | Human review, contact caps, opt-out, no automatic incentives | Customer operations | Complaints / opt-outs exceed guardrail |
| R8 | Model proxy effects or subgroup harm | Unknown / High | Assess lawful group coverage and proxy risks on adequate data; consult privacy/legal | Responsible AI reviewer | Material disparity cannot be explained or mitigated |
| R9 | Intervention does not actually reduce churn | High / High | Randomized or credible controlled pilot; measure incremental retention | Product analytics | No incremental benefit after costs |
| R10 | Risk score becomes an unsupported certainty claim | Medium / Medium | Communicate uncertainty; calibration; staff training | Product owner | Score presented as fact or used punitively |
| R11 | Data drift / changed customer behavior | Medium / Medium | Monitor input distributions, prevalence, calibration, and business outcomes | ML ops / analyst | Drift invalidates validation assumptions |
| R12 | Uncontrolled automated action | Medium / High | Human approval; audit log; rollback; no automatic cancellation or price changes | Product owner | Human review or rollback unavailable |

## Required pre-training gates
- [ ] Data provenance and source permissions documented.
- [ ] Consent / lawful basis, privacy notice, retention, and access controls reviewed.
- [ ] Churn event and prediction horizon precisely defined.
- [ ] Feature timestamps and lookback windows verified.
- [ ] Leakage audit passed.
- [ ] Sufficient representative longitudinal data collected.
- [ ] Chronological holdout and baseline agreed.
- [ ] False-positive / false-negative costs validated with stakeholders.
- [ ] Human intervention and opt-out process defined.
- [ ] Fairness, monitoring, rollback, and incident owners assigned.

**Current disposition:** Open risks; training and deployment are blocked.
