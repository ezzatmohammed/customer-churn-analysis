# Project plan

## Working principles

- Rebuild the analysis; use prior notebooks as references, not as unquestioned results.
- Keep raw data out of version control and avoid absolute paths in project code.
- Separate the reproducible project record in `docs/` from learning and interview notes in `learning-notes/`.
- Work one phase at a time and record decisions, assumptions, and limitations.
- Do not infer causation from observational associations.

## Phases

1. **Repository setup and audit** — audit previous work, establish structure, document data acquisition and project status. Initial setup and audit are documented; repository synchronization should be verified in Git.
2. **Data understanding** — verify provenance, schema, target meaning, data types, missingness, uniqueness, and quality. In progress; see `notebooks/01_data_understanding.ipynb`. Run it from the repository root or `notebooks/`, review its outputs, and summarize verified evidence and unresolved questions in `docs/phase_1_data_understanding.md` before closing the phase.
3. **Cleaning** — investigate issues and justify any transformations or exclusions.
4. **EDA** — quantify churn rates with correct denominators and explore relevant numerical and categorical patterns.
5. **Statistical analysis** — define hypotheses, check assumptions, report uncertainty and effect sizes, and distinguish practical from statistical importance.
6. **Feature engineering** — establish leakage-safe preprocessing and investigate transformations and imbalance handling.
7. **Model development** — define a split strategy, establish a baseline, and compare a small justified set of models.
8. **Evaluation and interpretation** — evaluate relevant metrics and thresholds in the context of retention costs; interpret limitations.
9. **Business recommendations** — connect supported findings to actions, trade-offs, and limitations.

## Open questions

- What is the original dataset source, collection period, and license or usage condition?
- What deployment scenario and intervention capacity would determine a useful prediction threshold?
- Does the supplied GitHub repository already contain history or content that must be preserved? It has not yet been inspected successfully.
