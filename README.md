# MTN-Churn-Analysis
# MTN Nigeria Customer Churn Analysis
An end-to-end churn analysis of MTN Nigeria subscriptions (January-March 2025): exploratory data analysis and statistical testing in Python, an interactive Power BI dashboard, and a presentation of the findings and recommendations.

---

## Table of Contents
1. [Business Context](#business-context)
2. [Business Objectives](#business-objectives)
3. [Dataset](#dataset)
4. [Tools and Methods](#tools-and-methods)
5. [Key Findings](#key-findings)
6. [Dashboard](#dashboard)
7. [Recommendations](#recommendations)
8. [Limitations](#limitations)
9. [Repository Structure](#repository-structure)
10. [Author](#author)

---

## Business Context

MTN Nigeria Communications Plc is Nigeria's largest mobile network operator. It is headquartered in Lagos, was founded in 2000, is listed on the Nigerian Exchange, and is a subsidiary of MTN Group. Nigeria's telecom market is dominated by two large operators, so every customer MTN loses is also a customer gained by a rival.

In the data analysed (974 subscriptions, 496 customers, January–March 2025), **29.16% of subscriptions churned (284)**. The company cannot yet tell where churn concentrates or why, so retention efforts risk being broad and expensive instead of targeted.

## Business Objectives

1. Quantify churn and the revenue it removes, overall and by state, device, plan and tenure.
2. Identify which factors are linked to churn and which are not, and rank the stated reasons for leaving.
3. Pinpoint the high-churn states and customer groups where retention effort has the most impact.
4. Deliver a churn dashboard so progress can be tracked over time.

## Dataset

- **Source:** [MTN Nigeria Customer Churn on Kaggle](https://www.kaggle.com/datasets/oluwademiladeadeniyi/mtn-nigeria-customer-churn) (`mtn_customer_churn.csv`)
- **Size:** 974 rows (subscriptions) × 17 columns, 496 unique customers
- **Period:** single-period sample, January–March 2025
- **Coverage:** 35 locations (34 states + FCT), 4 device types, 21 subscription plans

| Category | Columns |
|:---|:---|
| Customer profile | `customer_id`, `full_name`, `age`, `gender` |
| Geography | `state` |
| Product and subscription | `date_of_purchase`, `mtn_device`, `subscription_plan` |
| Usage and financials | `unit_price`, `number_of_times_purchased`, `total_revenue`, `data_usage` |
| Customer feedback | `satisfaction_rate` (1–5), `customer_review` |
| Retention and churn | `customer_tenure_in_months`, `customer_churn_status`, `reasons_for_churn` |

**Unit of analysis.** `customer_id` is not unique because a customer can hold several devices. Each row is therefore a *subscription*, and the headline churn rate is **per subscription**, not per customer. At customer level, 146 of 496 customers (29.4%) churned.

> The column descriptions say the data "simulates" customer behaviour, so it appears to be synthetic. Treat the results as a demonstration of the method, not as evidence about real MTN customers.

## Tools and Methods

| Stage | Tools |
|:---|:---|
| Data preparation and EDA | Python, pandas, NumPy, Matplotlib, seaborn (Google Colab notebook) |
| Statistical testing | SciPy: chi-square, Mann-Whitney U, Spearman correlation, Cramér's V (bias-corrected) |
| Dashboard | Power BI (DAX measures, matrix and bar visuals, conditional formatting) |
| Presentation | Canva |

**Data preparation**

- No duplicate rows were found across the 974 subscriptions.
- The only missing values are in `reasons_for_churn` (690 nulls), which is expected: the field is intentionally blank for active customers.
- `date_of_purchase` was converted from text to a datetime.
- `total_revenue` was validated against `unit_price × number_of_times_purchased`; all rows match.
- Categorical bands were created for purchase frequency, tenure and satisfaction to support cohort segmentation.
- The churned-only subset is used for the reason analysis; all 974 subscriptions are used for churn rates.

**Statistical approach.** Categorical factors (state, device, gender) are tested against churn with bias-corrected Cramér's V, which removes the inflation that factors with many groups, such as 35 states, would otherwise receive. Numeric factors (tenure, satisfaction, age, revenue, data usage, unit price) use Spearman rank correlation against churn coded 0/1.

## Key Findings

### 1. Churn is substantial
- **29.16%** of subscriptions churned (284 of 974).
- Churned subscriptions represent **₦58.0M of ₦199.3M** total revenue (**29.09%**).

### 2. Price and competition drive about half of churn
| Reason | Churned subs | Revenue lost |
|:---|---:|---:|
| High Call Tariffs | 54 | ₦9,037,400 |
| Better Offers from Competitors | 52 | ₦13,086,050 |
| Poor Network | 45 | ₦10,266,500 |
| Costly Data Plans | 40 | ₦5,771,200 |
| Poor Customer Service | 34 | ₦12,095,050 |
| Fast Data Consumption | 32 | ₦4,288,550 |
| Relocation | 27 | ₦3,455,450 |

- **Price and competition** (call tariffs, competitor offers, costly plans): 51.4% of churn and 48.1% of lost revenue.
- **Network and service** (poor network, poor customer service): 27.8% of churn but **38.6% of lost revenue** (₦22.4M), so each such loss costs more.
- By revenue, competitor offers (₦13.1M) and poor customer service (₦12.1M) are the largest single reasons, although high call tariffs is the most frequent.

### 3. Location is the only clear divider
- State is the only factor clearly linked to churn (chi-square p ≈ 0.002; Cramér's V = 0.17).
- Churned subscriptions by count lead in **Abuja (FCT) and Imo (15 each)**, then Kebbi (14), Benue and Yobe (13). Ondo has the fewest (1).
- Churn **rates** vary widely, from about 6% in Ondo to 61% in Adamawa. States have only 14–43 subscriptions each, so individual rates are noisy.
- Costly Data Plans is the top reason in both Abuja (8 of 15) and Imo (5 of 15).

### 4. Most other factors do not separate churners
| Factor | Result |
|:---|:---|
| Device, gender, subscription plan, age group | Not significant (p = 0.68, 0.47, 0.69, 0.10) |
| Satisfaction score | Not significant. Churn rate is 24.7% at score 1 and 33.1% at score 5 (p = 0.48) |
| Tenure | Weak and borderline: 24.6% churn at 1–24 months vs 32.0% at 25–60 months (p = 0.045) |
| Usage, price, purchases, revenue | Not significant (|ρ| ≤ 0.05) |

Satisfaction does not predict churn, and longer-tenured customers are not more loyal. The tenure signal is worth monitoring but is not a firm conclusion.

## Dashboard

The Power BI dashboard (`MTN_Churn_Dashboard.pdf`) summarises the analysis in one page:

- **KPI cards:** churn rate (29.16%), total subscriptions (974), total customers (496), revenue lost (₦58.00M), average tenure of churned subscriptions (33.12 months).
- **Reasons for churn:** matrix of churned subscriptions, revenue lost, share of lost revenue and customers per reason, with conditional formatting.
- **Breakdowns of total churn** by device, gender, top states, purchase-frequency band, tenure band, satisfaction rate and subscription plan.
- **Date slicer** to filter by purchase month.

A note on naming: *Total Subscription* counts rows, while *Total Customer* counts distinct customer IDs.

## Recommendations

| Area | Action |
|:---|:---|
| **Location** | Target high-churn states (Abuja, Imo, Kebbi, Benue, Yobe). Run local network checks and short exit surveys. |
| **Price** | Test retention offers: pilot bundles or renewal discounts and measure the effect. |
| **Service** | Check network and support quality; compare these reasons by state to see if they explain the location gap. |
| **Signals** | Look beyond satisfaction scores. Add behavioural signals and loyalty offers for long-tenured customers. |

These are hypotheses to test, not proven causes.

## Limitations

- Only three months of data, so seasonality cannot be tested.
- The data appears to be simulated; confirm against real records before acting on it.
- Churn is counted per subscription row, not per customer.
- Some states have as few as 14 subscriptions, and correlation is not causation.
- Reasons for churn are self-reported and recorded only for churned subscriptions.

**Next steps:** repeat the analysis with one row per customer, add more months to confirm the state pattern, combine state churn with network-quality data, and track churn after the first price pilots.

## Repository Structure

```
.
├── README.md
├── data/
│   └── mtn_customer_churn.csv          # or download from Kaggle (link above)
├── notebooks/
│   └── EDA_MTN_churn_analysis.ipynb    # data prep, EDA, correlation and association tests
├── dashboard/
│   └── MTN_Churn_Dashboard.pdf         # Power BI export (add the .pbix if you want to share it)
└── presentation/
    └── MTN_Churn_Analysis.pdf          # findings and recommendations deck
```

## How to Reproduce

1. Open `notebooks/EDA_MTN_churn_analysis.ipynb` in Google Colab or Jupyter. The notebook loads the dataset through `kagglehub`; alternatively, read the local CSV with `pd.read_csv`.
2. Install the dependencies: `pip install pandas numpy matplotlib seaborn scipy kagglehub`.
3. Run all cells to reproduce the EDA, the Spearman correlation heatmap and the Cramér's V table.

## Author

**Naufal al-Haq**
Data analytics portfolio project.

- GitHub: [naufal-alhaq](https://github.com/naufal-alhaq)
- LinkedIn: [Naufal al-Haq](https://www.linkedin.com/in/naufal-al-haq-33463536a)
