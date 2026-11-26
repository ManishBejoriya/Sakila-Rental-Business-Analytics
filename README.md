# Sakila Rental Business Analytics (Data Analysis project)
Developed an end-to-end SQL-based data analytics project using the Sakila Sample Database, which represents a fictional DVD rental business. The project focuses on analyzing customer behavior, rental transactions, film performance, revenue trends, and store operations to generate meaningful business insights.

## Project Objectives

Analyze customer purchasing and rental behavior.

Identify top-performing films and categories based on rental demand and revenue.

Evaluate monthly revenue trends and growth patterns.

Segment customers based on recency, frequency, and monetary value (RFM).

Analyze customer retention and inactive customer patterns.

Compare revenue and operational performance across stores.

## Tools & Technologies

Database: MySQL 8.0

SQL: Joins, Subqueries, CTEs, Aggregate Functions, CASE Statements

Advanced SQL: Window Functions, LAG(), NTILE(), DENSE_RANK(), Views

Analytical Techniques: RFM Analysis, Cohort Analysis, Retention Analysis, Revenue Trend Analysis

## Key Analysis Performed

- Customer Analysis – Identified high-value customers and spending patterns.

- Film Performance – Evaluated the most frequently rented films.

- Revenue Analysis – Analyzed revenue by category and month.

- Customer Segmentation – Classified customers using RFM methodology.

- Retention Analysis – Evaluated repeat customer activity and retention.

- Store Performance – Compared revenue and rental transactions across stores.

- Operational Analysis – Identified late returns and inventory availability.

## Analysis & Queries
### Q1: Find the top 10 customers by total amount paid.
```sql
SELECT
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    COUNT(p.payment_id) AS payment_count,
    ROUND(SUM(p.amount), 2) AS lifetime_payment
FROM customer c
JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id, customer_name
ORDER BY lifetime_payment DESC
LIMIT 10;
```

### Q2: List the 10 most-rented films.
```sql
SELECT
    f.film_id,
    f.title,
    COUNT(r.rental_id) AS rental_count
FROM film f
JOIN inventory i ON i.film_id = f.film_id
JOIN rental r ON r.inventory_id = i.inventory_id
GROUP BY f.film_id, f.title
ORDER BY rental_count DESC, f.title
LIMIT 10;
```

### Q3: Revenue by film category.
```sql
SELECT
    cat.name AS category,
    COUNT(DISTINCT r.rental_id) AS rentals,
    ROUND(SUM(p.amount), 2) AS revenue
FROM category cat
JOIN film_category fc ON fc.category_id = cat.category_id
JOIN inventory i ON i.film_id = fc.film_id
JOIN rental r ON r.inventory_id = i.inventory_id
JOIN payment p ON p.rental_id = r.rental_id
GROUP BY cat.category_id, cat.name
ORDER BY revenue DESC;
```

 ### Q4: Monthly revenue trend.
 ```sql
SELECT
    DATE_FORMAT(payment_date, '%Y-%m') AS revenue_month,
    COUNT(*) AS transactions,
    ROUND(SUM(amount), 2) AS monthly_revenue
FROM payment
GROUP BY DATE_FORMAT(payment_date, '%Y-%m')
ORDER BY revenue_month;
```

### Q5: Customers who have never rented a film.
```sql
SELECT
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email
FROM customer c
LEFT JOIN rental r ON r.customer_id = c.customer_id
WHERE r.rental_id IS NULL
ORDER BY c.customer_id;
```

### Q6: Month-over-month revenue growth using LAG.
```sql
WITH monthly_revenue AS (
    SELECT
        CAST(DATE_FORMAT(payment_date, '%Y-%m-01') AS DATE) AS month_start,
        SUM(amount) AS revenue
    FROM payment
    GROUP BY CAST(DATE_FORMAT(payment_date, '%Y-%m-01') AS DATE)
),
with_previous AS (
    SELECT
        month_start,
        revenue,
        LAG(revenue) OVER (ORDER BY month_start) AS previous_month_revenue
    FROM monthly_revenue
)
SELECT
    month_start,
    ROUND(revenue, 2) AS revenue,
    ROUND(previous_month_revenue, 2) AS previous_month_revenue,
    ROUND(100 * (revenue - previous_month_revenue) /
          NULLIF(previous_month_revenue, 0), 2) AS mom_growth_pct
FROM with_previous
ORDER BY month_start;
```

