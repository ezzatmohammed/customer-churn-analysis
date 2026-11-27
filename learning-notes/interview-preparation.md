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
