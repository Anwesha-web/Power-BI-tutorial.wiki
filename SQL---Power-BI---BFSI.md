# BFSI Analytics + SQL + Power BI Interview Master Guide

## 1. Tell me about yourself

### Answer

I am a Data Analyst focused on SQL queries, Power BI dashboards, DAX, business analytics, and BFSI domain analytics. I mostly work on business problems including data investigation, trend analysis, KPI tracking, and dashboard storytelling. My strengths include writing analytical SQL queries, performing RCA (Root Cause Analysis), building interactive Power BI dashboards, and translating analytical data into business insights.

I have worked on scenarios like customer churn analysis, revenue trend analysis, risk analysis, loan portfolio performace, fraud monitoring, funnel analysis, retention analysis, SLA monitoring, and operational KPI reporting. I particularly enjoy identifying why business metrics changed and presenting findings in a clear decision-making format.

---

# SECTION 1 — MOST IMPORTANT ANALYTICAL SQL INTERVIEW QUESTIONS

# 2. Difference between WHERE and HAVING

### Answer

| WHERE                                   | HAVING                                 |
| --------------------------------------- | -------------------------------------- |
| Filters rows before aggregation         | Filters aggregated data after GROUP BY |
| Cannot use aggregate functions directly | Can use aggregate functions            |
| Executes earlier                        | Executes later                         |

### Example

```sql
SELECT department, COUNT(*)
FROM employees
WHERE salary > 50000
GROUP BY department
HAVING COUNT(*) > 5;
```

### Explanation

* WHERE filters employees first.
* HAVING filters grouped departments.

---

# 3. Difference between RANK(), DENSE_RANK(), ROW_NUMBER()

### Answer

| Function   | Duplicate Rank Handling   |
| ---------- | ------------------------- |
| ROW_NUMBER | Always unique             |
| RANK       | Skips next rank after tie |
| DENSE_RANK | No skipped ranks          |

### Query

```sql
SELECT employee_name,
salary,
ROW_NUMBER() OVER(ORDER BY salary DESC) AS row_num,
RANK() OVER(ORDER BY salary DESC) AS rank_num,
DENSE_RANK() OVER(ORDER BY salary DESC) AS dense_rank_num
FROM employees;
```

### Use Cases

* ROW_NUMBER → Latest transaction
* RANK → Leaderboards
* DENSE_RANK → Top performers

---

# 4. Find Last Purchase of Every Customer

### Query

```sql
WITH ranked_orders AS (
    SELECT customer_id,
           order_id,
           order_date,
           amount,
           ROW_NUMBER() OVER(
               PARTITION BY customer_id
               ORDER BY order_date DESC
           ) AS rn
    FROM orders
)
SELECT *
FROM ranked_orders
WHERE rn = 1;
```

### Why it matters

Used in:

* Customer retention
* Churn prediction
* Recency analysis
* Banking inactivity monitoring

---

# 5. Customer Retention Rate Query

### Query

```sql
WITH current_month AS (
    SELECT DISTINCT customer_id
    FROM transactions
    WHERE transaction_date >= '2026-04-01'
),
previous_month AS (
    SELECT DISTINCT customer_id
    FROM transactions
    WHERE transaction_date BETWEEN '2026-03-01' AND '2026-03-31'
)
SELECT
ROUND(
    COUNT(c.customer_id) * 100.0 /
    (SELECT COUNT(*) FROM previous_month),
2
) AS retention_rate
FROM current_month c
JOIN previous_month p
ON c.customer_id = p.customer_id;
```

### Why it matters

Shows how many users stayed active.
Critical KPI for:

* Banking
* Insurance
* Subscription products
* Credit cards
* Loan products

---

# 6. Customer Churn Query

### Query

```sql
SELECT customer_id
FROM transactions
GROUP BY customer_id
HAVING MAX(transaction_date) < CURRENT_DATE - INTERVAL '90 days';
```

### Why it matters

Used to identify inactive customers.

### Business Action

* Retention campaigns
* Reactivation offers
* Fraud checks
* Relationship manager follow-up

---

# 7. Top 10% Customers by Revenue

### Query

```sql
SELECT *
FROM (
SELECT 
customer_id,
SUM(loan_amount) total_loan,
NTILE(10) OVER(ORDER BY SUM(loan_amount) DESC) segment
FROM loans
GROUP BY customer_id
) t
WHERE segment = 1;
```
Or

