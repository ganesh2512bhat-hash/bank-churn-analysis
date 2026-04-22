# 🏦 Bank Customer Churn Analysis

An end-to-end exploratory data analysis project investigating why retail bank customers leave — and what the business can do about it.

---

## 📌 Problem Statement

Customer churn is one of the most costly challenges in retail banking. Acquiring a new customer costs 5–7× more than retaining one. This project analyses a dataset of 10,000 bank customers to uncover **who churns, why they leave, and which segments are highest risk**.

---

## 📁 Repository Structure

```
bank-churn-analysis/
│
├── bank_churn_analysis.ipynb   # Main analysis notebook
├── bank_churn.csv              # Dataset (10,000 customers, 12 features)
├── plots/                      # Exported visualisations
│   ├── 01_churn_overview.png
│   ├── 02_demographics.png
│   ├── 03_behaviour.png
│   ├── 04_financial.png
│   └── 05_correlation.png
└── README.md
```

---

## 📊 Dataset

Synthetic dataset modelled on real-world bank churn patterns.

| Feature | Description |
|---|---|
| `customer_id` | Unique customer identifier |
| `credit_score` | Customer credit score (400–850) |
| `geography` | Country: France, Germany, Spain |
| `gender` | Male / Female |
| `age` | Customer age (18–80) |
| `tenure` | Years as a customer (0–14) |
| `balance` | Account balance (€) |
| `num_products` | Number of bank products held |
| `has_credit_card` | 1 = yes, 0 = no |
| `is_active_member` | 1 = active, 0 = inactive |
| `estimated_salary` | Annual salary estimate (€) |
| `churn` | **Target** — 1 = churned, 0 = retained |

---

## 🔍 Key Findings

| Finding | Business Impact |
|---|---|
| Overall churn rate ~10.7% | ~1,070 customers lost — revenue at risk |
| Germany has the highest churn rate | Regional competitive/product issue |
| Inactive members churn at ~2× the rate | Inactivity is the strongest leading indicator |
| Customers with 3–4 products churn most | Multi-product complexity causing friction |
| Churners hold **higher** average balances | High-value customers are leaving |
| Age 45–60 shows the highest churn spike | Life-stage transitions driving exits |

---

## 💡 Recommendations

1. **Inactivity trigger** — Launch re-engagement campaign at 60-day inactivity
2. **Germany focus** — Investigate local competition; personalise product offers
3. **Multi-product onboarding review** — Reduce complexity for 3+ product customers
4. **High-risk segment targeting** — Inactive + German + 3+ products + age 45+ churns at far above average; targeted outreach here has highest ROI

---

## 🚀 Next Steps

- Build a classification model (Random Forest / XGBoost) to score churn probability in real time
- Add customer lifetime value weighting to prioritise interventions by financial impact
- Design an A/B test for the high-risk segment identified in the analysis
- Survival analysis (Kaplan-Meier) to model *when* customers are most likely to leave

---

## 🛠 Tech Stack

- **Python 3.10**
- `pandas` — data manipulation
- `numpy` — numerical operations
- `matplotlib` + `seaborn` — visualisation
- `Jupyter Notebook` — interactive analysis

---

## ▶️ How to Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/bank-churn-analysis.git
cd bank-churn-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Create the plots directory
mkdir -p plots

# Launch the notebook
jupyter notebook bank_churn_analysis.ipynb
```

---

## 👤 Author

**Ganesh Bhat**  
Data Analyst | [LinkedIn](https://linkedin.com/in/YOUR_HANDLE) | [GitHub](https://github.com/YOUR_USERNAME)
