## Loan Default Risk Prediction  
## End-to-end machine learning project to predict loan default risk using real-world data.


## Problem Statement
Loan default is not just a prediction problem — it is a **financial risk decision problem**.

Banks lose money when:
- High-risk applicants are approved (false negatives)
- Low-risk applicants are rejected (false positives)

This project focuses on **identifying high-risk loan applicants early**, with an emphasis on minimizing costly defaults rather than maximizing overall accuracy.


## Business Objective
Build a machine learning model that helps credit teams:
- Flag applicants with **high default risk**
- Support **risk-based loan approval decisions**
- Reduce financial exposure from non-performing loans


## Dataset Summary
- **Source:** Home Credit Default Risk Dataset (Kaggle)
- **Records:** ~65,000 loan applications
- **Features:** 120+ demographic & financial attributes
- **Target Variable:**
  - `0` → No Default  
  - `1` → Default  

**Key Challenge:**  
The dataset is **highly imbalanced (~8% defaulters)**, which makes accuracy a misleading metric.


## Key Design Decisions
Instead of optimizing for accuracy, this project prioritizes:

- **Recall for defaulters** → Missing a defaulter is costly
- **ROC-AUC** → Measures model’s ability to separate risk levels
- **Business interpretability** → Model outputs must support decisions


## Project Approach

## 1️⃣ Data Cleaning
- Removed features with excessive missing values
- Treated remaining missing values using statistically meaningful strategies
- Ensured data consistency for downstream modeling


## 2️⃣ Exploratory Data Analysis (EDA)
Key findings:
- Applicants with low income-to-credit ratios showed higher default risk
- Loan amount and repayment-related features strongly influenced defaults
- Financial stability indicators mattered more than demographic features


## 3️⃣ Feature Engineering
- Created ratio-based financial indicators
- Encoded categorical variables
- Scaled numerical features for model stability


## 4️⃣ Model Training
Models evaluated:
- Logistic Regression (baseline & interpretability)
- Random Forest (non-linear patterns)

Class imbalance was addressed using **class-weighting techniques**.


## 5️⃣ Model Evaluation
Evaluation focused on:
- Recall (Default class)
- ROC-AUC score
- Confusion matrix analysis


**Final Model Choice:**  
Selected the model that best minimized **false negatives**, aligning with real-world credit risk priorities.


## Results & Impact
- Improved identification of high-risk applicants
- Reduced likelihood of approving loans to potential defaulters
- Demonstrated how ML can support **risk-aware financial decisions**


## Limitations
- Model performance depends on historical data quality
- Economic changes may affect default behavior
- Further monitoring is required for production deployment


## Future Improvements
- Hyperparameter tuning
- Model explainability using SHAP
- Deployment as a credit risk scoring API


## Author
**Geethika**  
Aspiring Data Scientist | Data Analyst | Machine Learning Enthusiast

