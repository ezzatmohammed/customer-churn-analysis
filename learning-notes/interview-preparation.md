# Learning and interview notes

This document is for understanding and interview practice. Reproducible project methods and findings belong in the repository's `docs/` and analysis artifacts.

## Phase 0: auditing prior analysis

### Why revalidate saved notebook outputs?

Notebook outputs can be stale relative to the current code or dataset. Re-running from a clean kernel and comparing against the raw file checks that the displayed result follows from the current analysis. An output is evidence of a prior execution, not proof of reproducibility by itself.

### Why retain the identifier during data-quality checks?

An identifier helps distinguish repeated records from different customers who happen to share the same measured attributes. Dropping the ID before checking duplicates can turn distinct customers into indistinguishable rows. The ID should generally not be a model feature, since it may not generalize and can encode arbitrary identity.

### Why report churn rates as well as counts?

A group with many churned customers may simply be large. The within-group churn rate is `churned customers in group / all customers in group`. Counts describe workload or volume; rates describe the observed proportion at risk. Both are useful but answer different questions.

### Interview prompts

- How would you distinguish duplicate customer records from customers with identical feature values?
- Why can a count plot give a misleading impression of churn risk across differently sized groups?
- What would you verify before deciding how to handle missing `TotalCharges` values?
- Why does an observed association between contract type and churn not prove that contract type causes churn?

## Phase 1: understanding the raw data

### Unit of observation and identifier

Before analysis, state what one row represents. An identifier can help detect repeated records and support investigation, while still being excluded from predictive features. A row with the same feature values as another row does not necessarily represent the same entity.

### Missing values and blank strings

Missingness may be encoded as a parser-recognized null, an empty string, whitespace, or a special label. Inspect raw values before deciding how to handle them. A failed numeric conversion is a diagnostic signal: inspect the original value and related fields before choosing a transformation.

### Type versus meaning

A stored dtype describes representation, not necessarily analytical meaning. For example, a 0/1 column may represent two categories even though it is numeric. Conversely, a numeric quantity stored as text may need conversion after its unusual values are understood.

### Dataset provenance and reuse

Record both where a project obtained a dataset and what the dataset page says about its original attribution. Those are related but not identical: a Kaggle copy can be the acquisition source while naming IBM Sample Data Sets as the source context. Dataset availability does not automatically grant permission to redistribute it. Check the current terms and retain attribution.

### Interview prompts

- What is the unit of observation in this dataset, and how would you verify it?
- Why should you distinguish a blank string from a missing value?
- How do you investigate a numeric field that is stored as text without silently losing information?
- What is the difference between a field's stored data type and its analytical role?
