# Customer Churn Analysis — Telco Industry

End-to-end analysis of customer churn on the IBM Telco dataset (7,043 customers), from raw-data cleaning in Python to an executive-style interactive dashboard in Tableau Public.

**🔗 [View the live interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/federico.ordonselli/viz/Churn_Telco_17773067077090/CustomerChurnAnalysis)**

![Dashboard preview](dashboard_preview.png)

---

## Project goals

- Identify the strongest behavioral and contractual drivers of customer churn.
- Quantify the financial exposure (Monthly Recurring Revenue at risk).
- Surface high-risk customer segments to prioritize retention actions.
- Translate the analysis into clear, actionable business recommendations rather than vanity metrics.

## Tech stack

- **Python 3.14** (pandas) — data cleaning and feature engineering
- **Jupyter Notebook** (in VS Code) — exploratory workflow
- **Tableau Public** — interactive dashboard

## Repository structure

```
telco-churn-analysis/
├── 01_data_cleaning.ipynb       # Cleaning + feature engineering notebook
├── data/
│   ├── telco_raw.csv            # Original dataset (IBM/Kaggle)
│   └── telco_clean.csv          # Cleaned dataset, input for Tableau
├── dashboard_preview.png        # Static preview of the live dashboard
└── README.md
```

## Data cleaning — what was done and why

The raw dataset looks deceptively clean (`isnull().sum()` reports zero missing values everywhere), but a closer inspection surfaces three issues. Each fix was a deliberate decision, not a default.

**1. `TotalCharges` was a string, not a number.** Eleven rows contained an invisible whitespace instead of a numeric value — these were brand-new customers with `tenure = 0` who hadn't completed their first billing cycle. I converted the column to numeric and imputed those eleven values to `0` rather than dropping the rows: the value is semantically correct (a customer who joined yesterday *has* spent zero in total), and dropping them would have removed the early-churn segment, which is the most operationally critical group for a telco.

**2. `SeniorCitizen` was encoded as 0/1 while every other binary column used "Yes"/"No".** Mapped to "Yes"/"No" for visual consistency in the dashboard. Used `.map()` rather than `.replace()` because `.map()` surfaces unexpected values as `NaN` — a defensive choice.

**3. Added `ChurnNumeric` (0/1) alongside the original `Churn` column.** Keeping both lets the dashboard use the readable "Yes/No" version in filters while computing churn rate as a clean `AVG()` aggregation.

**Feature engineering** — Added `TenureBucket` (`pd.cut` with bins `[-1, 12, 24, 48, 72]`) to enable a clean breakdown by customer lifecycle stage. The `-1` lower bound is intentional: `pd.cut` defaults to left-exclusive intervals, so starting at `0` would silently drop the new customers — exactly the segment I argued was most important to keep.

**Sanity check** — overall churn rate after cleaning: **26.54%**, matching the canonical benchmark for this dataset.

## Dashboard structure

The dashboard is laid out as a top-down executive narrative.

**KPI header** — four numbers that frame the business problem in one glance: total customers (7,043), customers lost (1,869), churn rate (26.54%), and Monthly Recurring Revenue at risk (€139,131).

**Driver analysis (2×2 grid)** — four views isolating the strongest churn drivers:
- Churn rate by contract type
- Churn rate by tenure bucket
- Churn rate by internet service × online security (heatmap)
- Churn rate by payment method

A consistent red color scale across all views makes severity comparable at a glance.

**Insights & recommendations** — a textual block translating findings into business actions, not just observations.

## Key findings

- **Contract type is the strongest single predictor of churn.** Month-to-month customers churn at 42.7%, versus 2.8% on two-year contracts — roughly 15× higher.
- **The first 12 months are the critical retention window.** 47.4% of customers in the 0–12-month tenure bucket churn, dropping to under 10% after four years.
- **A specific high-risk segment stands out:** Fiber Optic customers without Online Security churn at 49.4% — nearly double the dataset average. This is both a retention problem and a cross-sell opportunity.
- **Electronic check is a leading indicator, not a cause.** Customers paying by electronic check churn at 45.3% versus 15–19% on automatic methods. The payment method works as a proxy for low-engagement customers rather than as a causal driver — switching them to autopay would not, on its own, reduce churn.

## Recommendations

1. Prioritize converting month-to-month customers to annual contracts via loyalty discounts and bundled offers.
2. Invest in proactive onboarding and customer-success touchpoints in the first 90 days.
3. Launch a targeted Online Security upsell campaign on the Fiber Optic segment — addresses both revenue and retention.
4. Use payment method as a flag to trigger proactive retention outreach, not as a target for payment-method conversion.

## Limitations and next steps

- The dataset is a static snapshot; no temporal information about *when* customers churned.
- Several drivers (contract type, tenure, payment method) are likely correlated. A logistic regression or tree-based model would help isolate the independent contribution of each factor and quantify segment-level risk more precisely.
- A natural extension would be a customer-level churn probability score, surfaced in the dashboard as an additional drill-down view.

---

## About me

**Federico Ordonselli** — aspiring data analyst with a background in aviation security.
🔗 [LinkedIn](https://www.linkedin.com/in/federico-ordonselli-aa7363226)