```sql
WITH ranked_customers AS (
    SELECT customer_id,
           SUM(amount) AS total_revenue,
           NTILE(10) OVER(ORDER BY total_revenue DESC) AS revenue_bucket
    FROM transactions
    GROUP BY customer_id
),

SELECT *
FROM ranked_customers
WHERE revenue_bucket = 1;
```

### Why it matters

Helps identify:

* VIP customers
* High-value banking clients
* Wealth management targets

---

# 8. Cohort Analysis Query

### Query

```sql
WITH customer_cohort AS (
    SELECT customer_id,
           MIN(DATE_TRUNC('month', transaction_date)) AS cohort_month
    FROM transactions
    GROUP BY customer_id
),
monthly_activity AS (
    SELECT customer_id,
           DATE_TRUNC('month', transaction_date) AS activity_month
    FROM transactions
)
SELECT cohort_month,
       activity_month,
       COUNT(DISTINCT m.customer_id) AS active_customers
FROM customer_cohort c
JOIN monthly_activity m
ON c.customer_id = m.customer_id
GROUP BY cohort_month, activity_month
ORDER BY cohort_month, activity_month;
```

### Why it matters

Tracks customer retention behavior over time.

---

# 9. Funnel Analysis Query

### BFSI Loan Funnel Example

```sql
SELECT
COUNT(DISTINCT lead_id) AS total_leads,
COUNT(DISTINCT CASE WHEN application_submitted = 'Y' THEN lead_id END) AS applications,
COUNT(DISTINCT CASE WHEN approved = 'Y' THEN lead_id END) AS approvals,
COUNT(DISTINCT CASE WHEN disbursed = 'Y' THEN lead_id END) AS disbursed
FROM loan_funnel;
```

### Why it matters

Measures drop-offs in:

* Loan applications
* Credit card onboarding
* Insurance onboarding

---

# 10. Fraud Detection SQL Query

### Query

```sql
SELECT *
FROM transactions
WHERE amount > (SELECT AVG(amount) + 3 * STDDEV(amount) FROM transactions)
   OR amount < (SELECT AVG(amount) - 3 * STDDEV(amount) FROM transactions);
```

### Why it matters

Used for:

* AML monitoring
* Fraud detection
* Suspicious transaction analysis

---

# 11. Revenue Trend Analysis Query

### Query

```sql
SELECT DATE_TRUNC('month', transaction_date) AS month,
       SUM(revenue) AS total_revenue
FROM sales
GROUP BY month
ORDER BY month;
```

### Why it matters

Tracks:

* Business growth
* Regional performance
* Product performance
* Seasonal trends

---

# 12. SLA Compliance Query

### Query

```sql
SELECT
ROUND(
    COUNT(CASE WHEN resolution_time <= sla_hours THEN 1 END)
    * 100.0 / COUNT(*),
2
) AS sla_compliance
FROM support_tickets;
```

### Why it matters

Critical in banking operations.
Used for:

* Service quality
* Escalation monitoring
* Customer satisfaction

---

# 13. RCA (Root Cause Analysis) SQL Scenario

## Interview Question

A bank's transaction success rate suddenly dropped. How would you investigate?

### Answer

I would:

1. Compare current vs previous transaction success rate.
2. Identify affected time/regions/product-category/channels/merchant-category.
"I will break revenue by active customers, average order/transaction value and drill down into time, region, product-category/channels/merchant-category and customer segments, identify anomalies, trend analysis, funnel analysis and then drill down into contributing factors using SQL and visualize in Power BI."
3. Check server downtime logs.
4. Analyze payment gateway failures.
5. Investigate time-based spikes.
6. Validate release/deployment timings.

### SQL Example

```sql
SELECT channel,
       transaction_status,
       COUNT(*) AS total_transactions
FROM transactions
WHERE transaction_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY channel, transaction_status;
```

---

# SECTION 2 — POWER BI INTERVIEW QUESTIONS

# 14. What is Power BI?

### Answer

Power BI is a business intelligence and data visualization tool used for:

* Interactive dashboards
* KPI reporting
* Trend analysis
* Business storytelling
* Real-time analytics

Main Components:

* Power BI Desktop
* Power BI Service
* Power BI Gateway
* Power Query
* DAX

