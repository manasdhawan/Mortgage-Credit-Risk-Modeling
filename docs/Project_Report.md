# Mortgage payment-state transition modeling

Project with Ali | COLT 2024-7 | December 2026

## Research question

Estimate next-month payment-state probabilities for individual mortgages and test whether loan-level characteristics improve on a smoothed historical transition matrix. The estimand is conditional on observing a valid next-month state.

## Data and panel construction

The consolidated workbook covers November 2024–August 2026. Each month-named worksheet supplies one snapshot. The notebook validates unique loan-month keys, joins each record to the same loan exactly one month later, and keeps predictors at the forecast origin.

| Audit item | Count |
|---|---:|
| Unique loans | 591 |
| Monthly snapshots | 22 |
| Loan-month records | 11,761 |
| Observed next-month records | 11,170 |
| Absent next-month records | 148 |
| Final snapshot records | 443 |
| Observed pairs with unmapped status | 1 |
| Eligible observed transitions | 11,169 |

Unknown exits are not assigned payoff or default states. The source mapping C/3/6/9/F is provisional; the unmapped B status and interpretation of 9 require verification.

## Forecasting models

The historical benchmark estimates a five-by-five transition matrix with add-0.5 smoothing. If no starting-state observations exist, use smoothed overall frequencies. Logistic models use one-hot current state, nested feature sets (credit score and original LTV; add age; add gross coupon), shared slopes, training-only median imputation and scaling, and L2 regularization. The old notebook used C = 0.1, 1, 10, whereas earlier notes used 0.1, 1, 100. The revision retains both 10 and 100, giving 12 logistic candidates plus the historical baseline.

## Walk-forward forecasting

For target month m, training contains only completed transitions with target month earlier than m. The initial eight target months provide training. August 2025–May 2026 form ten validation folds (5,186 forecasts per candidate). June–August 2026 remain reserved. Models are compared on identical rows and equally weighted months. Primary selection metric: log loss; Brier and RPS serve as tie-breakers.

## Probability scoring

- Log loss: negative log probability of the realized state.
- Brier: sum of squared errors over five states.
- Unweighted RPS: average squared errors of the four cumulative state probabilities, which accounts for the ordering of states.

All three losses are smaller-is-better.

## Validation results

| Model | Log loss | Brier | RPS |
|---|---:|---:|---:|
| Historical smoothed | **0.105785** | 0.045310 | 0.007499 |
| Credit + LTV, C=100 | 0.110647 | **0.044982** | 0.007258 |
| Credit + LTV + age, C=100 | 0.112192 | 0.045123 | **0.006965** |

The historical benchmark wins under the preselected log-loss criterion. Richer models do not uniformly improve probability forecasts. The full 13-model leaderboard is in [results](../results/leaderboard.csv).

The log-loss winner's mean predicted Current frequency is 95.75%, versus 95.64% observed on pooled validation rows. Only 21 validation forecasts originate in Foreclosure, versus 4,977 in Current; rare-state results require caution.

## Limitations and next steps

These are validation results, not independent final-test or causal findings. The analysis uses one deal, repeated loan observations, a provisional status mapping and no explicit exit model. Verify reporting delays and Bloomberg definitions; reconcile exits, validate on other deals and consider lagged histories or interactions using fresh development data. Confirm data redistribution rights before release.

Implementation: one notebook; shared fitting, scoring, walk-forward and aggregation routines. Executed end to end with Python and scikit-learn 1.8.0. Final evaluation was not enabled.
