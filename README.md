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

### Dataset source

The project uses the [Telco Customer Churn dataset on Kaggle by BlastChar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Kaggle describes the data as customer, service, account, and demographic information for churn analysis, and attributes the context to IBM Sample Data Sets. Download the dataset from Kaggle and place its CSV at `data/raw/Telco-Customer-Churn.csv` (the Kaggle download may use the filename `WA_Fn-UseC_-Telco-Customer-Churn.csv`). The raw file is excluded from Git.

Kaggle's dataset page states “Data files © Original Authors”; it does not identify an open license in the page content reviewed for this project. Check the current Kaggle dataset terms and original-author conditions before redistribution. For reproducibility, record the downloaded version/date and retain the source attribution.

The earlier copy and prior notebooks remain in the separate `Customer Churn v0` folder. The project treats Kaggle as its acquisition source and IBM Sample Data Sets as the attribution given by that Kaggle page; further provenance details, including collection period, remain to be verified.

## Methodology

Work will proceed through data understanding, cleaning, exploratory analysis, statistical analysis, feature engineering, model development, evaluation, and business recommendations. The Phase 1 notebook checks schema, target labels, missing and blank values, identifier repetition, duplicate records and profiles, category levels, and possible numeric conversion issues. It is diagnostic and does not clean the data. Results must be reviewed and summarized in `docs/phase_1_data_understanding.md` before proceeding. Transformations learned from data will be fitted using training data only. Statistical and predictive claims will be documented with their assumptions and limitations.

## Limitations

The data source, collection period, and intended sampling frame still need to be verified and documented. Observational associations will not be interpreted as causal effects. Business recommendations and model performance will be added only after analysis is completed.