---

# 15. Difference Between Calculated Column and Measure

| Calculated Column     | Measure                |
| --------------------- | ---------------------- |
| Stored physically     | Calculated dynamically at query time |
| Row-level calculation | Aggregated calculation |
| Uses memory           | Optimized              |

### Example Measure

```DAX
Total Revenue = SUM(Sales[Revenue])
```

---

# 16. What is DAX?

### Answer

DAX (Data Analysis Expressions) is the formula language in Power BI used for:

* KPIs
* Aggregations
* Time intelligence
* Calculated measures

---

# 17. Most Important DAX Formulas

## Total Revenue

```DAX
Total Revenue = SUM(Sales[Revenue])
```

## Profit Margin

```DAX
Profit Margin =
DIVIDE(
SUM(Sales[Profit]),
SUM(Sales[Revenue]),
0
)
```

## YoY Growth

```DAX
YoY Growth =
DIVIDE(
[Current Revenue] - [Previous Revenue],
[Previous Revenue]
)
```

## Running Total

```DAX
Running Total =
CALCULATE(
    [Total Revenue],
    FILTER(
        ALL(DateTable),
        DateTable[Date] <= MAX(DateTable[Date])
    )
)
```

---

# 18. Explain Star Schema

### Answer

Star schema is a data modeling structure where:

* Fact table contains measures.
* Dimension tables contain descriptive attributes.

### Example

Fact Table:

* Sales
* Revenue
* Transactions

Dimension Tables:

* Customer
* Product
* Region
* Time

### Why it matters

Improves:

* Query performance
* Dashboard speed
* Scalability

---

# 19. Explain Dashboard Storytelling

### Answer

Dashboard storytelling means presenting data in a business narrative format.

Example:

1. Revenue dropped 12%
2. Drop mainly from mobile channel
3. Failure rate increased after release deployment
4. South region affected most
5. Recommended rollback

### Important Elements

* KPI cards
* Trends
* Root cause visuals
* Drill-downs
* Variance analysis

---

# 20. BFSI Dashboard KPIs

## Banking KPIs

* Customer retention
* Churn rate
* NPA ratio
* Loan approval rate
* Fraud rate
* Transaction success rate
* CASA growth
* Revenue growth
* SLA compliance
* Credit utilization

---

# SECTION 3 — BFSI DOMAIN INTERVIEW QUESTIONS

# 21. What is CASA?

### Answer

CASA = Current Account Savings Account.

It measures low-cost deposits maintained by customers.

### Why it matters

Higher CASA means:

* Lower cost of funds
* Better profitability

---

# 22. What is NPA?

### Answer

NPA = Non-Performing Asset.

A loan becomes NPA when borrower fails repayment for 90+ days.

### Why it matters

Indicates:

* Credit risk
* Loan quality
* Bank financial health

---

# 23. What is Customer Lifetime Value (CLV)?

### Query

```sql
SELECT customer_id,
       SUM(revenue) AS customer_lifetime_value
FROM transactions
GROUP BY customer_id;
```

### Why it matters

Used for:

* Premium customer targeting
* Cross-selling
* Retention strategy

---

# 24. What is Cross-Sell Ratio?

Cross-Sell Ratio measures how effectively a company sells additional products/services to existing customers.

### Query

```sql
SELECT customer_id,
       COUNT(DISTINCT product_id) AS products_used
FROM customer_products
GROUP BY customer_id;
```

### Why it matters

Measures customer product adoption.

Example:

* Savings account
* Credit card
* Loan
* Insurance

---

# 25. Fraud Detection Scenario

## Interview Question

How would you detect suspicious banking behavior?

### Answer

I would monitor:

* Sudden high-value transactions
* Unusual location activity
* Multiple failed login attempts
* Rapid transaction frequency
* Night-time transaction spikes
* Device mismatch

### SQL Example

```sql
SELECT account_id,
       COUNT(*) AS failed_logins
FROM login_logs
WHERE login_status = 'FAILED'
GROUP BY account_id
HAVING COUNT(*) > 5;
```

---

# 26. Explain Banking Funnel Analysis

### Example Funnel

Lead → Application → KYC → Approval → Disbursement

### Business Objective

Identify where customers drop off.

### Example Insight

* KYC step causing 40% drop
* Mobile users abandoning application

---

