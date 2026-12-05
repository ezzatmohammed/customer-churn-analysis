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
