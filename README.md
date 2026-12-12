# Customer Churn Analysis & Prediction

An applied data science project investigating customer churn in the telecommunications industry. The project examines customer characteristics and service patterns associated with churn, investigates relevant statistical relationships, and will develop predictive models after the data preparation and analytical stages are validated.

## Project status

**Current stage: Data understanding and data cleaning (in progress).**

The repository setup and initial project documentation are in place. The first two project notebooks cover the initial data understanding and data-cleaning work:

- [`notebooks/01_data_understanding.ipynb`](notebooks/01_data_understanding.ipynb) introduces the business problem, previews the dataset, inspects its schema, and summarizes the target variable.
- [`notebooks/02_data_cleaning.ipynb`](notebooks/02_data_cleaning.ipynb) investigates missing and blank values, data types, exact duplicates and duplicate customer profiles, categorical consistency, service-rule consistency, numerical ranges, and IQR-based outlier fences.

The cleaning notebook contains a proposed cleaning workflow and a cleaned-data export cell. The export cell has not been verified as executed, and the notebook should be rerun from a clean kernel after its hardcoded local data path is replaced with a repository-relative path. Therefore, the cleaned CSV should not yet be treated as a verified project artifact.

Exploratory data analysis, statistical inference, feature engineering, model development, model evaluation, and business recommendations are not yet complete.

## Business problem

Customer churn occurs when customers stop using a company's services. Understanding which customer characteristics and service patterns are associated with churn can help a telecommunications business investigate retention risks and design better-informed retention strategies.

This project uses customer-level telecommunications data to explore churn patterns and, in later phases, evaluate whether predictive models can identify customers at elevated risk of leaving.

## Research questions

- Which customer characteristics are associated with churn?
- How do churn rates vary across customer groups?
- Which observed associations merit statistical investigation, and what is their practical importance?
- Can a model identify customers at elevated risk with useful precision and recall?
- How could a retention team use risk scores, and what trade-offs would that create?

## Dataset

The project uses the **Telco Customer Churn** dataset.

- **Observed shape:** 7,043 customer records and 21 columns.
- **Target:** `Churn`.
- **Identifier:** `customerID`.
- **Feature groups:** customer demographics, subscribed services, account information, contract details, billing amounts, and churn status.

### Dataset source and attribution

The project uses the [Telco Customer Churn dataset on Kaggle by BlastChar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). The Kaggle page attributes the context to IBM Sample Data Sets. Download the CSV and place it at:

`data/raw/Telco-Customer-Churn.csv`

The downloaded file may have a different original filename, such as `WA_Fn-UseC_-Telco-Customer-Churn.csv`; use the project filename above or update the configured path accordingly.

The raw dataset is excluded from Git. The Kaggle page reviewed for this project states that the data files are © their original authors; it does not establish an open license in the reviewed page content. Check the current dataset terms and original-author conditions before redistributing the data. Record the downloaded version and date for reproducibility.

The original copy and earlier notebooks are retained separately in the `Customer Churn v0` folder. The dataset's collection period, sampling frame, and further provenance details have not yet been independently verified.

## Work completed so far

### Phase 0 — Repository setup and project audit

- Established the initial repository structure and project documentation.
- Documented the project objectives, working principles, and development phases.
- Separated project documentation from learning and interview notes.

### Phase 1 — Data understanding (in progress)

The data-understanding notebook introduces the problem, previews the dataset, inspects the stored schema and data types, and summarizes the target variable. The phase still requires a complete review of the notebook outputs and documentation of verified evidence and unresolved data-provenance questions.

### Phase 2 — Data cleaning (in progress)

The cleaning notebook contains the following investigations and decisions:

| Area | Finding in the notebook | Current decision |
|---|---|---|
| Blank `TotalCharges` | 11 whitespace-only values; all affected records have `tenure = 0`, valid `MonthlyCharges`, and `Churn = No` | Convert to missing numeric values; retain without imputation for now |
| `TotalCharges` data type | Initially stored as text/object-like data | Convert to numeric using `pd.to_numeric(..., errors="coerce")` |
| Exact duplicate records | 0 | No removal |
| Duplicate customer profiles | 22 duplicated occurrences after excluding `customerID` | Retain because different customer IDs represent different customer records |
| Categorical whitespace | No inconsistencies found by the notebook's whitespace check | No change indicated by this check |
| Phone-service consistency | 0 rule violations | No change indicated by this check |
| Internet-service consistency | 0 rule violations across six service columns | No change indicated by this check |
| IQR-based outlier fences | 0 observations outside the calculated fences for `tenure`, `MonthlyCharges`, and `TotalCharges` | No IQR-based removal or capping |
| Negative numerical values | 0 negative values in the three inspected numerical columns | No correction indicated by this check |

The cleaning workflow preserves all 7,043 records and all 21 columns. It does not impute the 11 missing `TotalCharges` values or remove duplicate customer profiles.

These findings reflect the notebook's saved outputs. They should be confirmed by rerunning the notebook from a clean kernel against the repository's raw CSV. In particular, zero observations outside the IQR fences does not prove that no unusual values exist; it only describes the result of the selected IQR rule.

## Methodology and planned work

The project will proceed incrementally:

1. **Data understanding:** verify dataset provenance, schema, target meaning, data types, missingness, uniqueness, and data quality.
2. **Data cleaning:** complete the investigation of identified issues, justify transformations, and produce a reproducible cleaned dataset.
3. **Exploratory data analysis:** quantify churn rates using appropriate denominators and investigate numerical, categorical, and interaction patterns.
4. **Statistical analysis:** formulate hypotheses, select and validate appropriate tests, and report uncertainty, effect sizes, assumptions, and limitations.
5. **Feature engineering:** develop leakage-safe preprocessing, categorical encoding, and justified transformations.
6. **Model development:** establish a baseline and compare a small, justified set of classification models.
7. **Model evaluation and interpretation:** evaluate relevant metrics and thresholds in the context of retention objectives, and interpret model limitations.
8. **Business recommendations:** translate supported findings into practical actions and explain their trade-offs.

No statistical-test results or predictive-model performance claims are reported at this stage because those analyses have not yet been completed.

## Repository structure

The repository is organized around notebooks, reusable code, data, reports, and documentation. The structure may evolve as the project develops.

```text
customer-churn-analysis/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   └── 02_data_cleaning.ipynb
├── src/
├── reports/
│   ├── figures/
│   └── findings/
├── docs/
├── learning-notes/
├── README.md
├── project_plan.md
├── requirements.txt
└── .gitignore
```

Raw and processed datasets are excluded from Git. Keep reusable functionality in `src/` and phase-based analysis in `notebooks/`. Add further modules and notebooks when they are needed rather than creating empty placeholders.

## Setup

Use Python 3.10 or newer. From the repository root, create and activate a virtual environment, then install the project dependencies:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```

Ensure the raw dataset is available at `data/raw/Telco-Customer-Churn.csv` before running the notebooks. Run notebooks in the documented phase order. The data-loading code should use paths relative to the repository rather than a machine-specific absolute path.

## Limitations and current cautions

- The dataset's collection period, sampling frame, and full provenance remain to be verified.
- The 11 missing `TotalCharges` values have not been imputed; their business meaning needs further consideration.
- Duplicate customer profiles are not necessarily duplicate customers and have therefore been retained.
- The IQR investigation is a screening method, not proof that all observations are typical or error-free.
- Notebook outputs are saved evidence, not a substitute for rerunning the workflow against the current raw dataset.
- Observational associations will not be interpreted as causal effects.
- Model performance and business recommendations will be reported only after the relevant analyses have been implemented and validated.

## Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, and scikit-learn (planned for the modeling stages).

## Project principles

- Rebuild and validate the analysis rather than blindly relying on previous notebooks.
- Preserve raw data and avoid machine-specific absolute paths.
- Document analytical decisions, assumptions, and limitations.
- Fit data-dependent preprocessing steps using training data only when developing predictive models.
- Work one phase at a time and keep this README consistent with the implementation.