# 27. Explain Churn Analysis in Banking

### Answer

Churn analysis identifies customers likely to leave.

### Common Reasons

* Poor service
* Better competitor offers
* High fees
* Loan rejection
* App performance issues

### Metrics Used

* Last transaction date
* Login frequency
* Product usage
* Complaint history

---

# SECTION 4 — SCENARIO-BASED INTERVIEW QUESTIONS

# 28.a. Revenue Suddenly Dropped — What Would You Do?

### Answer Structure

1. Validate data accuracy.
2. Compare current vs historical trends.
3. Identify impacted region/product/channel.
4. Investigate operational failures.
5. Analyze customer behavior changes.
6. Present RCA dashboard.
7. Recommend corrective actions.

---
# 28.b. Sales increased but profit decreased — why?

👉 Strong Answer (Structured Thinking)
If sales increase but profit drops, it usually means

Discounts increased
Cost of goods increased
Product mix shifted to low-margin items

👉 SQL Example:

SELECT 
    product,
    SUM(revenue) AS sales,
    SUM(cost) AS cost,
    SUM(revenue - cost) AS profit
FROM sales
GROUP BY product;

👉 Insight:
High sales ≠ high profit → margin analysis is key.

28.c.High returns in a product — how to investigate?

👉 Answer

Check product quality issues
Region-specific problems
Supplier defects

👉 SQL:

SELECT product, region, COUNT(*) AS returns
FROM returns
GROUP BY product, region;

👉 Insight:
If one region spikes → logistics issue
If all regions → product defect

# 28.d.Loan defaults increasing — what analysis?

👉 Answer

Segment customers by risk
Check income, credit score
Analyze loan type

👉 SQL:

SELECT loan_type, AVG(default_flag)
FROM loans
GROUP BY loan_type;

👉 Insight:
Helps bank reduce risk exposure.

# 28.e Inventory stockouts happening — why?

👉 Answer

Poor demand forecasting
Supply chain delays
High demand spikes

👉 SQL:

SELECT product, SUM(stock_out_flag)
FROM inventory
GROUP BY product;

👉 Insight:
Direct revenue loss if not fixed.

# 28.f. Branch performance declining — how to diagnose?

👉 Answer

Compare KPIs across branches
Identify low-performing metrics

👉 SQL:

SELECT branch, SUM(revenue)
FROM transactions
GROUP BY branch;

👉 Drill Down:

Transactions
Customer activity
Loan approvals

# 28.g. Delivery delays increasing — what to check?

👉 Answer

Logistics partner performance
Warehouse delays
Region issues

👉 SQL:

SELECT region, AVG(delivery_time)
FROM deliveries
GROUP BY region;

👉 Insight:
Delay → customer dissatisfaction → churn risk.

# 28.h. DASHBOARD SHOWING WRONG DATA
🎯 Main Answer

“If a stakeholder says data is wrong:

1. I first reproduce the issue
2. Then I validate data at each stage:
    Source (SQL tables)
    Transformation logic
    Power BI layer
3. I check for:
    Wrong joins
    Filter issues
    Data refresh problems
Once identified, I fix and clearly communicate the root cause”
🔥 Cross-Questions

👉 Q: How do you prove your data is correct?
“I reconcile dashboard numbers with source SQL queries and share both with stakeholders.”

👉 Q: What if stakeholder still disagrees?
“I walk them through logic step-by-step with data and align on definitions.”

#28.h. DATA SOURCE TO DASHBOARD (END-TO-END FLOW)
🎯 Main Answer

“Data flows like this:

Source systems → SQL database → ETL/transformations → Power BI → Dashboard

# 29. Dashboard Is Slow — How Would You Optimize?

### Answer

I would:

* Remove unnecessary columns/visuals
* Use star schema
* Reduce cardinality
* Avoid heavy calculated columns
* Use measures instead
* Optimize DAX
* Enable aggregations
* Filter unnecessary data

---

# 30. Stakeholder Wants Insights, Not Just Dashboard

### Answer

I would focus on:

* Why metric changed
* What caused it
* Business impact
* Recommended action
* Forecast/risk

Instead of just showing charts.

---

# 31. Explain a Dashboard You Would Build for Banking

### Sample Answer

I would create:

## Executive Dashboard

* Total revenue
* Transaction volume
* Active customers
* Churn rate
* Fraud alerts
* SLA compliance

