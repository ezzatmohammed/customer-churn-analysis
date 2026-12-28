# Previous project audit

This document is a historical snapshot of the earlier project audit. Its descriptions of what was implemented or missing refer to the state at the time of that audit, not the current project status.

Audit source: files in `D:\Customer Churn v0`. These originals have not been edited.

Dataset source identified after the initial audit: [Telco Customer Churn on Kaggle by BlastChar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Kaggle attributes its context to IBM Sample Data Sets and links to an IBM article about a newer version. Kaggle states “Data files © Original Authors”; redistribution terms and full provenance still need confirmation.

## Files inspected

- `CustomerChurn.ipynb`: 42 cells. A customer churn analysis notebook that reads the Telco CSV, drops `customerID`, converts `TotalCharges` with coercion, computes descriptive summaries and quality checks, and makes univariate and grouped exploratory plots.
- `09_visualization_of_eda.ipynb`: 378 cells. A general Seaborn learning notebook using Gapminder, Penguins, and Diamonds data. It is not an analysis of the Telco dataset.
- `Telco-Customer-Churn.csv`: dataset file, copied into this project's ignored `data/raw/` directory.
- `requirements.txt`: lists NumPy, pandas, Matplotlib, Seaborn, and scikit-learn.

## Work already represented

The churn notebook explores distributions, categorical counts, churn prevalence, and some grouped comparisons involving contract, internet service, and payment method. It includes informal notes that month-to-month contracts appear to have higher churn. The saved outputs report 7,043 rows, 20 columns after dropping the ID, 11 coerced missing `TotalCharges` values, 22 duplicate feature rows, and 26.54% churn.

These output values are observations from a saved notebook, not yet reproduced results. No completed inferential statistical analysis, feature engineering workflow, model training, model evaluation, or supported retention recommendation was found in the inspected cells.

## Reuse and improvement

- Reuse the business questions and useful plot ideas as prompts for a clean analysis.
- The visualization tutorial provides examples of categorical counts, histograms, faceting, box/violin plots, and correlation displays. Select only plots that answer a churn-specific question and validate examples before reuse; one cell uses the invalid colormap name `xayaa`.
- Rebuild analyses from raw data with explicit path handling, reproducible cells, clear plot titles and units, and written interpretations.
- Show group churn rates with the within-group denominator, alongside counts where helpful. Counts alone can confound group size with risk.
- Inspect duplicates before deciding whether to remove them. Since the notebook drops the customer identifier first, equal remaining feature rows do not establish duplicate customer identities.
- Investigate why `TotalCharges` converts to missing, whether blank values correspond to zero tenure, and whether any treatment is appropriate. Do not impute or drop rows without justification.
- Revalidate all prior findings against the source CSV before citing them.

## Incomplete work and interview readiness gaps

The work does not yet document a data dictionary, sampling frame, data provenance, cleaning decisions, statistical hypotheses and assumptions, effect sizes, leakage-safe preprocessing, train/validation/test strategy, cross-validation, baseline comparisons, threshold selection, precision-recall trade-offs, calibration, interpretation, or business limitations. These belong to later phases and should not be claimed as complete now.

The old churn notebook also has some narrative conclusions that are not quantified. Each conclusion should be rewritten as a precise question and supported with the appropriate rate, uncertainty, and limitation.
