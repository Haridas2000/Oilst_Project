# Power BI Build Guide: Olist E-commerce Sales & Delivery Dashboard

This guide takes you from clean data files to a finished 4-page report.

**You need:** Power BI Desktop (free, Windows) and Python 3.10 or newer with pandas.

| Day | What you do | Time |
|---|---|---|
| 1 | Prepare the data, load it and connect the tables | 2–3 h |
| 2 | Add the calculations, build Page 1 | 2–3 h |
| 3 | Build Pages 2 and 3 | 3 h |
| 4 | Build Page 4 and add interactive features | 2–3 h |
| 5 | Check numbers, tidy up, publish | 2 h |

## Words used in this guide

- **Fact table:** records of things that happened, such as items sold or orders placed.
- **Dimension (dim) table:** descriptions, such as customers, products, sellers and dates.
- **Measure:** a calculation that updates when you filter the report.
- **Slicer:** an on-screen filter.
- **Grain:** what one row represents (one item, or one order).

---

## Step 0: Prepare the data (30 min)

Clean files are already in `data/clean/`. Run the scripts anyway so you understand where they came from.

```bash
pip install -r requirements.txt
python scripts/00_download_data.py --out data/raw
python scripts/01_clean_transform.py --raw data/raw --out data/clean
python scripts/02_load_sqlite.py --clean data/clean --db olist_dw.db --sql sql
```

The first line installs the tools. The others download the raw data (about 120 MB), clean it, and load it into a database.

Then read `data/clean/data_quality_log.csv` (what was messy) and `sql/02_analysis_results.txt` (what the data says).

### What the cleaning fixed

| Problem | Fix | Why it matters |
|---|---|---|
| `customer_id` changes on every order | Use `customer_unique_id` (99,441 rows become 96,096 customers) | Otherwise nobody looks like a repeat customer |
| Some orders have several payments | Added into one row; the largest method is the main type | Avoids duplicate orders |
| 551 orders have more than one review | Kept the latest | One score per order |
| 610 products have no category; 2 categories lack a translation | Missing categories labelled "Unknown" and translations handled | No blank labels |
| 775 orders have no items | Kept with revenue 0 | Order counts stay complete |
| 2016 and Sep–Oct 2018 are incomplete | Flagged `in_analysis_window = 0` | Avoids misleading trends |

An order is **late** if it arrived on a later day than the estimated date.

---

## Step 1: Load the data and connect the tables (1–2 h)

### Load
1. **Home → Get data → Text/CSV**. Load these six files: `fact_sales`, `fact_orders`, `dim_customer`, `dim_product`, `dim_seller`, `dim_date`.
2. Choose **Transform Data**, not Load, so you can check the column types first.

### Set column types

| Columns | Type |
|---|---|
| `date` and `*_date` | Date |
| `item_price`, `item_freight`, `item_revenue`, `order_value`, `payment_value`, `lifetime_value` | Fixed decimal number |
| `*_days`, `*_hours` | Decimal number |
| `is_*`, `review_score`, counts | Whole number |
| Zip code prefixes | Text (they are codes, not amounts) |

Then click **Close & Apply**.

### Connect the tables
Open **Model view** and drag each left column onto the right one. All are **many-to-one** with **single** filter direction.

| From (many) | To (one) |
|---|---|
| `fact_sales[purchase_date]` | `dim_date[date]` |
| `fact_sales[product_id]` | `dim_product[product_id]` |
| `fact_sales[seller_id]` | `dim_seller[seller_id]` |
| `fact_sales[customer_unique_id]` | `dim_customer[customer_unique_id]` |
| `fact_orders[purchase_date]` | `dim_date[date]` |
| `fact_orders[customer_unique_id]` | `dim_customer[customer_unique_id]` |

Delete any other relationship Power BI created by itself.

**Why two fact tables?** One order can contain several items. Revenue is counted per item, but delivery and reviews happen once per order. Separate tables prevent double counting.

