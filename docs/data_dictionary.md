# Data dictionary

## Source and provenance

The acquisition source for this project is the [Telco Customer Churn dataset on Kaggle by BlastChar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). The Kaggle description says each row represents a customer, describes churn, services, account, and demographic fields, attributes its context to IBM Sample Data Sets, and links an IBM article about a newer version. The current local CSV was checked and contains 7,043 rows and 21 columns.

The types below are pandas-inferred source types. `TotalCharges` is stored as text because it includes 11 whitespace-only values; after trimming and numeric conversion, those values become missing. The Kaggle page labels the data files “© Original Authors” but does not state an open license in the page content reviewed. Do not redistribute the CSV until the current terms and original-author conditions have been confirmed. The collection period and original collection methodology are not established by the information reviewed so far.

| Field | Interpretation | Observed source type / role |
|---|---|---|
| `customerID` | Customer identifier | `object`; identifier, not a predictive feature |
| `gender` | Customer gender category | `object`; categorical |
| `SeniorCitizen` | Senior-citizen indicator (0/1) | `int64`; binary categorical |
| `Partner` | Partner indicator | `object`; categorical |
| `Dependents` | Dependents indicator | `object`; categorical |
| `tenure` | Tenure in months | `int64`; numeric discrete |
| `PhoneService` | Phone service subscription | `object`; categorical |
| `MultipleLines` | Multiple-line service category | `object`; categorical |
| `InternetService` | Internet service category | `object`; categorical |
| `OnlineSecurity` | Online security service category | `object`; categorical |
| `OnlineBackup` | Online backup service category | `object`; categorical |
| `DeviceProtection` | Device protection category | `object`; categorical |
| `TechSupport` | Technical support category | `object`; categorical |
| `StreamingTV` | Streaming TV category | `object`; categorical |
| `StreamingMovies` | Streaming movies category | `object`; categorical |
| `Contract` | Contract type | `object`; categorical |
| `PaperlessBilling` | Paperless billing indicator | `object`; categorical |
| `PaymentMethod` | Payment method category | `object`; categorical |
| `MonthlyCharges` | Monthly charges amount | `float64`; numeric |
| `TotalCharges` | Total charges amount | `object` in source; convert to numeric after trimming whitespace |
| `Churn` | Churn outcome | `object`; binary target (`No`, `Yes`) |

The identifier should be excluded from predictive features, but retained during quality checks so records can be investigated without confusing identical feature profiles with identical customers. `No internet service` and `No phone service` are observed service categories, not missing-value markers.
