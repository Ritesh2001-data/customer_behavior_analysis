# Customer Shopping Behavior Analytics

**End-to-end analytics project: Python (cleaning) → PostgreSQL (analysis) → Power BI (data model, row-level security, dashboard)**

Guided project by **Amlan Mohanty**. My own extensions: a **star-schema data model** and **dynamic row-level security (RLS)** in Power BI.

---

## 1. Project Overview

A retail business wants to understand who its customers are, what they buy, and how they pay, so it can improve revenue, retention and product strategy. This project takes a raw customer shopping dataset through the full analytics lifecycle:

1. **Clean and enrich** the data in Python (pandas).
2. **Answer 10 business questions** with SQL in PostgreSQL.
3. **Model the data** as a star schema in Power BI.
4. **Secure the data** so each user only sees the product categories they are allowed to see.
5. **Visualise** the results in an interactive dashboard.

---

## 2. Dataset

| Item | Detail |
|---|---|
| File | `customer_shopping_behavior.csv` |
| Size | 3,900 rows × 18 columns (one row per customer, 3,900 unique Customer IDs) |
| Customer | Customer ID, Age, Gender, Location (50 US states), Subscription Status |
| Product | Item Purchased (25 items), Category (4), Size, Color, Season |
| Transaction | Purchase Amount (USD), Review Rating, Previous Purchases |
| Purchase behaviour | Discount Applied, Promo Code Used, Shipping Type, Payment Method, Frequency of Purchases |

**Categories:** Clothing, Accessories, Footwear, Outerwear.
**Purchase amount range:** $20 – $100 (mean ≈ $59.76). **Review rating range:** 2.5 – 5.0 (mean ≈ 3.75).

---

## 3. Tech Stack

| Layer | Tool |
|---|---|
| Data cleaning and feature engineering | Python, pandas, Google Colab |
| Database connection | SQLAlchemy, psycopg |
| Analysis | PostgreSQL (CTEs, window functions, subqueries, CASE) |
| Modelling, security and visualisation | Power BI, DAX |

---

## 4. Workflow

```
customer_shopping_behavior.csv
        │
        ▼
Python / pandas  ──►  cleaned dataframe (age_group, purchase_frequency_days, ...)
        │
        ▼
PostgreSQL  ──►  10 business questions answered in SQL
        │
        ▼
Power BI  ──►  star schema  ──►  row-level security  ──►  dashboard
```

---

## 5. Data Preparation (Python)

| Step | What was done | Why |
|---|---|---|
| Inspect | `head()`, `info()`, `describe()`, `isnull().sum()` | Understand structure, types and quality |
| Missing values | 37 missing `Review Rating` values (≈ 0.9%) filled with the **mean rating of the same Category** | Keeps all rows and avoids pulling a Footwear item toward the Clothing average |
| Column names | Lower-cased, spaces replaced with `_`, `purchase_amount_(usd)` renamed to `purchase_amount` | Clean, SQL-friendly names |
| `age_group` (new) | `pd.qcut(age, q=4)` into **Young Adult, Adult, Middle-aged, Senior** (≈ 18–31, 32–44, 45–57, 58–70) | Quartile bins give four groups of roughly equal size, which makes group comparisons fair |
| `purchase_frequency_days` (new) | Mapped text frequency to days (Weekly = 7, Fortnightly / Bi-Weekly = 14, Monthly = 30, Quarterly / Every 3 Months = 90, Annually = 365) | Turns a text field into a number that can be averaged and compared |
| Redundant column | Verified `discount_applied == promo_code_used` for every row, then dropped `promo_code_used` | Two identical columns add no information |
| Load to PostgreSQL | SQLAlchemy engine with the `psycopg` driver | Moves the cleaned data to the database for SQL analysis |

---

## 6. SQL Analysis (PostgreSQL)

The table `customer_shopping_behavior` was created with typed columns and `customer_id` as the primary key. Ten business questions were then answered:

| # | Business question | Techniques |
|---|---|---|
| 1 | Total revenue from male vs. female customers | `SUM`, `GROUP BY` |
| 2 | Customers who used a discount but still spent above the average purchase | Subquery, `AVG` |
| 3 | Top 5 products by average review rating | `AVG`, `ROUND`, `ORDER BY`, `LIMIT` |
| 4 | Average purchase amount: Standard vs. Express shipping | `WHERE ... IN`, `GROUP BY` |
| 5 | Do subscribers spend more? (customers, average spend, total revenue) | Multi-aggregate `GROUP BY` |
| 6 | Top 5 products by percentage of purchases with a discount | `CASE WHEN`, conditional aggregation |
| 7 | Segment customers into **New** (1 previous purchase), **Returning** (2–10) and **Loyal** (11+) and count each | CTE, `CASE` |
| 8 | Top 3 most purchased products within each category | CTE, `ROW_NUMBER() OVER (PARTITION BY ...)` |
| 9 | Are repeat buyers (more than 5 previous purchases) likely to subscribe? | Filtered `GROUP BY` |
| 10 | Revenue contribution of each age group | `SUM`, `GROUP BY`, `ORDER BY` |

Full queries are in [`amlan_mohanty_end_to_end_guided_project.sql`](amlan_mohanty_end_to_end_guided_project.sql).

---

## 7. Data Model (my addition)

The cleaned flat table was reshaped into a **star schema** so filters flow cleanly from descriptive tables into one central fact table.

![Data model](Data_model.png)