### Finish the setup
1. Select `dim_date` → **Table tools → Mark as date table** → `date`. Year-on-year comparisons need this.
2. **Column tools → Sort by column:** sort `month_name` by `month_number`, and `weekday_name` by `weekday_number`.
3. **Column tools → Data category:** set both `map_location` columns to **Place**, and the state columns to **State or Province**.
4. Hide ID columns in the fact tables (right-click → **Hide in report view**).
5. **View → Themes → Browse for themes** → `theme/olist_theme.json`.
6. In the Filters pane, under **Filters on all pages**, limit `dim_date[date]` to **1/1/2017 through 8/31/2018**. This keeps the 20 full months.

---

## Step 2: Add the calculations (1 h)

1. **Home → Enter data**, name the table `_Measures`, then **Load**.
2. Open `dax/measures.dax`. For each measure, click **New measure**, paste it and set the format shown in its `[Format]` note.
3. After adding your first measure, delete the table's default column.
4. Test with cards: **Revenue** should be R$ 13,449,530 and **Late Delivery %** should be 6.8%.
5. Optional: group measures into display folders (Sales, Time, Category & Seller, Delivery, Experience, Loyalty, Titles).

---

## Step 3: Build the four pages

**On every page:** 16:9 canvas, a title at the top, and three slicers on the left: date (`dim_date[date]`), region (`dim_customer[region]`) and category (`dim_product[category]`). Use **View → Sync slicers** so choices carry across pages.

> **Important:** category and seller filters only affect `fact_sales`. Next to categories or sellers, use **Late Item %** and **Avg Review (Product)**. Next to dates, states or delivery status, use **Late Delivery %** and **Avg Review Score**.

### Page 1: Executive Overview
**Question: How is the business doing?**

| Visual | What to put in it |
|---|---|
| 6 cards | Revenue (with Revenue YoY %), Orders, Avg Order Value, Customers, On-Time Delivery %, Avg Review Score |
| Line and column chart | `year_month`; columns = Revenue; lines = Orders and Revenue 3M Moving Avg (dashed) |
| Map | `map_location`, coloured by Revenue; tooltip: Orders, Avg Delivery Days, Late Delivery % |
| Bar chart | Top 10 categories by Revenue (Top N filter) |
| Donut | Count of `order_id` by `payment_type` (credit card is about 75%) |
| Title | `Title Overview` measure |

### Page 2: Sales & Categories
**Question: Where does revenue come from?**

| Visual | What to put in it |
|---|---|
| Matrix | Category with Revenue, Revenue Share %, Orders, Avg Order Value, Avg Review (Product), Category Rank; data bars on Revenue, red-to-green on review |
| Line chart | Revenue and Revenue PY by `month_name`, with `year` as legend |
| Pareto chart | Sellers sorted by Revenue; columns = Revenue; line = Seller Cumulative Revenue %; hide axis labels |
| Card | Top 20% Sellers Revenue Share |
| 2 column charts | Revenue by weekday; order count by `purchase_hour` |
| Decomposition tree | Revenue, explained by region, state, category, seller |

### Page 3: Delivery Operations
**Question: Are we on time, and what causes delays?**

| Visual | What to put in it |
|---|---|
| Cards | Delivered Orders, On-Time %, Late %, Avg Delivery Days, Avg Promised Days, Avg Days Late |
| Line chart | Late % by `year_month`, with an average line. Look at Nov 2017 and Feb–Mar 2018 |
| Bar chart | Late % by customer state, coloured with `Color Late %` |
| Clustered bar | Seller Handling Days and Carrier Transit Days by `delivery_status` |
| Scatter chart | One dot per state: X = Promised Days, Y = Delivery Days, size = Delivered Orders |
| Seller watchlist table | Seller, state, Revenue, Orders, Late Item %, Avg Review (Product); 50+ orders, highest Late Item % first |

