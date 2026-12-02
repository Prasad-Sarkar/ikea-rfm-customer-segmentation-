# Data

The datasets are **not included** in this repository because the files are large and the source data is publicly available.

## Source Dataset

**Online Retail II**, UCI Machine Learning Repository (donated by Daqing Chen)
https://archive.ics.uci.edu/dataset/502/online+retail+ii

| Detail | Value |
|---|---|
| Period | December 2009 to December 2011 |
| Rows | 1,067,371 transactions |
| Business | UK-based online gift ware retailer (many wholesale customers) |

### Raw columns

| Column | Description |
|---|---|
| Invoice | Invoice number (a leading "C" marks a cancellation) |
| StockCode | Product code |
| Description | Product name |
| Quantity | Units per transaction (negative for returns) |
| InvoiceDate | Date and time of the transaction |
| Price | Unit price in GBP |
| Customer ID | Unique customer identifier (missing for some rows) |
| Country | Customer's country |

## Files Produced by the Pipeline

| File | Created by | Description |
|---|---|---|
| `ikea_cleaned.csv` | `sql/ikea.sql` | Cleaned, deduplicated transactions (1,033,036 rows, 9 columns) |
| `ikea_final_dataset.csv` | `notebooks/IKEA_RFM_Customer_Segmentation.ipynb` | Transactions with revenue, RFM metrics, scores, segment and churn flag (input to Power BI) |

### Columns in `ikea_cleaned.csv`

`invoice`, `stock_code`, `description`, `quantity`, `invoice_date`, `price`, `customer_id`, `country`, `source_sheet`

### Columns added in `ikea_final_dataset.csv`

| Column | Description |
|---|---|
| `revenue` | `quantity × price` |
| `recency` | Days between the reference date (2011-12-10) and the customer's last purchase |
| `frequency` | Number of distinct invoices per customer |
| `monetary` | Total revenue per customer |
| `r_score`, `f_score`, `m_score` | Quantile scores from 1 (low) to 5 (high) |
| `segment` | Champions, Loyal, At Risk, New, Needs Attention or Lost |
| `Is_Churned` | `True` if recency is more than 90 days |

## How to Recreate the Data

1. Download *Online Retail II* from the link above.
2. Run `sql/ikea.sql` to produce `ikea_cleaned.csv`.
3. Run the notebook in `notebooks/` to produce `ikea_final_dataset.csv`.
4. Save both files in this folder. They are ignored by Git through `.gitignore`.
5. Point the Power BI file in `dashboard/` at `ikea_final_dataset.csv`.
