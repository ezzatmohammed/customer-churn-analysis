# Phase 1 — Data understanding

## Status

In progress. The local raw CSV was checked and the saved findings in [`notebooks/01_data_understanding.ipynb`](../notebooks/01_data_understanding.ipynb) agree on the key quality results below. The notebook itself still needs a clean-kernel rerun; its hardcoded `D:\CustomerChurn\...` path prevents portable execution. Dataset collection details and full provenance also remain unverified.

## Scope of the notebook

The notebook is diagnostic and leaves the raw data unchanged. It is designed to inspect:

- Dataset shape, sample rows, column names, stored types, non-null counts, and distinct values.
- Whether the customer identifier is missing or repeated.
- Exact repeated rows, repeated identifiers, and repeated feature profiles without the identifier as three different checks.
- Churn label counts and proportions.
- Parser-recognized missing values and blank or whitespace-only strings.
- Values in `TotalCharges` that fail a diagnostic numeric conversion, with related customer ID and tenure for investigation.
- Category levels and descriptive ranges of numeric columns.

The notebook's data-loading cell currently uses an absolute path, so the working directory alone does not make it portable.

## Results

The checks below were confirmed against the current local raw CSV:

| Check | Observed result |
|---|---|
| Shape | 7,043 rows and 21 columns |
| Target `Churn` | `No`: 5,174 (73.46%); `Yes`: 1,869 (26.54%) |
| Parser-recognized missing values | 0 in the raw CSV |
| Blank `TotalCharges` strings | 11; all occur with `tenure = 0` and `Churn = No` |
| Exact duplicate rows | 0 |
| Repeated `customerID` values | 0 |
| Repeated feature profiles excluding `customerID` | 22 duplicated rows; these do not establish duplicate customers |
| Numeric ranges | No negative values identified in `tenure`, `MonthlyCharges`, or numeric-converted `TotalCharges` in the notebook checks |

The 11 `TotalCharges` entries are whitespace-only, which explains why the CSV parser does not initially count them as missing. These checks describe the current local file; rerun the notebook against the downloaded source before treating saved notebook outputs as reproducible project results. No cleaning decision is made in this phase.

## Questions to resolve

- Does each row represent a customer, and is `customerID` present and unique? The Kaggle description says each row is a customer; the local identifier is complete and unique.
- Are any repeated rows exact duplicate records, repeated IDs, or merely identical feature profiles for different customers?
- Which raw `TotalCharges` values fail numeric conversion, and how do they relate to tenure and other fields?
- Are target values complete and limited to expected categories? The current file has no missing target values and only `No` and `Yes`.
- What are the collection period and original collection methodology? The project acquisition source is the [Kaggle dataset by BlastChar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), which attributes context to IBM Sample Data Sets; this does not by itself establish those details.
- What terms apply to using or redistributing the source data? Kaggle labels the files “© Original Authors”; verify current terms before redistribution.
- Do category levels and numeric ranges match the documented schema?

## Phase exit criteria

- Notebook outputs have been rerun from a clean kernel against the current raw CSV.
- The actual schema and target labels are described using observed values.
- Missingness, blanks, identifier uniqueness, and duplicate checks are documented with results; these need confirmation by a clean notebook rerun.
- Unusual values have documented follow-up questions; cleaning decisions remain for Phase 2.
- Data provenance and unresolved limitations are recorded without unsupported claims.
