# Loan Default Prediction Capstone

## Overview
This project builds a robust, interpretable machine learning model to predict loan default risk for home equity loans. Using the HMEQ dataset, it demonstrates the full data science workflow: data cleaning, EDA, feature engineering, model building, evaluation, and business recommendations.

## Dataset
- **hmeq_loan_prediction.csv**: 5,960 real-world loan applicant records, 12 input variables.
- **Target**: BAD (1 = defaulted, 0 = repaid)
- **Key Features**: LOAN, MORTDUE, VALUE, REASON, JOB, YOJ, DEROG, DELINQ, CLAGE, NINQ, CLNO, DEBTINC
- **Source**: See links below.

## Project Structure
- `FINAL_SUBMISSION_CAPSTONE_IRISH_LEVI_Loan_default_prediction.ipynb`: Main notebook with code, analysis, and results.
- `FINAL_SUBMISSION_CAPSTONE_IRISH_LEVI_Loan_default_prediction.html`: Exported HTML report.
- `Loan_Default_Presentation_IRISH_LEVI.pptx`: Project summary presentation.

## Approach
- **Data Cleaning**: Median/mode imputation for missing values, IQR capping for outliers.
- **EDA**: Explored distributions, relationships, and key drivers of default.
- **Feature Engineering**: Selected and transformed features, addressed class imbalance with SMOTE.
- **Modeling**: Compared Logistic Regression, Decision Tree, and Random Forest (default and tuned).
- **Evaluation**: Used Accuracy, Precision, Recall, F1-Score, ROC-AUC. Random Forest (tuned) was best.
- **Business Recommendations**: Actionable insights for integrating the model into loan workflows.

## Results
| Model                | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|----------------------|----------|-----------|--------|----------|---------|
| Logistic Regression  | 65%      | 87%       | 65%    | 75%      | 68%     |
| Decision Tree        | 85%      | 93%       | 88%    | 90%      | 82%     |
| Random Forest        | 92%      | 95%       | 95%    | 95%      | 96%     |

- **Random Forest (Tuned)**: Best balance of recall and precision, ideal for deployment.
- **Key predictors**: DEBTINC, LOAN, VALUE, DEROG, DELINQ, YOJ.

## Key Insights
- Higher debt-to-income ratio, larger loan amounts, lower property value, more derogatory/delinquent credit lines, and shorter job tenure increase default risk.
- Outlier/missing value treatment and SMOTE improved model performance.
- Ensemble methods (Random Forest) outperformed simpler models, especially in recall.

## Business Recommendations
- Integrate the Random Forest model into the loan approval process for real-time risk scoring.
- Fast-track low-risk applicants; flag high-risk ones for further review.
- Retrain the model every 6–12 months with new data.
- Use model outputs for both predictive and prescriptive analytics.

## How to Use
1. Open the notebook in Jupyter or VS Code.
2. Run all cells to reproduce the analysis and results.
3. Review the presentation for a high-level summary.
4. Use the code as a template for similar credit risk modeling projects.

## Dataset Origin
The HMEQ (Home Equity Loan) dataset is widely used for credit risk modeling and is available from multiple sources. The most authoritative and original source is SAS Institute, Inc. It is also available for download and reference at:
- [SAS HMEQ Dataset Documentation (PDF)](https://support.sas.com/resources/papers/proceedings/proceedings/sugi31/113-31.pdf)
- [Kaggle: Home Equity Loan Default Prediction (HMEQ)](https://www.kaggle.com/datasets/ajay1735/hmeq-data)

## Author
Irish Levi

## License
This project is for educational purposes only.