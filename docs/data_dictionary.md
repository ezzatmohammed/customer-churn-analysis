# Data dictionary

## Source and provenance

The acquisition source for this project is the [Telco Customer Churn dataset on Kaggle by BlastChar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). The Kaggle description says each row represents a customer, describes churn, services, account, and demographic fields, attributes its context to IBM Sample Data Sets, and links an IBM article about a newer version. Kaggle describes the raw file as 7,043 rows and 21 columns; the local CSV still needs to be checked by running the Phase 1 notebook.

The previous notebook describes 21 source columns. This remains a preliminary inventory until checked against the actual CSV. The Kaggle page labels the data files “© Original Authors” but does not state an open license in the page content reviewed. Do not redistribute the CSV until the current terms and original-author conditions have been confirmed. The collection period and original collection methodology are not established by the information reviewed so far.

| Field | Preliminary interpretation | Type to verify |
|---|---|---|
| `customerID` | Customer identifier | Identifier |
| `gender` | Customer gender category | Categorical |
| `SeniorCitizen` | Senior-citizen indicator (0/1) | Binary categorical |
| `Partner` | Partner indicator | Binary categorical |
| `Dependents` | Dependents indicator | Binary categorical |
| `tenure` | Tenure in months | Numeric discrete |
| `PhoneService` | Phone service subscription | Categorical |
| `MultipleLines` | Multiple-line service category | Categorical |
| `InternetService` | Internet service category | Categorical |
| `OnlineSecurity` | Online security service category | Categorical |
| `OnlineBackup` | Online backup service category | Categorical |
| `DeviceProtection` | Device protection category | Categorical |
| `TechSupport` | Technical support category | Categorical |
| `StreamingTV` | Streaming TV category | Categorical |
| `StreamingMovies` | Streaming movies category | Categorical |
| `Contract` | Contract type | Categorical |
| `PaperlessBilling` | Paperless billing indicator | Categorical |
| `PaymentMethod` | Payment method category | Categorical |
| `MonthlyCharges` | Monthly charges amount | Numeric continuous |
| `TotalCharges` | Total charges amount | Numeric, source encoding to verify |
| `Churn` | Churn outcome; candidate target | Binary categorical |

The identifier should be excluded from predictive features, but retained during quality checks so records can be investigated without confusing identical feature profiles with identical customers.
