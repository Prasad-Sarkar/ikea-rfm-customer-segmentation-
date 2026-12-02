# Customer Analytics & RFM Segmentation: IKEA Gifting

An end-to-end customer analytics project that segments an online gift retailer's customers by **Recency, Frequency and Monetary (RFM)** value, flags churn risk, and presents the findings in an interactive Power BI dashboard.

> **Note:** "IKEA Gifting" is the business-case framing for this portfolio project. The data is the public *Online Retail II* dataset (UCI). This project is not affiliated with IKEA.

---

## Business Problem

IKEA Gifting is a UK-based, non-store online retailer of gift ware and home decor. Many of its customers are wholesale buyers, and leadership has no structured view of:

- which customers drive the most revenue, and
- which customers are going quiet and may churn.

Retention and marketing effort has therefore been reactive and uniform. This project gives Marketing, CRM/Retention and Business Leadership a data-driven way to prioritise spend toward the customers who matter most.

### Business Questions

1. Who are the most valuable customers, and how much revenue do they contribute?
2. Which customers have gone quiet and are at risk of churning?
3. How do customer value and retention trend over time (month, quarter, year)?
4. How do customer value and churn risk differ across countries?
5. What actions should the business take for each segment?

Full details are in the [Business Requirements Document](docs/IKEA_Gifting_BRD.docx).

---

## Tech Stack

| Layer | Tool |
|---|---|
| Data extraction and cleaning | SQL |
| RFM scoring and segmentation | Python (Pandas) in Jupyter Notebook |
| Visualisation | Power BI (3-page interactive dashboard) |
| Requirements | Business Requirements Document (BRD) |

---

## Dataset

- **Source:** [Online Retail II, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (donated by Daqing Chen)
- **Period:** December 2009 to December 2011
- **Raw size:** 1,067,371 transaction rows (invoice, stock code, description, quantity, invoice date, unit price, customer ID, country)
- **After cleaning:** 1,033,036 rows
- **RFM dataset:** 779,495 rows, after removing rows with no customer ID and rows with returns or non-positive quantities

---

## Methodology

### 1. Data cleaning (SQL)
Extract and clean the raw transactions into an analysis-ready, deduplicated table (`ikea_cleaned.csv`).

### 2. RFM analysis (Python)
1. Load the cleaned data and assign column names.
2. Remove rows with a missing `customer_id` (these cannot be tied to a customer) and returns (`quantity < 0`; 22,496 rows).
3. Calculate `revenue = quantity × price`.
4. Set the reference date to one day after the last transaction (**2011-12-10**).
5. Aggregate to customer level:
   - **Recency:** days since the last purchase
   - **Frequency:** number of distinct invoices
   - **Monetary:** total revenue
6. Score each metric from **1 to 5** with quantile binning (`pd.qcut`). Recency is reversed so that recent customers score 5. Frequency and monetary use rank-based binning to avoid duplicate-edge errors.
7. Assign segments from the scores.
8. Flag churn: **`Is_Churned = recency > 90 days`**.
9. Merge the customer-level results back onto the transactions and export `ikea_final_dataset.csv` for Power BI.

### 3. Segment definitions

| Segment | Rule (R / F / M scores) |
|---|---|
| **Champions** | R ≥ 4, F ≥ 4, M ≥ 4 |
| **Loyal** | R ≥ 3, F ≥ 3 (and not Champions) |
| **At Risk** | R ≤ 2, F ≥ 3 |
| **New** | R ≥ 4, F ≤ 2 |
| **Needs Attention** | R = 3, F ≤ 2 |
| **Lost** | Everything else |

Rules are evaluated in the order shown.

### 4. Power BI dashboard
The dashboard has three pages:

| Page | Contents |
|---|---|
| **Home** | Navigation page |
| **Business Overview** | KPI cards (Total Customers, Total Revenue, Churned %, Avg Customer Value); revenue and customer trends by month, quarter and year; revenue and customers by segment; churn split by segment; slicers for month, quarter, year, country, segment and churn status |
| **RFM Analysis** | Churned % trend by month, quarter and year; average customer value by segment and by country; RFM score summary tables by segment and by country; the same slicers |

---

## Key Insights

> Fill these in from your dashboard before publishing.

- **Champions:** X% of customers generate Y% of revenue.
- **Churn:** Z% of customers are inactive for more than 90 days.
- **At Risk:** N previously loyal customers have gone quiet. They are the top win-back target.
- **Geography:** Describe the top countries by value, and where churn is highest.
- **Trend:** Describe seasonality or the year-over-year change.

## Recommended Actions by Segment

| Segment | Suggested action |
|---|---|
| Champions | Reward and retain: early access, loyalty perks, wholesale terms |
| Loyal | Upsell and cross-sell; nudge toward Champion behaviour |
| At Risk | Targeted win-back campaigns with a time-limited offer |
| New | Onboarding journey to drive a second purchase |
| Needs Attention | Reminder and re-engagement emails |
| Lost | Low-cost reactivation only; limit spend |

---

## Screenshots

![Home](images/home.png)
![Business Overview](images/overview.png)
![RFM Analysis](images/rfm.png)

---

## Repository Structure

```
├── README.md
├── docs/
│   └── IKEA_Gifting_BRD.docx
├── sql/
│   └── ikea.sql
├── notebooks/
│   └── IKEA_RFM_Customer_Segmentation.ipynb
├── dashboard/
│   └── dashboards.pbix
├── data/
│   └── (dataset not included; see "Dataset")
└── images/
```

## How to Reproduce

1. Download *Online Retail II* from UCI and run `sql/ikea.sql` to produce `ikea_cleaned.csv`.
2. Open the notebook, update the file paths to your local folders, and run all cells to produce `ikea_final_dataset.csv`.
3. Open `dashboards.pbix` in Power BI Desktop and point the data source to `ikea_final_dataset.csv`.

## Scope and Limitations

- **In scope:** SQL cleaning, RFM segmentation, a fixed 90-day churn flag, and the Power BI dashboard.
- **Out of scope:** predictive churn modelling, product-level recommendations, real-time scoring, and running campaigns.
- Churn uses a fixed 90-day threshold for simplicity, not a statistically derived cutoff.
- Wholesale and retail customers are not separated.
- Seasonality and promotional calendars are not modelled.

## Author

**Prasad Sarkar**, Data Analyst
Kolkata, India
[LinkedIn](#) · [Email](#)