## Operational Dashboard

* Branch performance
* Channel performance
* Failed transactions
* Ticket escalations

## Risk Dashboard

* NPA trends
* Fraud patterns
* High-risk accounts
* Credit utilization

---

# 32. Explain EDA (Exploratory Data Analysis)

### Answer

EDA is the process of exploring and understanding data before modeling or reporting.

### Steps

* Data cleaning
* Null analysis
* Trend analysis
* Outlier detection
* Correlation analysis
* Distribution analysis

### SQL Example

```sql
SELECT transaction_type,
       COUNT(*) AS total_transactions,
       AVG(amount) AS avg_amount,
       MAX(amount) AS max_amount
FROM transactions
GROUP BY transaction_type;
```

---

# 33. Important SQL Concepts Frequently Asked

## Joins

* INNER JOIN
* LEFT JOIN
* RIGHT JOIN
* FULL JOIN
* SELF JOIN

## Window Functions

* ROW_NUMBER
* RANK
* DENSE_RANK
* LEAD
* LAG
* NTILE

## Aggregations

* SUM
* AVG
* COUNT
* MIN
* MAX

## Advanced SQL

* CTE
* Subqueries
* Correlated Subqueries
* Recursive Queries
* Case Statements

---

# 34. Difference Between OLTP and OLAP

| OLTP                  | OLAP               |
| --------------------- | ------------------ |
| Transactional systems | Analytical systems |
| Fast inserts/updates  | Complex analysis   |
| Normalized            | Denormalized       |
| Used in applications  | Used in reporting  |

---

# 35. What Makes a Good Data Analyst?

### Answer

A good analyst should:

* Think analytically
* Ask why metrics changed
* Investigate patterns
* Understand business context
* Communicate insights clearly
* Build meaningful dashboards
* Solve business problems using data

---

# 36. Final Most Favourite Interview Questions

## SQL Favourite Questions

* Second highest salary
* Latest transaction per customer
* Running totals
* Moving averages
* Churn analysis
* Retention analysis
* Funnel analysis
* Cohort analysis
* Top N customers
* Duplicate removal

## Power BI Favourite Questions

* DAX measures
* Star schema
* Relationships
* Incremental refresh
* Dashboard optimization
* Row-level security
* Drill-through
* Bookmarks

## BFSI Favourite Questions

* Fraud detection
* NPA analysis
* Customer churn
* Loan funnel
* Revenue trends
* SLA monitoring
* Risk analysis
* CASA growth

---

# 37. Power BI Advanced Topics — Complete Coverage

# 38. What are Bookmarks in Power BI?

### Answer

Bookmarks capture the current state of a report page including:

* Filters
* Slicers
* Visual visibility
* Drill state
* Sorting

### Use Cases

* Navigation buttons
* Storytelling dashboards
* Show/Hide visuals
* Toggle between charts
* Guided presentations

### Example

A banking dashboard can use bookmarks to switch between:

* Revenue View
* Fraud View
* Customer Churn View

---

# 39. What is Drillthrough in Power BI?

### Answer

Drillthrough allows users to navigate from summary data to detailed data.

### Example

Executive dashboard shows:

* Region revenue

User clicks South Region → Opens detailed branch-level analysis.

### Banking Example

Fraud Summary → Drillthrough to suspicious transaction details.

### Why it matters

Helps stakeholders investigate root causes quickly.

---

# 40. What is Row-Level Security (RLS)?

### Answer

RLS restricts data access based on user roles.

### Example

* Mumbai manager sees only Mumbai data
* Delhi manager sees only Delhi data

### Types

1. Static RLS
2. Dynamic RLS

### Example DAX Filter

```DAX
[Region] = "Mumbai"
```

### Dynamic RLS Example

```DAX
[Email] = USERPRINCIPALNAME()
```

### Why it matters

Critical for:

* Banking compliance
* Data privacy
* Role-based access

---

# 41. What is Drill Down vs Drill Through?

| Drill Down               | Drill Through                           |
| ------------------------ | --------------------------------------- |
| Goes deeper in hierarchy | Navigates to another page               |
| Same visual              | Different page                          |
| Example: Year → Month    | Example: Region → Detailed transactions |

---

# 42. What are Relationships in Power BI?

### Answer

Relationships connect tables using common keys.

