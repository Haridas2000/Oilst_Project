# 📦 Olist E-commerce: Performance & Delivery Experience Dashboard

**Power BI · DAX · SQL · Python (pandas) · Star-schema modelling**

An end-to-end analytics project on about 100,000 real, anonymised orders from Olist, a Brazilian e-commerce marketplace. The data is cleaned in Python, modelled as a star schema, explored with SQL and presented in a 4-page interactive Power BI report.

> **Business question:** Where does revenue come from, are we delivering on time, and how is late delivery linked to customer satisfaction?

**Contents:** [Dashboard](#dashboard) · [Key findings](#key-findings) · [Recommendations](#recommendations) · [Data](#data) · [Pipeline](#pipeline) · [Data model](#data-model) · [How to run](#how-to-run) · [Repository layout](#repository-layout)

---

## Dashboard

### 1. Executive Overview
How is the business doing? KPIs, revenue and order trends, geography, top categories and payment mix.

![Executive Overview](theme\01_executive_overview.png)

### 2. Sales & Categories
Where does revenue come from? Category ranking, yearly comparison, seller Pareto chart and decomposition tree.

![Sales and Categories](theme\02_sales_and_categories.png)

### 3. Delivery Operations
Are we on time? Late-rate trend, state ranking, seller handling against carrier transit and a seller watchlist.

![Delivery Operations](theme\03_delivery_operations.png)

### 4. Customer Experience
What is behind bad reviews? Review score by delivery status, Key Influencers, repeat customers and cohorts.

![Customer Experience](theme\04_customer_experience.png)

The report also includes drill-through to seller detail, report-page tooltips, bookmarks and dynamic titles.

---

## Key findings

| # | Finding | Evidence | Source |
|---|---|---|---|
| 1 | **Late orders get much lower ratings** | 4.29★ on time, 2.71★ at 1–7 days late, 1.70★ at 8+ days late | SQL Q4, page 4 |
| 2 | **Late orders drive a large share of complaints** | 6.8% of deliveries, but 32.6% of 1–2★ reviews | `Late Share of Negative Reviews` |
| 3 | **Carrier transit accounts for most of the delay** | Late vs on time: 27.9 vs 8.0 days with the carrier, 5.5 vs 2.6 days of seller handling | SQL Q10 |
| 4 | **Several Northeast states see more late orders** | Alagoas 21.5%, Maranhão 17.5%, Sergipe 15.3%; São Paulo 4.5%, Paraná 4.1% | SQL Q5, map |
| 5 | **Peak periods strain delivery** | Nov 2017 revenue rose 52% on October and the late rate reached 12.4%; it hit 19% in Mar 2018 | SQL Q2, Q6 |
| 6 | **Revenue is concentrated** | Top 20% of sellers produce 82.5% of revenue | SQL Q7, Pareto chart |
| 7 | **Few customers return** | 3.1% of 96,096 customers placed a second order | SQL Q8 |

## Recommendations

1. **Improve Northeast delivery:** agree carrier service levels, or allow more time in the promised date.
2. **Plan for Black Friday:** secure extra carrier capacity in advance.
3. **Protect key sellers:** manage the top 20% as key accounts.
4. **Build retention:** test an offer sent after the first delivery.

---

## Data

- **Source:** [Olist public dataset](https://github.com/olist/work-at-olist-data), also on Kaggle as *Brazilian E-Commerce Public Dataset by Olist* (CC BY-NC-SA 4.0).
- **Size:** 99,441 orders, 112,650 order items, 96,096 customers, 3,095 sellers and 32,951 products.
- **Period:** Jan 2017 – Aug 2018 (20 full months). Partial months are flagged, not deleted.
- **Revenue:** item price of orders that were not canceled or unavailable, in Brazilian Reais (R$). Freight is reported separately.

## Pipeline

```
data/raw (8 tables)
   │  01_clean_transform.py   cleaning, deduplication, new features, integrity checks
   ▼
data/clean (star-schema CSVs) ──► 02_load_sqlite.py + sql/ ──► SQL analysis (10 queries)
   │
   ▼
Power BI: data model, 40+ DAX measures, 4 report pages
```

### Data quality issues handled

| Issue | Fix |
|---|---|
| `customer_id` changes on every order | Used `customer_unique_id` (99,441 → 96,096 customers) |
| Several payment rows per order | Summed per order; largest method kept as the main type |
| 551 orders with duplicate reviews | Kept the latest review |
| 610 products without a category; 2 untranslated categories | Labelled "Unknown"; translated manually |
| 775 orders with no items | Kept with revenue 0 so cancellation rates stay correct |
| 8 "delivered" orders with no delivery date | Excluded from delivery metrics only |
| Partial months (2016, Sep–Oct 2018) | Flagged with `in_analysis_window` and filtered in the report |

Each run writes `data/clean/data_quality_log.csv` and checks that every fact key exists in its dimension.

## Data model

A star schema with two fact tables, so that multi-item orders are not double-counted.

| Table | One row per | Rows | Used for |
|---|---|---|---|
| `fact_sales` | order item | 112,650 | revenue, categories, sellers |
| `fact_orders` | order | 99,441 | delivery, reviews, payments, new vs repeat |
| `dim_date` | day | 791 | time intelligence |
| `dim_customer` | customer | 96,096 | geography, cohort, lifetime value |
| `dim_product` | product | 32,951 | category, weight band |
| `dim_seller` | seller | 3,095 | seller location |

All relationships are one-to-many with single-direction filtering.

**DAX highlights** (`dax/measures.dax`): time intelligence (`SAMEPERIODLASTYEAR`, `DATEADD`, `TOTALYTD`, `DATESINPERIOD`), ranking (`RANKX`), Pareto analysis (`TOPN`), share of total (`ALL`, `ALLSELECTED`) and conditional colour measures.

---

## How to run

You need Python 3.10+ and Power BI Desktop (Windows).

```bash
pip install -r requirements.txt
python scripts/00_download_data.py --out data/raw
python scripts/01_clean_transform.py --raw data/raw --out data/clean
python scripts/02_load_sqlite.py --clean data/clean --db olist_dw.db --sql sql
```

Then open `olist_dashboard.pbix`. To rebuild the report from scratch, follow [the build guide](guide\build_guide.md).

## Repository layout

```
python/              download, clean and load scripts
sql/                  schema, analysis queries and results
dax/                  measures.dax
data/clean/           star-schema CSVs and data quality log
theme/                olist_theme.json
guide/                 BUILD_GUIDE.md and screenshots/
olist_dashboard.pbix  Power BI report
```

## Author

Haridas Sagar · B.Sc Statistics (Hons.), Universiti Kebangsaan Malaysia