**What you should see:** for late orders, carrier transit is the larger delay (27.9 days, against 8.0 for on-time orders).

### Page 4: Customer Experience
**Question: What causes bad reviews, and do customers return?**

| Visual | What to put in it |
|---|---|
| Column chart | Avg Review Score by `delivery_status`, titled with `Title Review Gap` |
| 100% stacked bar | `review_bucket` split by `delivery_status` |
| Cards | Negative Review %, Late Share of Negative Reviews, Repeat Customer Rate %, Avg Customer Lifetime Value |
| Key influencers | Analyze `review_bucket` = Negative; explain by `is_late`, `days_late`, `delivery_days`, `item_count`, `seller_count`, `freight_value`, `payment_type`, `region` |
| Matrix | `cohort_month` (month of first purchase) with customer count and Repeat Customer Rate % |

---

## Step 4: Make it interactive

- **Drill-through:** create a "Seller Detail" page and add `seller_id` to the drill-through box. Show that seller's revenue trend, categories, late rate and review score.
- **Custom tooltip:** create a small Tooltip page with Revenue, Orders, Late % and review score, and use it on the map and state chart.
- **Buttons:** add page navigation, plus a "Reset filters" button linked to a bookmark.
- **Titles:** state the finding, for example "Late orders score 2 stars lower".
- **Tidy up:** align visuals, use one card style and remove unneeded gridlines.

---

## Step 5: Publish and share

1. **Export:** File → Export → PDF. Also save one PNG screenshot per page in `docs/screenshots/`.
2. **Power BI Service (optional):** needs a work or school account. *Publish to web* makes the report visible to anyone, so use it only for public data like this.
3. **GitHub:** create a public repo such as `olist-powerbi-dashboard` and upload the project with your `.pbix`. Raw data and the database are already excluded.

---

## Check your numbers

These use Jan 2017 to Aug 2018. Sales figures exclude canceled and unavailable orders.

| Measure | Expected |
|---|---|
| Revenue | R$ 13,449,530 |
| Orders / Customers | 97,905 / 94,703 |
| Avg Order Value | R$ 137.37 |
| Freight % of Revenue | 16.6% |
| Jan–Aug 2018 vs Jan–Aug 2017 | R$ 7.34M vs R$ 3.08M (+138%) |
| Best month | Nov 2017, R$ 1.00M (+52% on Oct) |
| Top category | Health Beauty, R$ 1.25M (9.3%) |
| Top 20% sellers' share | 82.5% |
| Delivered / Late orders | 96,204 / 6,532 (6.8% late) |
| Avg delivery / promised days | 12.5 / 23.7 |
| Review: on time / 1–7 days late / 8+ days late | 4.29 / 2.71 / 1.70 |
| Review gap | 2.02 |
| Negative reviews / share from late orders | 14.6% / 32.6% |
| Repeat customer rate (all time) | 3.12% |
| Late rate: worst / best state (100+ orders) | AL 21.5% / PR 4.1% |

**Numbers don't match?** Check the date filter, the `is_canceled = 0` condition and the relationship directions.

---

## Interview questions to practise

| Question | Short answer |
|---|---|
| Why two fact tables? | Revenue is per item; delivery and reviews are per order |
| Why `customer_unique_id`? | `customer_id` is new on every order |
| `SUM` vs `SUMX`? | `SUM` adds one column; `SUMX` calculates row by row, then adds |
| `ALL` vs `ALLSELECTED`? | `ALL` ignores filters; `ALLSELECTED` keeps the user's slicer choices |
| How does `SAMEPERIODLASTYEAR` work? | It shifts the selected dates back one year, using the date table |

**Business recommendations**
1. Set delivery targets for carriers in the Northeast, or allow more time in the promised date.
2. Plan carrier capacity before Black Friday.
3. About 97% of customers buy only once, so test a retention offer after first delivery.
4. Manage the top 20% of sellers as key accounts.