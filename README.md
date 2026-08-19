# 🛵 RappiPlus: From Data to Business Decisions

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Viz-4C72B0)
![statsmodels](https://img.shields.io/badge/statsmodels-Hypothesis%20Testing-8CAAE6)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)

## 🎯 Objective

To evaluate the performance of the **RappiPlus** subscription service and support **data-driven business decisions** by analyzing profitability, sales behavior, user conversion, and retention across multiple business data sources.

---

## 📂 Project Description

This end-to-end analysis combines CSV files and a live SQL database to answer 5 core business questions:

| Data Source | Content |
|---|---|
| `rappiplus_orders_raw.csv` | Order-level data: pricing, discounts, and revenue |
| `rappiplus_catalog.csv` | Product costs, categories, and suppliers |
| `rappiplus_marketing_spend.csv` | Marketing investment by channel and country |
| `events` (SQL) | User funnel events (visit → purchase) |
| `users` / `user_activity` (SQL) | User registration and weekly activity for cohort retention |
| `experiment_checkout_ui.csv` | A/B test results for a checkout UI change |

**Processes implemented:**
- Data cleaning: standardizing categorical values, datetime parsing, duplicate removal (100 duplicate orders removed), invalid-value handling (negative quantities)
- KPI calculation: total revenue, total cost, marketing investment, gross profit, average ticket size
- SQL-based funnel analysis (6-stage conversion funnel, unique users per stage)
- SQL-based cohort retention analysis (weekly retention by signup cohort)
- A/B hypothesis testing (two-proportion z-test) on a checkout UI experiment
- Dashboard design (Power BI / Tableau) to communicate results to stakeholders

---

## 🧰 Tools Used

- **Python (Pandas, NumPy)** — data cleaning, transformation, and KPI calculation
- **SQL (PostgreSQL)** — funnel and cohort retention queries against a live production-style database
- **Matplotlib & Seaborn** — data visualization
- **statsmodels (`proportions_ztest`)** — A/B test hypothesis testing
- **Power BI / Tableau** — final business dashboard
- **Jupyter Notebook / Google Colab** — analysis environment

---

## 📈 Main Results

### 1️⃣ Is the Business Profitable?

| KPI | Value |
|---|---|
| Total Revenue | **$51,966,981.56** |
| Total Cost of Goods | **$43,124,069.01** |
| Marketing Investment | **$2,871,843.53** |
| **Gross Profit** | **$8,830,649.93** (~17.0% margin) |
| Net Profit after Marketing | **~$5,958,806** (~11.5% margin) |
| Average Ticket per Order | **$2,083.18** |
| Average Products per Order | **7.12** |

Revenue distribution and cost/revenue by country:

<p float="left">
  <img src="rappi_images/hist_revenue.png" width="45%" />
  <img src="rappi_images/boxplot_revenue_country.png" width="45%" />
</p>

**Revenue is heavily concentrated in a single product** — *Laptop-Gaming-16GB* alone accounts for **$43.4M**, or **83.6% of total revenue**, making it a critical product to monitor for supply and pricing risk.

![Revenue by Product](rappi_images/revenue_by_product.png)

Marketing spend is fairly balanced across channels — Social ($976.8K), Organic ($972.7K), and Paid Search ($922.4K) — and profit trends were tracked monthly alongside marketing investment:

<p float="left">
  <img src="rappi_images/marketing_spend_by_month.png" width="45%" />
  <img src="rappi_images/profit_by_month.png" width="45%" />
</p>

### 2️⃣ Where Are Users Dropping Off? (Conversion Funnel — SQL)

Using SQL queries against the `events` table, a 6-stage funnel was built based on **unique users per stage**:

![Conversion Funnel](rappi_images/conversion_funnel.png)

| Stage | Unique Users | Drop-off |
|---|---|---|
| First Visit | 7,796 | — |
| Select Item | 7,582 | -2.7% |
| Add to Cart | 7,634 | +0.7% |
| Begin Checkout | 7,208 | -5.6% |
| **Add Payment Info** | **6,250** | **-13.3% (largest drop-off)** |
| Purchase | 6,240 | -0.2% |

**The largest single drop-off (-13.3%) happens between "Begin Checkout" and "Add Payment Info"**, identifying the payment information step as the primary conversion bottleneck in the customer journey.

### 3️⃣ Do Users Come Back? (Cohort Retention — SQL)

Weekly retention was calculated by signup cohort (monthly cohorts from Dec 2024 to mid-2025). Across nearly all cohorts, retention follows a consistent decay pattern:

- **Week 1:** ~40–46% of users remain active
- **Week 2:** ~28–34% of users remain active
- **Week 3:** ~19–23% of users remain active

This consistency across cohorts suggests a **structural engagement pattern** rather than a seasonal or campaign-driven effect — useful for setting realistic retention benchmarks.

### 4️⃣ Does the New Checkout UI Improve Conversion? (A/B Test)

A two-proportion **z-test** was used to compare conversion rates between the control and treatment groups of a checkout UI experiment:

| Group | Sample Size | Conversions | Conversion Rate |
|---|---|---|---|
| Control | 4,965 | 779 | 15.69% |
| Treatment | 5,035 | 820 | 16.29% |

**Result:** z = -0.81, p-value = 0.416 (> 0.05) — **no statistically significant difference** between the control and treatment groups. While the treatment showed a slightly higher conversion rate (+0.60 percentage points), this difference cannot be attributed to the UI change with statistical confidence.

### 5️⃣ Communicating Results (BI Dashboard)

Cleaned datasets (`orders_clean.csv`, `catalog_clean.csv`, `marketing_clean.csv`) were structured and connected in Power BI / Tableau to build an interactive dashboard covering revenue, costs, marketing, and conversion for business stakeholders.

---

## 🚀 Conclusions

- The business is **profitable overall**, generating an **$8.83M gross profit (~17% margin)** on **$51.97M** in revenue, though margin drops to **~11.5%** once marketing spend is factored in.
- **Revenue is dangerously concentrated**: 83.6% comes from a single product (*Laptop-Gaming-16GB*), representing both an opportunity and a supply-chain / pricing risk.
- **Marketing investment is well-balanced** across Social, Organic, and Paid Search channels, with no channel dominating spend.
- The **checkout / payment-info step is the biggest conversion bottleneck** in the funnel, losing 13.3% of users — the single highest-leverage area for UX improvement.
- **User retention decays predictably** (~40% → ~30% → ~20% over 3 weeks) and is consistent across cohorts, suggesting the drop-off is structural rather than tied to a specific campaign or season.
- The tested **checkout UI change did not produce a statistically significant improvement** in conversion (p = 0.416), meaning the business should not roll it out based on this evidence alone — further iteration or a larger sample is needed.

---

## 📁 Repository Structure

```
├── Proyecto_Rappi_plus.ipynb   # Full analysis notebook (data cleaning, KPIs, SQL, A/B test)
├── rappi_images/                # Exported charts used in this README
└── README.md
```

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy statsmodels
jupyter notebook Proyecto_Rappi_plus.ipynb
```

> Note: Steps 3 and 4 (funnel and cohort retention) query a live PostgreSQL database and require valid database credentials to reproduce.
