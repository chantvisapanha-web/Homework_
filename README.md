# E-Commerce Order & Delivery Performance Pitch

## 1. Topic & Dataset (25%)
- **Dataset:** Brazilian E-Commerce Public Dataset by Olist (Kaggle — `olist_orders_dataset.csv` & `olist_order_items_dataset.csv`)
- **Format & Access:** Public CSV files hosted on Kaggle (CC BY-NC-SA 4.0 license; verify dataset terms before commercial use)
- **Scope:** ~99,441 orders from 2016 to 2018 across Brazil, covering order lifecycle timestamps, seller/customer locations, freight costs, and item prices
- **Rationale:** Logistics delays and freight costs directly impact repeat purchases and marketplace ratings. Analyzing delivery variance across states and product categories provides a practical, portfolio-ready operations case study.

## 2. Three Measurable Analytical Questions (25%)
1. **Delivery Delay Rate by State:** What percentage of orders in the top 10 Brazilian states exceeded their `order_estimated_delivery_date` in 2017 vs. 2018?
2. **Freight Share by Category:** Which of the top 10 product categories have the highest median `freight_value / price` ratio, and how does that ratio differ between inter-state and same-state shipments?
3. **Late-Delivery Impact on Review Scores:** How much lower is the mean `review_score` (on a 1–5 scale) for orders delivered more than 3 days late compared to on-time orders?

## 3. Data Dictionary (25%)
| Column Name | Data Type | Description | Notes / Constraints |
| :--- | :--- | :--- | :--- |
| `order_id` | `string` | Unique identifier for each customer order | Primary key in orders table; join key to items |
| `order_purchase_timestamp` | `datetime` | Timestamp when the customer placed the order | Non-null; parse as UTC/local consistently |
| `order_delivered_customer_date` | `datetime` | Actual delivery timestamp to the customer | Null for canceled/undelivered orders; filter before delay math |
| `price` | `float` | Item price in BRL (Brazilian Real) | Positive numeric; aggregate per order for total item value |
| `freight_value` | `float` | Shipping cost for the item in BRL | Non-negative; inspect outliers/zero-freight promos |

## 4. GitHub README & Integrity (25%)
- **Planned Stack:** Python (`pandas`, `numpy`, `matplotlib`/`plotly`), SQLite/DuckDB for joins, GitHub for versioned deliverables.
- **Data Caveats:** Missing delivery timestamps on canceled orders, multi-item orders requiring aggregation before joining reviews, and Kaggle license restrictions for commercial reuse.
- **Originality Statement:** Written independently for this Week 1 assignment using publicly cited dataset documentation, with no plagiarized text.