### Types

* One-to-One
* One-to-Many
* Many-to-Many

### Example

Customer Table ↔ Transactions Table

Using:

```text
customer_id
```

### Why it matters

Allows filtering across tables.

---

# 43. Active vs Inactive Relationships

| Active Relationship  | Inactive Relationship   |
| -------------------- | ----------------------- |
| Default relationship | Needs USERELATIONSHIP() |
| Solid line           | Dotted line             |

### Example

Order Date active.
Ship Date inactive.

### DAX Example

```DAX
Revenue By Ship Date = 
CALCULATE(
    SUM(Sales[Revenue]),
    USERELATIONSHIP(
        Sales[ShipDate],
        DateTable[Date]
    )
)
```

---

# 44. What is Power Query?

### Answer

Power Query is used for:

* Data cleaning
* Transformation
* ETL operations

### Common Transformations

* Remove nulls
* Split columns
* Merge tables
* Pivot/unpivot
* Change data types

### Why it matters

Prepares clean analytical datasets.

---

# 45. Difference Between Power Query and DAX

| Power Query          | DAX                  |
| -------------------- | -------------------- |
| Data transformation  | Data analysis        |
| Executes during load | Executes dynamically |
| ETL layer            | Reporting layer      |

---

# 46. What is Incremental Refresh?

### Answer

Incremental refresh loads only new/changed data instead of full dataset refresh.

### Why it matters

Improves:

* Performance
* Refresh speed
* Scalability

### Banking Example

Load only latest daily transactions instead of entire 5-year history.

---

# 47. What is a Slicer?

### Answer

Slicers are visual filters used to interactively filter reports.

### Examples

* Region slicer
* Date slicer
* Product slicer
* Branch slicer

### Why it matters

Improves dashboard interactivity.

---

# 48. What is a KPI Visual?

### Answer

KPI visuals display:

* Current metric
* Target metric
* Trend

### Banking Examples

* Revenue target achievement
* SLA compliance
* Churn reduction

---

# 49. What are Tooltips?

### Answer

Tooltips show additional information when hovering over visuals.

### Example

Hover on revenue chart:

* Revenue
* YoY growth
* Customer count
* Profit margin

### Why it matters

Provides deeper insights without cluttering dashboard.

---

# 50. What is Conditional Formatting?

### Answer

Conditional formatting highlights data dynamically.

### Examples

* Red for losses
* Green for profits
* High fraud risk highlighted

### Banking Use Case

Highlight branches with:

* High NPA
* Low SLA
* High churn

---

# 51. What are Hierarchies?

### Answer

Hierarchies allow structured drill-down.

### Example

Year → Quarter → Month → Day

### Why it matters

Enables multi-level analysis.

---

# 52. What is a Matrix Visual?

### Answer

Matrix is like an advanced pivot table.

### Features

* Rows and columns grouping
* Expand/collapse
* Totals/subtotals

### Banking Example

Revenue by:

* Region
* Product
* Branch

---

# 53. What are Parameters in Power BI?

### Answer

Parameters allow dynamic user-driven analysis.

### Example

User selects:

* Top 5 customers
* Top 10 customers
* Top 20 customers

---

# 54. What is Data Modeling?

### Answer

Data modeling organizes tables and relationships efficiently.

### Best Practices

* Use star schema
* Avoid many-to-many
* Reduce cardinality
* Use dimension tables

---

# 55. Explain Cardinality

### Answer

Cardinality defines relationship uniqueness.

### Types

* One-to-One
* One-to-Many
* Many-to-One
* Many-to-Many

### Why it matters

Impacts performance and filtering.

---

# 56. What is Bidirectional Filtering?

### Answer

Bidirectional filtering allows filters to flow both ways between tables.

### Risk

Can create ambiguity and performance issues.

### Best Practice

Use only when necessary.

---

# 57. What is CALCULATE() in DAX?

### Answer

CALCULATE modifies filter context.

### Example

```DAX
High Value Revenue = 
CALCULATE(
    SUM(Sales[Revenue]),
    Sales[Revenue] > 10000
)
```

### Why it matters

Most important DAX function.

---

# 58. Explain Filter Context vs Row Context

| Filter Context                 | Row Context                |
| ------------------------------ | -------------------------- |
| Based on filters/visuals       | Row-wise calculation      |
| Used in measures               | Used in calculated columns |

