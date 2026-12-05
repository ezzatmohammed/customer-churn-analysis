# Customer Churn Analysis & Prediction

An end-to-end study of customer churn in a telecommunications dataset. The project will investigate customer characteristics associated with churn, assess relevant relationships, and develop predictive models only after the data and evaluation approach have been reviewed.

## Project status

Phase 0 repository setup has been completed locally. Phase 1 is in progress in [`notebooks/01_data_understanding.ipynb`](notebooks/01_data_understanding.ipynb). Previous notebook outputs have not yet been independently revalidated against the raw CSV. No statistical tests or predictive models have been completed in this repository.

## Questions

- Which customer characteristics are associated with churn?
- How do churn rates vary across customer groups?
- Which associations merit statistical investigation, and what are their practical sizes?
- Can a model identify customers at elevated risk with useful precision and recall?
- How could a retention team use risk scores, and what trade-offs would that create?

## Repository map

- `data/raw/`: local source data; excluded from Git.
- `data/processed/`: reproducible derived datasets; excluded from Git.
- `notebooks/`: phase-based exploratory analysis.
- `reports/`: generated figures and findings.
- `docs/`: project plan, data definitions, decisions, and experiment log.
- `learning-notes/`: concepts and interview preparation, kept distinct from project artifacts.

## Setup

Use Python 3.10 or newer, create and activate a virtual environment, then install dependencies:

```bash
python -m venv .venv
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Place `Telco-Customer-Churn.csv` at `data/raw/Telco-Customer-Churn.csv`. The dataset is not tracked by Git. Its original copy and the prior notebooks remain in the separate `Customer Churn v0` folder; obtain the dataset from its original source before reproducing this project on another machine.

## Methodology

Work will proceed through data understanding, cleaning, exploratory analysis, statistical analysis, feature engineering, model development, evaluation, and business recommendations. The Phase 1 notebook checks schema, target labels, missing and blank values, identifier repetition, duplicate records and profiles, category levels, and possible numeric conversion issues. It is diagnostic and does not clean the data. Results must be reviewed and summarized in `docs/phase_1_data_understanding.md` before proceeding. Transformations learned from data will be fitted using training data only. Statistical and predictive claims will be documented with their assumptions and limitations.

## Limitations

The data source, collection period, and intended sampling frame still need to be verified and documented. Observational associations will not be interpreted as causal effects. Business recommendations and model performance will be added only after analysis is completed.
