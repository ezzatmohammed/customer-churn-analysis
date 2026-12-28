# Project plan

## Working principles

- Rebuild the analysis; use prior notebooks as references, not as unquestioned results.
- Keep raw data out of version control and avoid absolute paths in project code.
- Separate the reproducible project record in `docs/` from learning and interview notes in `learning-notes/`.
- Work one phase at a time and record decisions, assumptions, and limitations.
- Do not infer causation from observational associations.

## Phases

1. **Repository setup and audit — complete.** The prior project material was reviewed and the current project structure and acquisition notes were documented. See `docs/phase_0_audit.md` for the historical audit.
2. **Data understanding — in progress.** The current local CSV has been checked and the evidence recorded in `docs/phase_1_data_understanding.md`. Rerunning the notebook from a clean kernel and resolving its machine-specific path remain outstanding; full source provenance is also unverified.
3. **Cleaning — implemented; reproducibility follow-up remains.** The cleaning notebook documents the decisions and generates a cleaned CSV locally. It preserves all rows, converts `TotalCharges` to numeric, and leaves the 11 blank source values missing. Its export path is the notebook working directory, so later notebooks currently require the output to be saved under `data/processed/`.
4. **EDA — implemented descriptively.** The EDA notebook contains saved comparisons and visualizations, including churn rates by customer and service groups. These are exploratory associations; inferential statistical analysis has not been completed.
5. **Statistical analysis — not started.** Define hypotheses, check assumptions, report uncertainty and effect sizes, and distinguish practical from statistical importance.
6. **Feature engineering — initial pipeline implemented.** Preprocessing is included in the modeling notebook's pipelines. Broader feature engineering and validation remain open.
7. **Model development — initial work implemented.** A stratified split, logistic-regression baseline, and cross-validated comparisons with decision tree and random forest are in the modeling notebook.
8. **Evaluation and interpretation — exploratory, not final.** The notebook includes threshold experiments and interpretation. The test set has been inspected during baseline and threshold analysis, so an independent final evaluation is still needed; the illustrative 70% recall target is not an approved business requirement.
9. **Business recommendations — not complete.** Recommendations require validated findings and an agreed retention scenario and operating constraints.

Notebook filenames and the notebook's internal "Phase 5" label are inherited project numbering and do not map one-to-one to this roadmap.

## Open questions

- What were the dataset's collection period and original collection methodology?
- What deployment scenario and intervention capacity would determine a useful prediction threshold?
- Can the dataset's sampling frame and current redistribution terms be independently confirmed?
