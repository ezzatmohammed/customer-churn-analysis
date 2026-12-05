# Data dictionary

The previous notebook describes 21 source columns. This is a preliminary inventory based on the standard Telco Customer Churn schema. The Phase 1 notebook is intended to check the actual CSV columns, values, and stored types. Until those outputs are reviewed, definitions and category semantics remain preliminary and should be verified against authoritative dataset documentation where available.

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
