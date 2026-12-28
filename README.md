# Customer Churn Analysis

An exploratory data science project using the Telco Customer Churn dataset. The goal is to understand customer churn patterns and explore whether customer, service, and account information can help identify customers at elevated risk of leaving.

This is an analysis project, not a deployed prediction service. Observed patterns are associations; they do not establish why customers churn or whether a retention action will prevent it.

## Project status

The repository contains analysis notebooks for data understanding, cleaning, exploratory analysis, and an initial machine-learning workflow. The project is still in progress:

| Area | Status |
|---|---|
| Data understanding | The local CSV has been checked: 7,043 rows, 21 columns, 11 blank `TotalCharges` values, no exact duplicate rows, and 22 repeated feature profiles when excluding `customerID`. A clean notebook rerun and provenance review remain outstanding. |
| Data cleaning | Notebook documents the cleaning decisions and retains all 7,043 rows. It converts 11 blank `TotalCharges` values to missing values without imputing them. |
| Exploratory data analysis | Notebook contains saved descriptive churn-rate comparisons and visualizations. The findings are exploratory, not causal or inferential. |
| Feature engineering and modeling | Notebook contains preprocessing pipelines, model comparisons using cross-validation, threshold analysis, and interpretation. Treat saved scores as provisional: notebook paths are machine-specific, and the test set was inspected during baseline and threshold evaluation. |
| Statistical analysis and recommendations | Not complete. No inferential conclusions or validated retention recommendations are claimed. |

The modeling notebook has a saved JSON-validation error in one diagnostic cell, but the current notebook file parses as valid JSON. The saved error output is stale and is not a model result.

## Dataset

The project uses the [Telco Customer Churn dataset by BlastChar on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Kaggle attributes the dataset context to IBM Sample Data Sets.

The raw CSV has **7,043 customer records and 21 columns**, including the `Churn` target and `customerID` identifier. Download the dataset and place the CSV at:

```text
data/raw/Telco-Customer-Churn.csv
```

The Kaggle download may use the filename `WA_Fn-UseC_-Telco-Customer-Churn.csv`; rename it locally or update the notebook path. See [`data/raw/README.md`](data/raw/README.md) for acquisition notes. Kaggle labels the data files “© Original Authors”; check the current dataset terms before redistributing the data.

Raw and processed CSVs are excluded from Git. A cleaned CSV currently exists locally at `data/processed/Telco-Customer-Churn-Cleaned.csv`, but it is not included when the repository is cloned. Regenerate it from the cleaning notebook.

## Repository layout

```text
.
├── data/
│   ├── raw/                 # Downloaded source CSV (ignored by Git)
│   └── processed/           # Generated cleaned CSV (ignored by Git)
├── docs/                    # Data dictionary, decisions, plan, and phase notes
├── learning-notes/          # Learning and interview-preparation notes
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_Exploratory_Data_Analysis.ipynb
│   └── 05_Feature Engineering&Machine Learning.ipynb
├── requirements.txt
└── README.md
```

Notebook numbering reflects the project's phase numbering; there is currently no notebook numbered `04`.

## Setup

Use Python 3.10 or newer. From the repository root, create and activate a virtual environment, then install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Place the raw CSV at the path above, then start Jupyter Lab from the repository root:

```powershell
jupyter lab
```

## Notebook workflow

Run the notebooks in phase order:

1. `notebooks/01_data_understanding.ipynb` — inspect the dataset, target, schema, missing values, and duplicates. Review the evidence and remaining checks in [`docs/phase_1_data_understanding.md`](docs/phase_1_data_understanding.md).
2. `notebooks/02_data_cleaning.ipynb` — apply the documented cleaning decisions. It preserves all rows and columns, converts `TotalCharges` to numeric, and leaves the 11 unknown charges missing. Its export cell writes `Telco-Customer-Churn-Cleaned.csv` to the notebook's working directory; move or save the output under `data/processed/` for the later notebooks.
3. `notebooks/03_Exploratory_Data_Analysis.ipynb` — explore distributions and descriptive churn rates across customer and service groups.
4. `notebooks/05_Feature Engineering&Machine Learning.ipynb` — build and evaluate initial classification pipelines. All four notebooks currently contain hardcoded `D:\CustomerChurn\...` paths; update them for your machine before running. Treat the saved evaluation as provisional until final model and threshold evaluation uses an untouched holdout or another suitably independent validation strategy.

The project dependencies are listed in [`requirements.txt`](requirements.txt): NumPy, pandas, Matplotlib, Seaborn, scikit-learn, and JupyterLab.

## Project documentation

- [`docs/project_plan.md`](docs/project_plan.md) — project phases and working principles.
- [`docs/data_dictionary.md`](docs/data_dictionary.md) — observed source fields, types, and provenance notes.
- [`docs/decisions.md`](docs/decisions.md) — recorded project decisions.
- [`docs/phase_0_audit.md`](docs/phase_0_audit.md) — audit of earlier project material.
- [`docs/phase_1_data_understanding.md`](docs/phase_1_data_understanding.md) — data-understanding scope and remaining validation.

## Current limitations

- Dataset collection period, sampling frame, and full provenance have not been independently verified.
- The 11 missing `TotalCharges` values are associated with customers whose tenure is zero; their business meaning remains unresolved.
- Identical feature profiles do not necessarily represent duplicate customers; the cleaning workflow retains them.
- IQR fences are only one outlier-screening method and do not establish that every value is valid.
- Several notebooks have saved outputs, but saved output is not a substitute for rerunning the analysis against the current raw CSV.
- Notebook data paths are hardcoded to `D:\CustomerChurn`; replace them with repository-relative paths for portability.
- The test set has already been inspected for baseline and threshold results. The saved model metrics are useful diagnostics, not a final independent performance estimate.
