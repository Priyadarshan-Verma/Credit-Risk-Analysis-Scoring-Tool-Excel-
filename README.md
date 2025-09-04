# Credit Risk Analysis \& Scoring Tool (Excel)

## 📌Project Overview



This project demonstrates an end-to-end credit risk analysis workflow using Excel. The goal is to predict whether a loan applicant will default based on their financial and credit profile. It includes:



Data cleaning and feature engineering



Logistic regression modeling (fitted with Excel Solver)



Evaluation using standard metrics (Accuracy, Precision, Recall, F1)



A ready-to-use scoring tool for new loan applicants



The project is entirely Excel-based, making it accessible to analysts, bankers, or interns without programming experience.



## 🗂Dataset



The dataset contains 1,000 customers with the following fields:



| Column      | Description                                      |

| ----------- | ------------------------------------------------ |

| CustomerID  | Unique identifier (CUST000001 – CUST001000)      |

| Income      | Annual income (\\$20,000 – \\$200,000)             |

| LoanAmount  | Loan amount (\\$6,400 – \\$657,700)                |

| LoanTerm    | Loan term in months (12, 24, 36, 48, 60, 72, 84) |

| CreditScore | Credit score (300 – 850)                         |

| Default     | Target variable: 0 = No Default, 1 = Default     |

Additional engineered features:



MonthlyIncome = Income / 12

LoanToIncomeRatio (LTI) = LoanAmount / Income

MonthlyEMI = PMT(AnnualRate/12, LoanTerm, -LoanAmount)

DebtServiceRatio (DSR) = MonthlyEMI / MonthlyIncome

Scaled Income/LoanAmount, Centered CreditScore

Loan term dummies (Term\_24, Term\_36, Term\_48, Term\_60, Term\_Long)



## **Workflow Steps**

##### 1\. Data Cleaning



Check for missing or out-of-range values



Remove duplicates



Flag and fix inconsistent entries



##### 2\. Feature Engineering



Calculate MonthlyIncome, LTI, MonthlyEMI, DSR



Scale features for better model stability



Create credit score bands for exploratory analysis



Create loan term dummy variables, combine rare terms (Term\_Long)



##### 3\. Train/Test Split



Random 70/30 split for model fitting and evaluation



##### 4\. Logistic Regression Model



Built in Excel using Solver



Features used: ScaledIncome, ScaledLoanAmount, DSR, CenteredCreditScore, Term dummies (24,36,48,60, Long)



Optimized log-likelihood to fit coefficients



Handled sparse loan term categories to prevent extreme coefficients



##### 5\. Evaluation Metrics



Confusion matrix computed for Test set



Metrics: Accuracy, Precision, Recall, F1 Score



Business interpretation: high TN (safe customers), moderate FN (some risky customers missed)



##### 6\. Scoring Tool / Dashboard



Ready-to-use Excel sheet for scoring new applicants



Users input: Income, LoanAmount, LoanTerm, CreditScore



Automatic calculation: LinearPred → Probability → Decision



Threshold-based decision: Prob >= 0.5 → "Reject / High Risk", else "Approve / Low Risk"



Includes conditional formatting and dropdown validation for better UX



Example Scoring Workflow



Open ScoringTool sheet



Enter:



Income = 50,000



LoanAmount = 150,000



LoanTerm = 60



CreditScore = 640



Excel calculates:



MonthlyEMI, DSR, Scaled features



Probability of Default



Decision label ("Reject / High Risk" or "Approve / Low Risk")



### 📝Key Insights



Higher income and credit score reduce default risk



Larger loans and higher DSR increase risk



Sparse loan terms require careful handling (e.g., Term\_Long)



Logistic regression in Excel is practical for small datasets and can be deployed for operational scoring



### 💻How to Use



Open the Excel workbook



Go to ScoringTool



Enter customer data in input fields



Check Probability and Decision outputs



Optional: log scores in ScoringLog sheet for records



### 📂File Structure



RawData: Original dataset



CleanData: Cleaned and feature-engineered data



Model: Coefficient table and Solver setup



Evaluation: Confusion matrix and metrics



ScoringTool: Ready-to-use scoring template / dashboard



### ⚡Technologies



Microsoft Excel (Formulas, Tables, Data Validation, Conditional Formatting, Solver)



### 🧮Model Coefficients

| Feature                       | Coefficient | Interpretation                                            |

| ----------------------------- | ----------- | --------------------------------------------------------- |

| Intercept                     | -1.19       | Base log-odds of default when all features are 0          |

| ScaledIncome                  | -0.00545    | Higher income slightly reduces default risk               |

| ScaledLoanAmount              | 0.00120     | Larger loans slightly increase default risk               |

| DebtServiceRatio (DSR)        | 0.24743     | Higher DSR increases default risk significantly           |

| CenteredCreditScore           | -0.01182    | Higher credit score reduces default risk                  |

| Term\\\_24                      | 0.03        | Slight increase in risk relative to base term (12 months) |

| Term\\\_36                      | 0.04        | Slight increase in risk relative to base term             |

| Term\\\_48                      | 0.02        | Slight increase in risk relative to base term             |

| Term\\\_60                      | 0.05        | Slight increase in risk relative to base term             |

| Term\\\_Long (72 \& 84 combined) | 0.01        | Minimal effect; stable due to combined category           |



Notes:

Term\_Long combines 72- and 84-month loans to avoid sparse category issues

Positive coefficient → increases default risk; negative → decreases default risk

Use Probability = 1 / (1 + EXP(-LinearPred)) to convert log-odds to probability