### Q7: Running cumulative revenue by payment date.
```sql
WITH daily_revenue AS (
    SELECT DATE(payment_date) AS payment_day, SUM(amount) AS revenue
    FROM payment
    GROUP BY DATE(payment_date)
)
SELECT
    payment_day,
    ROUND(revenue, 2) AS daily_revenue,
    ROUND(SUM(revenue) OVER (
        ORDER BY payment_day
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ), 2) AS cumulative_revenue
FROM daily_revenue
ORDER BY payment_day;
```

### Q8: Customer retention: customers active in consecutive calendar months.
```sql
WITH customer_months AS (
    SELECT DISTINCT customer_id,
           CAST(DATE_FORMAT(payment_date, '%Y-%m-01') AS DATE) AS activity_month
    FROM payment
),
month_pairs AS (
    SELECT
        cur.activity_month,
        COUNT(DISTINCT cur.customer_id) AS active_customers,
        COUNT(DISTINCT prev.customer_id) AS retained_from_previous_month
    FROM customer_months cur
    LEFT JOIN customer_months prev
      ON prev.customer_id = cur.customer_id
     AND prev.activity_month = DATE_SUB(cur.activity_month, INTERVAL 1 MONTH)
    GROUP BY cur.activity_month
)
SELECT
    activity_month,
    active_customers,
    retained_from_previous_month,
    ROUND(100 * retained_from_previous_month /
          NULLIF((SELECT COUNT(DISTINCT customer_id)
                  FROM customer_months p
                  WHERE p.activity_month = DATE_SUB(mp.activity_month, INTERVAL 1 MONTH)), 0), 2)
          AS month_over_month_retention_pct
FROM month_pairs mp
ORDER BY activity_month;
```

### Q9:Film revenue contribution and Pareto-style cumulative share.
```sql
WITH film_revenue AS (
    SELECT
        f.film_id,
        f.title,
        SUM(p.amount) AS revenue
    FROM film f
    JOIN inventory i ON i.film_id = f.film_id
    JOIN rental r ON r.inventory_id = i.inventory_id
    JOIN payment p ON p.rental_id = r.rental_id
    GROUP BY f.film_id, f.title
),
ranked AS (
    SELECT *,
        SUM(revenue) OVER (ORDER BY revenue DESC, title) AS cumulative_revenue,
        SUM(revenue) OVER () AS total_revenue
    FROM film_revenue
)
SELECT
    film_id,
    title,
    ROUND(revenue, 2) AS film_revenue,
    ROUND(100 * revenue / total_revenue, 2) AS revenue_share_pct,
    ROUND(100 * cumulative_revenue / total_revenue, 2) AS cumulative_revenue_share_pct
FROM ranked
ORDER BY revenue DESC, title;
```

### Q10: Store-level performance: revenue, rentals and unique customers.
```sql
SELECT
    s.store_id,
    COUNT(DISTINCT r.rental_id) AS rental_count,
    COUNT(DISTINCT r.customer_id) AS unique_customers,
    ROUND(SUM(p.amount), 2) AS revenue,
    ROUND(SUM(p.amount) / NULLIF(COUNT(DISTINCT r.rental_id), 0), 2) AS revenue_per_rental
FROM store s
JOIN customer c ON c.store_id = s.store_id
LEFT JOIN rental r ON r.customer_id = c.customer_id
LEFT JOIN payment p ON p.rental_id = r.rental_id
GROUP BY s.store_id
ORDER BY revenue DESC;
```

##  Conclusion

The Sakila Rental Business Analytics project provided an opportunity to explore and analyze a relational database using MySQL and SQL techniques. The primary objective was to transform raw rental, customer, payment, film, and store data into meaningful business insights.

Throughout this project, I applied fundamental, intermediate, and advanced SQL concepts, including Joins, Aggregate Functions, Subqueries, Common Table Expressions (CTEs), CASE Statements, and Window Functions.
