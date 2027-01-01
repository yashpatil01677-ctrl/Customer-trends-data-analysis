# Customer-trends-data-analysis
This project presents an industry-standard, end-to-end data analytics workflow that mirrors the real responsibilities of professional analysts in modern businesses. It covers every key stage, from data preparation and modeling to insight generation, visualization, and reporting.

## Business Question

> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?
>
> ![Customer Behavior Dashboard](Dashboard.png)

## Dataset

`customer_shopping_behavior.csv` has 3,900 rows and 18 columns covering demographics, purchase details and shopping behavior. `Review Rating` has 37 missing values.

## Workflow

1. **Prepare (Python, pandas):** impute missing ratings with the category median, rename columns to snake_case, create `age_group` and `purchase_frequency_days`, drop the redundant `promo_code_used`.
2. **Analyze (PostgreSQL):** answer 10 business questions on revenue, segments, products, discounts and subscriptions.
3. **Visualize (Power BI):** interactive dashboard filtered by subscription status, gender, category and shipping type.
4. **Communicate:** written report and presentation.

## Key Findings

| Area | Finding |
|---|---|
| Revenue | $233,081 total; average purchase $59.76 |
| Gender | Male $157,890; female $75,191 |
| Subscriptions | 27% subscribe. Average spend is similar: $59.49 (subscribers) vs $59.87 |
| Shipping | Express averages $60.48; Standard $58.46 |
| Loyalty | Loyal 3,116; Returning 701; New 83 |
| Age | Young Adults contribute the most revenue ($62,143) |
| Ratings | Gloves (3.86), Sandals (3.84), Boots (3.82) rank highest |
| Discounts | Hats (50%), Sneakers (49.66%), Coats (49.07%) are discounted most often |

Segments are based on previous purchases: New (1), Returning (2–10), Loyal (all other values).

**Data limitation:** in this dataset, no female customer has a subscription or a discount applied. Treat gender, subscription and discount comparisons with caution.

## Recommendations

- Promote exclusive subscriber benefits and test whether they change spending.
- Reward repeat buyers through a loyalty program.
- Review the discount policy to protect margins.
- Feature top-rated and best-selling products in campaigns.
- Target high-revenue age groups and express-shipping users.

## Repository Contents

| File | Description |
|---|---|
| `Business_Problem__Document.pdf` | Problem statement and deliverables |
| `customer_shopping_behavior.csv` | Raw dataset |
| `customer_behavior_sql_queries.sql` | SQL analysis |
| `customer_behavior_dashboard.pbix` | Power BI dashboard |
| `Customer_Shopping_Behavior_Analysis.pdf` | Project report |
| `Customer-Shopping-Behavior-Analysis.pptx` | Stakeholder presentation |
