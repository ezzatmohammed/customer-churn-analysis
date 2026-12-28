# Decision log

## 2026-11-27 — Separate project artifacts from learning notes

**Decision:** Keep reproducible analysis and project documentation in the repository, and keep concepts, reasoning, mistakes, and interview preparation in `learning-notes/`.

**Reason:** They have different purposes: one supports reproduction and review of the analysis, the other supports the learner's understanding and interview practice.

## 2026-11-27 — Exclude raw data from Git

**Decision:** Store the local CSV under `data/raw/` and ignore raw and processed data files.

**Reason:** Avoid publishing dataset contents without confirming its source terms. Document acquisition steps instead.

## 2026-11-27 — Preserve previous notebooks outside the new project

**Decision:** Leave the old notebooks in `D:\Customer Churn v0` and use them only as references.

**Reason:** The project brief asks for a rebuild and preservation of the original files.

## 2026-12-05 — Keep Phase 1 diagnostic

**Decision:** The data-understanding notebook reports schema and quality diagnostics but does not alter the raw dataset or make cleaning choices.

**Reason:** We need to inspect the evidence and understand unusual values before choosing how to handle them. This keeps data understanding separate from cleaning and avoids encoding unreviewed assumptions as transformations.

## 2026-12-05 — Record Kaggle as the dataset acquisition source

**Decision:** Cite the BlastChar Telco Customer Churn Kaggle dataset as this project's acquisition source and preserve the attribution to IBM Sample Data Sets stated on that page.

**Reason:** This is the source URL supplied for the local dataset. Kaggle's page labels the files “© Original Authors,” so the repository documents the attribution and asks users to confirm current terms before redistributing raw data. The collection period and complete provenance remain unverified.

## 2026-12-28 — Preserve blank `TotalCharges` values during cleaning

**Decision:** Trim and convert `TotalCharges` to numeric, retain all 7,043 records, and leave the 11 whitespace-only source values missing; do not impute or drop those rows.

**Reason:** All 11 affected records have zero tenure and `Churn = No`, but their exact business meaning has not been independently confirmed. The cleaning notebook should not encode an unverified assumption.

## 2026-12-28 — Retain repeated feature profiles

**Decision:** Keep the 22 repeated feature profiles found after excluding `customerID`; do not treat them as duplicate customer records.

**Reason:** The customer identifiers are unique, and equal feature values do not establish that two records represent the same customer.

## 2026-12-28 — Treat current model results as exploratory

**Decision:** Use cross-validation on the training split for initial model comparison and out-of-fold training predictions for threshold selection. Treat test-set scores as diagnostic until evaluation is repeated with a suitably independent holdout.

**Reason:** The test set has been inspected for baseline and threshold comparisons, and the 70% recall target is an illustrative analysis assumption rather than an agreed business requirement.
