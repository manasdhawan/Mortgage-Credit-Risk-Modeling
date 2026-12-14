# Mortgage Credit Risk Modeling

A collaborative quantitative research project (Project with Ali) studying one-month-ahead mortgage payment-state transitions for the COLT 2024-7 mortgage pool.

## Research objective

Can loan-level characteristics improve probability forecasts relative to a historical Markov transition matrix? We compare a smoothed empirical benchmark with regularized multinomial logistic models using credit score, original loan-to-value ratio (LTV), loan age and gross coupon. The five payment states are Current, 30 DQ, 60 DQ, 90 DQ and Foreclosure.

## Main findings

The development sample contains ten expanding-window validation folds (August 2025–May 2026). Models are evaluated on identical observations using equally weighted monthly scores. The last three target months are held out.

| Model | Log loss | Brier score | Ranked probability score |
|---|---:|---:|---:|
| Historical transition matrix | **0.105785** | 0.045310 | 0.007499 |
| Credit + LTV (C=100) | 0.110647 | **0.044982** | 0.007258 |
| Credit + LTV + age (C=100) | 0.112192 | 0.045123 | **0.006965** |

Lower is better. The historical benchmark wins under the primary selection metric, log loss; logistic regression improves Brier or RPS depending on the specification. These are validation findings, not independent final-test results.

## Repository guide

- [Modeling notebook](COLT_Transition_Modeling.ipynb): data preparation, forecasting, walk-forward evaluation, diagnostics and interpretation.
- [Research report](docs/Project_Report.md): methodology, empirical results and limitations.
- [Model comparison](results/leaderboard.csv), [validation folds](results/folds.csv), [calibration](results/calibration.csv), and [state-level results](results/by_starting_state.csv).
- [Requirements](requirements.txt): pinned Python dependencies.

## Data availability

The loan-level data were obtained through the Bloomberg Terminal and are not publicly distributed with this project because of applicable third-party licensing restrictions. The original workbook is retained separately and is excluded from Git. See [Data availability](DATA_AVAILABILITY.md) for the source, access limitations and reproducibility details.

## Reproduce the study

The original workbook, `COLT_All_22_Months.xlsx`, contains 22 monthly snapshots (November 2024–August 2026). It is intentionally excluded from version control. If authorized to use the workbook, place a local copy next to the notebook.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows, activate the environment with `.venv\Scripts\activate` instead. Open `COLT_Transition_Modeling.ipynb` and run the cells in order. The committed notebook has no saved outputs; running it reproduces the tables and figures. Leave `RUN_FINAL_TEST = False` until the final specification and selection rule are frozen.

## Limitations and data rights

The analysis conditions on an observed next-month payment state; disappearing loans are not assumed to have prepaid or defaulted. The source status mapping needs verification, and the single-deal sample is not evidence of generalization to other pools. Reporting lags and rare-state uncertainty also deserve further study.

This repository is intended for private review. Verify Bloomberg data and derived-output redistribution permissions before sharing the workbook, results, or repository with others. No raw loan-level data is committed.
