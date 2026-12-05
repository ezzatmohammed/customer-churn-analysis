# Phase 1 — Data understanding

## Status

In progress. The notebook [`notebooks/01_data_understanding.ipynb`](../notebooks/01_data_understanding.ipynb) is the reproducible inspection workflow. The current analysis results are pending notebook execution and review. No numbers in this document should be treated as verified until recorded from the current raw CSV.

## Scope of the notebook

The notebook is diagnostic and leaves the raw data unchanged. It is designed to inspect:

- Dataset shape, sample rows, column names, stored types, non-null counts, and distinct values.
- Whether the customer identifier is missing or repeated.
- Exact repeated rows, repeated identifiers, and repeated feature profiles without the identifier as three different checks.
- Churn label counts and proportions.
- Parser-recognized missing values and blank or whitespace-only strings.
- Values in `TotalCharges` that fail a diagnostic numeric conversion, with related customer ID and tenure for investigation.
- Category levels and descriptive ranges of numeric columns.

The notebook can be run with the kernel working directory at either the repository root or `notebooks/`.

## Results

Pending. Add concise tables or values only after running the notebook and checking the output against the source CSV. For every issue, record the evidence reviewed; do not decide to drop, impute, or recode observations in this phase.

## Questions to resolve

- Does each row represent a customer, and is `customerID` present and unique?
- Are any repeated rows exact duplicate records, repeated IDs, or merely identical feature profiles for different customers?
- Which raw `TotalCharges` values fail numeric conversion, and how do they relate to tenure and other fields?
- Are target values complete and limited to expected categories?
- What are the collection period and original collection methodology? The project acquisition source is the [Kaggle dataset by BlastChar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), which attributes context to IBM Sample Data Sets; this does not by itself establish those details.
- What terms apply to using or redistributing the source data? Kaggle labels the files “© Original Authors”; verify current terms before redistribution.
- Do category levels and numeric ranges match the documented schema?

## Phase exit criteria

- Notebook outputs have been reviewed and rerun from a clean kernel.
- The actual schema and target labels are described using observed values.
- Missingness, blanks, identifier uniqueness, and duplicate checks are documented with results.
- Unusual values have documented follow-up questions; cleaning decisions remain for Phase 2.
- Data provenance and unresolved limitations are recorded without unsupported claims.