| Table | Role | Key columns |
|---|---|---|
| `fact_customer` | Fact | `customer_id`, `product_key`, `purchase_profile_key`, `purchase_amount`, `review_rating`, `previous_purchases`, `purchase_frequency_days` |
| `dim_customer` | Dimension | `customer_id`, `age`, `age_group`, `gender`, `location`, `subscription_status` |
| `dim_product` | Dimension | `product_key`, `item_purchased`, `category`, `color`, `season`, `size` |
| `dim_purchase_profile` | Dimension | `purchase_profile_key`, `discount_applied`, `frequency_of_purchases`, `payment_method`, `shipping_type` |
| `sec_category_access` | Security (hidden) | `user_email`, `category` |
| `_measure` | Measures | Number of Customer, Average Purchase Amount, Average Review Rating |

**Design choices**

- Three **one-to-many** relationships, each from a dimension to `fact_customer`, with **single-direction** filtering (dimension → fact).
- Measures live in a dedicated `_measure` table, which keeps the field list tidy.
- Low-cardinality attributes (payment method, shipping type, discount, frequency) are grouped into one `dim_purchase_profile`, so the fact table stays narrow.
- `sec_category_access` is **hidden and has no relationships**, so users cannot reach it through filter propagation.

---

## 8. Row-Level Security (my addition)

**Goal:** each user sees only the product categories they have been granted, and every visual respects that automatically.

**Security table (`sec_category_access`)**

| user_email | category |
|---|---|
| user1@company.com | Clothing |
| user1@company.com | Footwear |
| user2@company.com | Accessories |

**Role filter, applied to the `dim_product` table**

```dax
CONTAINS(
    sec_category_access,
    sec_category_access[user_email], USERPRINCIPALNAME(),
    sec_category_access[category], dim_product[category]
)
```

**How it works**

1. The expression runs once per row of `dim_product`.
2. A product row is kept only if the security table has a row where `user_email` equals the logged-in user **and** `category` equals that product's category.
3. The filter on `dim_product` flows down the relationship to `fact_customer`, so revenue, ratings and counts are all restricted.
4. A user with no entry in the security table sees no data, which is the safe default.

**Testing:** in Power BI Desktop use *Modeling → View as*, tick the role, and enter an "Other user" email, because `USERPRINCIPALNAME()` otherwise returns your own login. After publishing, assign users to the role in the Power BI Service (dataset → Security).

**Notes**

- RLS on `dim_product` filters the **fact table**, not `dim_customer`. Calculate customer counts from `fact_customer` (for example `DISTINCTCOUNT(fact_customer[customer_id])`), otherwise a restricted user could still see the full customer total.
- Email mismatches (case, UPN vs. email) return no rows, so keep the stored emails consistent with the login address.
- KPI cards, slicers and charts all recalculate for the permitted categories only.

---

## 9. Dashboard

![Customer Behavior Dashboard](Customer%20Behavior%20Dashboard.png)

**Filters:** Subscription Status, Gender, Category

**KPIs**

| KPI | Value |
|---|---|
| Number of Customers | 3.90K |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |

**Visuals:** % of customers by subscription status (donut), Revenue by Category, Sales by Category, Sales by Age Group, Revenue by Age Group.

---

## 10. Key Insights

*Chart values below are read from the dashboard and are approximate.*

1. **Clothing and Accessories carry the business.** Clothing brings in roughly $105K and Accessories roughly $75K, together about 77% of total revenue. Footwear (~$37K) and Outerwear (~$19K) make up the rest.
2. **Volume, not price, drives the category gap.** The category ranking is the same for sales count and revenue, and revenue per sale is about $58–62 in every category, so a category earns more because it sells more units.
3. **Most customers are not subscribers.** Only 27% subscribe and 73% do not, so there is a large unconverted base.
4. **Age groups are close together.** Young Adults lead revenue (~$62K) and Middle-aged follow (~$59K), while Adult and Senior sit near $55–56K. Average spend per purchase is about $60 for every group, so age shifts volume only slightly and barely changes ticket size.
5. **Customer satisfaction is moderate.** The average rating is 3.75 out of 5, which leaves room to improve.

---

## 11. Recommendations

- **Grow subscriptions.** Use the subscriber vs. non-subscriber comparison (SQL Q5) to size the spend gap, then target the 73% non-subscribers, starting with repeat buyers (Q9).
- **Protect the two core categories.** Keep Clothing and Accessories well stocked and promoted, and check whether Outerwear's low share is seasonal using the `season` field.
- **Don't over-segment by age.** Spend per purchase is nearly flat across age groups, so category and subscription levers are likely to pay off more than age-based targeting.
- **Reward loyalty.** Use the New / Returning / Loyal segments (Q7) to design retention offers.
- **Investigate low ratings.** Drill into products with the lowest average rating (Q3, reversed) to find quality or sizing issues.

---

## 12. Limitations

- The dataset has **no date column**, so trend and seasonality-over-time analysis is not possible (only the `season` label).
- 37 missing ratings were imputed with the category mean, which slightly smooths rating variation.
- Age groups are quartile-based, so their boundaries come from this dataset and may not match standard marketing age bands.
- Each customer has one row, so repeat purchasing is captured only through `previous_purchases`.

---

## 13. How to Reproduce

1. Open the notebook in Google Colab, upload `customer_shopping_behavior.csv`, and run all cells.
2. Create the table by running the `CREATE TABLE` statement in the SQL file.
3. Load the cleaned dataframe: `df.to_sql('customer_shopping_behavior', engine, if_exists='append', index=False)`. Keep database credentials in environment variables, never in the notebook.
4. Run the ten queries in PostgreSQL.
5. Open the `.pbix` file, refresh the data, and use *Modeling → View as* to test the security role.

---

## 14. Acknowledgements

Guided project by **Amlan Mohanty**. The data model and row-level security were added by me as extensions.

**Author:** **Ritesh Sharma**