### Example

Measures operate in filter context.
Calculated columns operate row by row.

---

# 59. Important DAX Interview Functions

## CALCULATE()

```DAX
CALCULATE(SUM(Sales[Revenue]))
```

## FILTER()

```DAX
FILTER(Sales, Sales[Revenue] > 1000)
```

## ALL()

```DAX
ALL(Sales)
```

## RELATED()

```DAX
RELATED(Customer[CustomerName])
```

## IF()

```DAX
IF(Sales[Revenue] > 1000, "High", "Low")
```

## SWITCH()

```DAX
SWITCH(
TRUE(),
Sales[Score] >= 90, "Excellent",
Sales[Score] >= 70, "Good",
"Average"
)
```

---

# 60. What is Gateway in Power BI?

### Answer

Gateway connects on-premises data sources to Power BI Service.

### Types

* Personal Gateway
* Enterprise Gateway

### Why it matters

Enables scheduled refresh.

---

# 61. What is Power BI Service?

### Answer

Power BI Service is the cloud platform for:

* Publishing reports
* Sharing dashboards
* Scheduling refresh
* Collaboration

---

# 62. What is Power BI Desktop?

### Answer

Power BI Desktop is used for:

* Data modeling
* Dashboard creation
* DAX development
* Report design

---

# 63. What is Composite Model?

### Answer

Composite model combines:

* Import mode
* DirectQuery

### Why it matters

Balances performance and real-time access.

---

# 64. Import Mode vs DirectQuery

| Import Mode           | DirectQuery                   |
| --------------------- | ----------------------------- |
| Faster                | Real-time                     |
| Stores data in memory | Queries source directly       |
| Better performance    | Depends on source performance |

---

# 65. What is Scheduled Refresh?

### Answer

Scheduled refresh automatically updates reports.

### Banking Example

Daily refresh of:

* Transactions
* Fraud data
* Customer KPIs

---

# 66. Explain Dashboard Optimization Techniques

### Answer

Optimization techniques:

* Use star schema
* Reduce columns
* Avoid unnecessary visuals
* Optimize DAX
* Use measures instead of calculated columns
* Avoid many-to-many relationships
* Use aggregations
* Enable incremental refresh

---

# 67. Explain Power BI Dashboard Design Best Practices

### Answer

Best practices:

* Keep layout clean
* Prioritize KPIs at top
* Use consistent formatting
* Avoid overcrowding
* Focus on storytelling
* Use drill-throughs
* Use proper filters/slicers

---

# 68. Explain Banking Risk Dashboard

### Key Visuals

* NPA trends
* High-risk customers
* Fraud spikes
* Credit exposure
* Region-wise defaults
* Loan delinquency

### Business Goal

Reduce financial risk.

---

# 69. Explain Fraud Dashboard

### KPIs

* Suspicious transactions
* Failed logins
* AML alerts
* Unusual transaction spikes
* Geographic anomalies

### Visuals

* Heatmaps
* Time-series trends
* Drillthrough investigations

---

# 70. Explain Customer Churn Dashboard

### KPIs

* Churn rate
* Active customers
* Retention rate
* Product usage
* Complaint trends

### Insights

* Why customers leave
* Which segment is at risk
* Retention opportunities

---

# 71. Most Asked Power BI Scenario Questions

## Scenario 1

Dashboard suddenly becomes slow.

### Answer

Check:

* DAX complexity
* Relationships
* Data size
* Visual overload
* DirectQuery bottlenecks

---

## Scenario 2

Stakeholder says dashboard is confusing.

### Answer

Improve:

* Storytelling
* KPI prioritization
* Visual clarity
* Navigation
* Drillthrough flow

---

## Scenario 3

Different managers should see different data.

### Answer

Use Row-Level Security.

---

## Scenario 4

Need near real-time transaction monitoring.

### Answer

Use DirectQuery with optimized source queries.

---

# 72. Strong Closing Answer for Interviews

### Answer

I enjoy analytical investigation work where I can identify business problems, analyze patterns, and generate actionable insights using SQL and Power BI. I am particularly interested in BFSI analytics because it combines data analysis, customer behavior analysis, operational monitoring, and decision-making impact.

My focus is not just creating reports, but understanding why something happened, what the business impact is, and what action should be taken.
