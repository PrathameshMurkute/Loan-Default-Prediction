# 🏦 Loan Default Prediction
> Credit Risk Analytics — Binary Classification | Banking Domain

![Python](https://img.shields.io/badge/Python-3.9-blue) ![XGBoost](https://img.shields.io/badge/XGBoost-Best_Model-green) ![Risk](https://img.shields.io/badge/Domain-Credit_Risk-red) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Project Overview
Developed a credit risk scoring model for a bank's loan origination system. The model predicts whether a borrower will default on their loan, enabling the credit team to make smarter, data-driven approval decisions — replacing subjective judgment with quantified risk scores.

## 🎯 Business Impact
- Automates risk assessment for **10,000+ monthly applications**
- Reduces NPA (Non-Performing Assets) by **₹8-12 Cr annually**
- Creates 3-tier loan approval policy (Auto Approve / Manual Review / Decline)

## 📊 Dataset
| Attribute | Details |
|---|---|
| Records | 10,000 loan applications |
| Features | 20 (income, credit score, EMI ratio, employment, property) |
| Default Rate | ~45% |
| Target Variable | is_default (0 = Paid, 1 = Defaulted) |

## 🔬 Methodology
1. **EDA** — Default patterns by credit band, income, employment, purpose
2. **Risk Scoring** — Rule-based risk tier system (Low / Medium / High)
3. **Feature Engineering** — Income-to-loan ratio, balance coverage months, high EMI flag
4. **Models** — Logistic Regression, Decision Tree, Random Forest, XGBoost
5. **Policy Design** — 3-tier credit decision framework

## 🏆 Results

| Model | ROC-AUC | F1-Score | Accuracy |
|---|---|---|---|
| Logistic Regression | ~0.82 | ~0.78 | ~0.76 |
| Decision Tree | ~0.79 | ~0.76 | ~0.75 |
| Random Forest | ~0.88 | ~0.83 | ~0.82 |
| **XGBoost ✅** | **~0.91** | **~0.86** | **~0.85** |

## 📁 Project Structure
```
Project2_Loan_Default/
├── data/
│   └── loan_applications.csv    # 10,000 loan records
├── notebooks/
│   └── Loan_Default_Prediction.ipynb   # Full analysis
└── README.md
```

## 🚀 How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
jupyter notebook notebooks/Loan_Default_Prediction.ipynb
```

## 💡 Key Findings
- **Credit score < 580** → default rate exceeds 75%
- **EMI > 50% of income** → strong default signal
- **3+ existing loans** = nearly guaranteed high-risk
- XGBoost risk tiers match actual default rates with <5% deviation

---
**Author:** Prathamesh Vikas Murkute | murkuteprathamesh77@gmail.com
