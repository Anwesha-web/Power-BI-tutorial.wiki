# 1. Project Overview

| Field | Details |
|---|---|
| Client | RBC (Royal Bank of Canada) |
| Domain | Banking / Financial Services |
| Project Name | Enterprise Banking Analytics & Regulatory Reporting Platform |

## Project Objective

The project was built to provide:

- Executive dashboards
- Customer analytics
- Transaction monitoring
- Regulatory reporting
- Operational KPI tracking
- Branch performance analysis
- Digital banking insights
- Risk & compliance monitoring

The goal was to replace manual Excel reporting with centralized automated Power BI reporting solutions.

We automated reporting using:

- PostgreSQL
- Power BI
- Power Query
- DAX
- Power BI Service

---

# 2. Team Structure

| Role | Responsibility |
|---|---|
| Business Analysts | Gather requirements from stakeholders |
| Data Engineers | Build ETL pipelines |
| SQL Developers | Data extraction and transformation |
| Power BI Developers | Dashboard creation and DAX development |
| QA Team | Testing and validation |
| Project Manager | Sprint and delivery management |
| Client Stakeholders | UAT and feedback |

---

# 3. My Role as Senior Power BI Developer

I worked as a Senior Power BI Developer responsible for:

- Requirement gathering discussions
- Understanding banking KPIs
- Writing complex SQL queries
- Data modeling
- DAX development
- Report optimization
- Dashboard development
- Row-level security
- Incremental refresh
- Performance tuning
- Publishing and deployment
- User training and support

---

# 4. Banking Business Areas Covered

The project covered:

- Transaction analytics
- Customer analytics
- Loan analytics
- CASA analysis
- NPA monitoring
- Cross-sell analysis
- Risk analysis
- Fraud/anomaly detection
- ATM monitoring
- Branch performance
- Digital banking adoption

---

# 5. Data Sources Used

We used multiple data sources:

| Data Source | Example Tables / Files Used | Purpose |
|---|---|---|
| PostgreSQL | Transactions, Accounts, Loans, ATM_Status, Branch_Master | Core transactional banking data |
| Oracle | Customers, Customer_Products, Loan_Customers, KYC_Master | Customer master and loan system data |
| Excel Files | Manual_Adjustments.xlsx, Branch_Targets.xlsx, Monthly_KPI.xlsx | Manual adjustments and business inputs |
| CSV Files | Vendor_Transactions.csv, ATM_Vendor_Data.csv, External_Customer_Data.csv | Vendor uploads and external datasets |
| APIs | RealTime_Transactions_API, DigitalBanking_API, PaymentGateway_API | Real-time transaction feeds |
| SharePoint | Compliance_Documents, Audit_Reports, Regulatory_Files | Compliance and audit-related documents |

---

# 6. End-to-End Workflow Followed

## Step 1 — Requirement Gathering

Business users explained:

- What reports they needed
- Current pain points
- KPI definitions
- Reporting frequency
- Security requirements

### Example Requirements

- Monitor failed transactions daily
- Analyze CASA growth
- Detect unusual transaction spikes
- Track branch-wise NPA ratio
- Analyze customer churn
- Monitor ATM downtime
- Compare digital banking adoption

---

## Step 2 — Source System Analysis

We analyzed:

- Source tables
- Data relationships
- Data quality
- Historical data volume
- Refresh frequency

### Data Sources Used

| Source | Usage |
|---|---|
| PostgreSQL | Transactional data |
| Oracle | Customer & loan systems |
| Excel | Manual adjustments |
| CSV | External vendor data |
| APIs | Near real-time transaction feeds |
| SharePoint | Compliance uploads |

---

# 7. SQL Data Validation (Before Analysis)

This is a very important step in real projects.

Before creating reports, we first validated raw banking data.

## Why Validation Was Needed

Raw banking data contained:

- Null values
- Duplicate transactions
- Missing customer mappings
- Invalid dates
- Incorrect balances
- Orphan records
- Data mismatches

Without cleaning:

- KPIs become inaccurate
- Reports become unreliable

---

## A. Null Validation

### Query

```sql
SELECT *
FROM Transactions
WHERE
    Customer_ID IS NULL
    OR Transaction_Amount IS NULL
    OR Transaction_Date IS NULL;
```

---

## B. Handling Missing Values Using COALESCE

`COALESCE()` is commonly used in SQL projects to replace NULL values with default values during validation, reporting, or transformation.

### Example Query

```sql
SELECT
    COALESCE(Customer_ID,0) AS Customer_ID,
    COALESCE(Customer_Name,'UNKNOWN') AS Customer_Name,
    COALESCE(Email,'NOT AVAILABLE') AS Email
FROM Customers;
```

---

## C. Replacing Missing Numeric Values

### Example Query

```sql
SELECT
    Transaction_ID,
    COALESCE(Transaction_Amount,0) AS TransactionAmount
FROM Transactions;
```

---

## D. Duplicate Validation

### Query

```sql
SELECT
    Transaction_ID,
    COUNT(*) AS DuplicateCount
FROM Transactions
GROUP BY Transaction_ID
HAVING COUNT(*) > 1;
```

---

## E. Referential Integrity Validation

### Query

```sql
SELECT *
FROM Transactions T
LEFT JOIN Customers C
ON T.Customer_ID = C.Customer_ID
WHERE C.Customer_ID IS NULL;
```

---

## F. Invalid Date Validation

### Query

```sql
SELECT *
FROM Transactions
WHERE Transaction_Date > CURRENT_DATE;
```

---

# B. Checking Invalid Email Formats

### Query

```sql
SELECT *
FROM Customers
WHERE Email NOT LIKE '%@%.%';
```

### Purpose

Used to detect:

- Incorrect customer email entries
- Invalid communication records
- CRM quality issues

---

## G. Negative Amount Validation

### Query

```sql
SELECT *
FROM Transactions
WHERE Transaction_Amount < 0;
```

---

## H. Finance Reconciliation Validation

Compared:

- SQL totals
- Finance reports
- Existing legacy reports

### Query

```sql
SELECT
    SUM(t.Transaction_Amount) AS SQL_Total,
    SUM(f.Report_Amount) AS Finance_Report_Total,
    SUM(t.Transaction_Amount) - SUM(f.Report_Amount) AS Difference
FROM Transactions t
INNER JOIN Finance_Report f
    ON t.Transaction_ID = f.Transaction_ID
WHERE t.Transaction_Status = 'SUCCESS';
```

---

# 8. SQL Data Cleaning

After validation, we cleaned the data.

## A. Removing Duplicates

### Query
```sql
DELETE FROM Transactions
WHERE ctid NOT IN
(SELECT MIN(ctid)
FROM Transactions
GROUP BY Transaction_ID
);
```
```sql
WITH DuplicateCTE AS
(
    SELECT 
        ctid,
        ROW_NUMBER() OVER
        (
            PARTITION BY Transaction_ID
            ORDER BY Load_Date DESC
        ) AS RN
    FROM Transactions
)

DELETE FROM Transactions
WHERE ctid IN
(
    SELECT ctid
    FROM DuplicateCTE
    WHERE RN > 1
);
```

Or

```sql
DELETE FROM Transactions
WHERE ctid IN
(
    SELECT ctid
    FROM
    (
        SELECT
            ctid,
            ROW_NUMBER() OVER
            (
                PARTITION BY Transaction_ID
                ORDER BY Load_Date DESC
            ) AS RN
        FROM Transactions
    ) t
    WHERE RN > 1
);
```

---

## B. Standardizing Text Values

### Query

```sql
UPDATE Transactions
SET Transaction_Status = UPPER(Transaction_Status);
```

---

## C. Trimming Extra Spaces

### Query

```sql
UPDATE Customers
SET Customer_Name = TRIM(Customer_Name);
```

---

## D. Date Conversion

### Query

```sql
SELECT
    CAST(Transaction_Date AS DATE)
FROM Transactions;
```

---

## E. DATE_TRUNC for Date Extraction

### Example Query

```sql
SELECT
    DATE_TRUNC('day', Transaction_Date) AS TransactionDay,
    COUNT(*) AS TotalTransactions,
    SUM(Transaction_Amount) AS TotalAmount
FROM Transactions
GROUP BY DATE_TRUNC('day', Transaction_Date);
```

---

## F. Monthly Aggregation Using DATE_TRUNC

### Example Query

```sql
SELECT
    DATE_TRUNC('month', Transaction_Date) AS TransactionMonth,
    SUM(Transaction_Amount) AS MonthlyRevenue
FROM Transactions
GROUP BY DATE_TRUNC('month', Transaction_Date)
ORDER BY TransactionMonth;
```

---

## G. DATE_TRUNC with Branch Analysis

### Example Query

```sql
SELECT
    Branch_ID,
    DATE_TRUNC('month', Transaction_Date) AS Month,
    COUNT(*) AS TotalTransactions,
    SUM(Transaction_Amount) AS Revenue
FROM Transactions
GROUP BY
    Branch_ID,
    DATE_TRUNC('month', Transaction_Date);
```

---

## H. Replacing Null Values

### Query

```sql
UPDATE Customers
SET Email='UNKNOWN'
WHERE Email IS NULL;
```

---

# 9. Power Query Transformations (Very Important)

After SQL extraction, additional cleaning and shaping were done in Power Query.

## Why Power Query Was Used

Power Query helped:

- Transform data visually
- Shape datasets
- Merge multiple sources
- Handle business formatting
- Improve model readiness

---

## Transformations Performed in Power Query

### A. Data Type Conversion

#### Example

Transaction date came as text.

Used:
Using Power Query Transform → Change Data Type → Date

```powerquery
Date.From([TransactionDate])
```

---

### B. Removing Null Rows

Used:

- Remove rows option
- Conditional filtering

---

### C. Splitting Columns

#### Example

Full name:

```text
John Smith
```

Split into:

- First Name
- Last Name

---

### D. Merging Queries

Merged:

- Transactions
- Customer data
- Branch data

Using:

- Merge Queries

Equivalent to SQL joins.

---

### E. Appending Queries

Used append when combining:

- Monthly files
- Regional datasets

---

### F. Pivot / Unpivot

Used for:

- Reshaping transaction metrics
- Dynamic reporting

---

### G. Removing Duplicates

Used:

```text
Remove Duplicates
```

inside Power Query.

---

### H. Conditional Columns

Created columns like:

```text
IF Transaction_Amount > 100000
THEN "High Value"
ELSE "Normal"
```

---

### I. Query Folding

Very important optimization technique.

Transformations were pushed back to PostgreSQL source instead of Power BI processing locally.

#### Benefit

- Faster refresh
- Reduced memory usage

---

# 10. Data Analysis Performed

## A. Transaction Analysis

Analyzed:

- Daily transaction trends
- Failed transactions
- Peak transaction hours
- Branch transaction patterns

### SQL

```sql
SELECT
    Branch_ID,
    COUNT(*) AS TotalTransactions,
    SUM(Transaction_Amount) AS TotalRevenue
FROM Transactions
WHERE Transaction_Status='SUCCESS'
GROUP BY Branch_ID;
```

### Insights Generated

- High-performing branches
- Branches with high failure rate
- Peak banking periods

---

## B. Customer Analysis

Analyzed:

- Active customers
- Inactive customers
- Customer churn
- Product adoption
- Digital banking users

### Active Customer SQL

```sql
SELECT DISTINCT Customer_ID
FROM Transactions
WHERE Transaction_Date >= CURRENT_DATE - INTERVAL '90 days';
```

---

## C. Customer Segmentation

### Objective

Segment customers based on transaction amount and banking activity.

### SQL Query

```sql
SELECT
    Customer_ID,
    SUM(Transaction_Amount) AS TotalSpend,
    CASE
        WHEN SUM(Transaction_Amount) >= 1000000 THEN 'Premium'
        WHEN SUM(Transaction_Amount) >= 500000 THEN 'Gold'
        WHEN SUM(Transaction_Amount) >= 100000 THEN 'Silver'
        ELSE 'Regular'
    END AS CustomerSegment
FROM Transactions
GROUP BY Customer_ID;
```

### Business Use

Used for:

- Targeted marketing
- Product recommendations
- Customer retention campaigns
- VIP customer identification

---

## D. Customer Churn Analysis

### SQL Query

```sql
SELECT DISTINCT Customer_ID
FROM Transactions
WHERE Transaction_Date >= CURRENT_DATE - INTERVAL '6 months'

EXCEPT

SELECT DISTINCT Customer_ID
FROM Transactions
WHERE Transaction_Date >= CURRENT_DATE - INTERVAL '3 months';
```

### Logic

- Customers active in last 6 months
- But not active in last 3 months
- Considered churned customers

---

## E. Customer Retention Analysis

### SQL Query

```sql
SELECT DISTINCT T1.Customer_ID
FROM
(
    SELECT DISTINCT Customer_ID
    FROM Transactions
    WHERE Transaction_Date >= CURRENT_DATE - INTERVAL '6 months'
) T1

INNER JOIN

(
    SELECT DISTINCT Customer_ID
    FROM Transactions
    WHERE Transaction_Date >= CURRENT_DATE - INTERVAL '3 months'
) T2

ON T1.Customer_ID = T2.Customer_ID;
```

### Business Use

Used to measure:

- Customer retention rate
- Loyal customer base
- Digital banking engagement

---

## F. CASA Analysis

### CASA Meaning

CASA =

- Current Account
- Savings Account

Used heavily in banking.

### Analysis Done

Analyzed:

- CASA balance growth
- CASA contribution %
- Branch-wise CASA trends

### SQL

```sql
SELECT
    Branch_ID,
    SUM(Account_Balance) AS CASA_Balance
FROM Accounts
WHERE Account_Type IN ('Savings','Current')
GROUP BY Branch_ID;
```

---

## G. NPA Ratio Analysis

### NPA Meaning

Non-Performing Assets

Loans where customers stopped repayment.

### Formula

```text
NPA Ratio =
Non Performing Loans / Total Loans
```

### SQL

```sql
SELECT
    SUM(CASE
            WHEN Loan_Status='NPA'
            THEN Loan_Amount
            ELSE 0
        END) * 100.0
    /
    SUM(Loan_Amount) AS NPA_Ratio
FROM Loans;
```

---

## H. Cross-Sell Analysis

### Objective

Identify customers using multiple banking products.

### Examples

- Savings account + credit card
- Loan + insurance
- Credit card + investment products

### SQL

```sql
SELECT
    Customer_ID,
    COUNT(DISTINCT Product_Type) AS ProductCount
FROM Customer_Products
GROUP BY Customer_ID;
```

### Insights

Helped identify:

- Upselling opportunities
- Product penetration

---

## I. Risk Analysis

### Analysis Performed

- High-risk loan customers
- Branch risk exposure
- Default probability
- High-value risky transactions

### SQL

```sql
SELECT
    Customer_ID,
    Credit_Score,
    Loan_Amount
FROM Loans
WHERE Credit_Score < 600;
```

---

## J. Transaction Anomaly Detection

### Objective

Detect abnormal transactions using statistical deviation logic.

### SQL Query

```sql
SELECT *
FROM transactions
WHERE amount > (
    SELECT AVG(amount) + 3 * STDDEV(amount)
    FROM transactions
)
OR amount < (
    SELECT AVG(amount) - 3 * STDDEV(amount)
    FROM transactions
);
```

### Logic Used

Transaction is treated as anomaly if:

```text
Amount > Average + (3 × Standard Deviation)
```

or

```text
Amount < Average - (3 × Standard Deviation)
```

### Business Use

Used for:

- Fraud detection
- Suspicious transaction monitoring
- Risk analysis
- Compliance reporting

---

## K. ATM Monitoring Analysis

Analyzed:

- ATM uptime %
- Downtime trends
- Failure frequency

### SQL

```sql
SELECT
    ATM_ID,
    SUM(Uptime_Hours) AS Uptime,
    SUM(Downtime_Hours) AS Downtime
FROM ATM_Status
GROUP BY ATM_ID;
```

---

# 11. Example SQL Query – Transaction Summary

```sql
SELECT 
    Branch_ID,
    CAST(Transaction_Date AS DATE) AS TransactionDate,
    COUNT(*) AS TotalTransactions,
    SUM(Transaction_Amount) AS TotalAmount
FROM Transactions
WHERE Transaction_Status = 'SUCCESS'
GROUP BY 
    Branch_ID,
    CAST(Transaction_Date AS DATE);
```

## Purpose

Used to calculate:

- Daily branch transaction count
- Total transaction amount

---

# 12. Example SQL Query – Failed Transactions

```sql
SELECT 
    Branch_ID,
    COUNT(*) AS FailedTransactions
FROM Transactions
WHERE Transaction_Status = 'FAILED'
GROUP BY Branch_ID;
```

## Business Use

To identify branches with high transaction failures.

---

# 13. Example SQL Query – Duplicate Detection

```sql
SELECT 
    Customer_ID,
    COUNT(*) AS DuplicateCount
FROM Customers
GROUP BY Customer_ID
HAVING COUNT(*) > 1;
```

## Purpose

Data quality validation.

---

# 14. Example SQL Query – Window Function

```sql
SELECT
    Customer_ID,
    Transaction_Date,
    Transaction_Amount,
    SUM(Transaction_Amount) OVER
    (
        PARTITION BY Customer_ID
        ORDER BY Transaction_Date
    ) AS RunningTotal
FROM Transactions;
```

## Used For

Customer spending trend analysis.

---

# 15. Example SQL Query – Ranking Top Branches

```sql
SELECT *
FROM
(
    SELECT
        Branch_ID,
        SUM(Transaction_Amount) AS Revenue,
        RANK() OVER
        (
            ORDER BY SUM(Transaction_Amount) DESC
        ) AS RankNo
    FROM Transactions
    GROUP BY Branch_ID
) A
WHERE RankNo <= 10;
```

---

# 16. Stored Procedures Used

We created stored procedures for:

- Daily data extraction
- Pre-aggregated reporting tables
- Incremental loads

## Example

```sql
CREATE OR REPLACE FUNCTION usp_daily_transaction_load()
RETURNS void
LANGUAGE plpgsql
AS
$$
BEGIN

INSERT INTO Daily_Transaction_Summary
SELECT
    Branch_ID,
    CAST(Transaction_Date AS DATE),
    COUNT(*),
    SUM(Transaction_Amount)
FROM Transactions
WHERE Transaction_Date >= CURRENT_DATE - INTERVAL '1 day'
GROUP BY
    Branch_ID,
    CAST(Transaction_Date AS DATE);

END;
$$;
```
---

# 17. SQL Performance Optimization

## A. Indexing

### Added Indexes

```sql
CREATE INDEX IDX_CustomerID
ON Transactions(Customer_ID);
```

---

## B. Partitioning

Partitioned huge transaction tables by:

- Transaction_Date

---

## C. Avoided SELECT *

### Optimized Query

```sql
SELECT
    Transaction_ID,
    Customer_ID,
    Transaction_Amount
FROM Transactions;
```

---

## D. Used CTEs

### Query

```sql
WITH TransactionData AS
(
    SELECT
        Transaction_ID,
        Customer_ID,
        Transaction_Amount
    FROM Transactions
)

SELECT *
FROM TransactionData;
```

---

## E. Removed Unnecessary Joins

Reduced:

- Memory usage
- Query execution time

---

## F. Pre-Aggregated Tables

Created summary tables for:

- Daily transactions
- Monthly revenue
- Branch KPIs

### Example

```sql
CREATE TABLE Daily_Transaction_Summary AS
SELECT
    Branch_ID,
    CAST(Transaction_Date AS DATE) AS TransactionDate,
    COUNT(*) AS TotalTransactions,
    SUM(Transaction_Amount) AS TotalAmount
FROM Transactions
GROUP BY
    Branch_ID,
    CAST(Transaction_Date AS DATE);
```

---

# 18. Incremental Load Logic

Instead of full load:

- Loaded only latest records.

### Query

```sql
SELECT *
FROM Transactions
WHERE Transaction_Date >
(
    SELECT MAX(Transaction_Date)
    FROM Fact_Transactions
);
```

---

# 19. Data Modeling

Used:

- Star schema
- Fact tables
- Dimension tables

## Fact Tables

| Table | Purpose |
|---|---|
| Fact_Transactions | Transaction data |
| Fact_Loans | Loan data |
| Fact_ATM | ATM monitoring |

## Dimension Tables

| Table | Purpose |
|---|---|
| Dim_Customer | Customer details |
| Dim_Date | Calendar |
| Dim_Branch | Branch information |
| Dim_Product | Product details |

---

# 20. DAX Measures & KPIs

## A. Total Transactions

```DAX
Total Transactions =
COUNTROWS(Transactions)
```

---

## B. Failed Transaction %

```DAX
Failed Transaction % =
DIVIDE(
    [Failed Transactions],
    [Total Transactions]
)
```

---

## C. Running Total

```DAX
Running Total Revenue =
CALCULATE(
    [Total Revenue],
    FILTER(
        ALL(DateTable),
        DateTable[Date] <= MAX(DateTable[Date])
    )
)
```

---

## D. Rolling Average

```DAX
Rolling 3 Month Avg =
AVERAGEX(
    DATESINPERIOD(
        DateTable[Date],
        MAX(DateTable[Date]),
        -3,
        MONTH
    ),
    [Total Revenue]
)
```

---

## E. Customer Churn

Customers active previously but inactive currently.

---

## F. CASA Growth %

```DAX
CASA Growth % =
DIVIDE(
    [Current CASA]-[Previous CASA],
    [Previous CASA]
)
```

---

## G. NPA Ratio

```DAX
NPA Ratio =
DIVIDE(
    [NPA Loans],
    [Total Loans]
)
```

---

## H. Loan Approval Rate

```DAX
Loan Approval Rate =
DIVIDE(
    [Approved Loans],
    [Total Applications]
)
```

---

## I. ATM Uptime %

```DAX
ATM Uptime % =
DIVIDE(
    SUM(ATM[Uptime_Hours]),
    SUM(ATM[Total_Hours])
)
```

---

# 21. Dashboards Built

## A. Executive Dashboard

Contained:

- Revenue KPIs
- CASA growth
- NPA ratio
- Customer growth
- Branch performance
- Revenue trends

---

## B. Transaction Dashboard

Contained:

- Success/failure trends
- Peak hour analysis
- Anomaly detection
- Transaction heatmaps

---

## C. Customer Analytics Dashboard

Contained:

- Active customers
- Churn analysis
- Product penetration
- Cross-sell opportunities

---

## D. Risk Dashboard

Contained:

- High-risk customers
- NPA trends
- Risk exposure
- Default analysis

---

## E. ATM Dashboard

Contained:

- ATM uptime
- Downtime trends
- Failure monitoring
- Location analysis

---

# 22. Testing Performed

## A. Data Validation Testing

Compared:

- SQL outputs
- Power BI outputs
- Finance reports

---

## B. KPI Validation

Validated:

- DAX calculations
- KPI percentages
- Trend calculations

---

## C. Performance Testing

Checked:

- Dashboard load time
- Query duration
- Refresh performance

---

## D. UAT Testing

Business users validated:

- Filters
- Drill-through
- KPI correctness
- Export functionality

---

# 23. Deployment & Security

Implemented:

- Row-Level Security
- Scheduled refresh
- Workspace deployment
- Power BI apps
- Gateway connectivity

---

# 24. Final Interview Summary

> “In the RBC banking analytics project, I worked as a Senior Power BI Developer handling complete end-to-end reporting lifecycle activities including business requirement gathering, SQL data extraction, validation, cleaning, Power Query transformations, data analysis, data modeling, DAX development, dashboard creation, optimization, testing, and deployment.
>
> I worked extensively on banking analytics areas such as transaction monitoring, CASA analysis, NPA ratio analysis, customer churn, cross-sell opportunities, ATM monitoring, risk analysis, and transaction anomaly detection.
>
> Before analysis, I performed SQL-based data validation activities such as null checks, duplicate validation, referential integrity validation, finance reconciliation, invalid date validation, missing value handling using COALESCE, anomaly detection using statistical methods, and data standardization.

>I performed initial data validation and cleaning in SQL for large-scale filtering, joins, duplicate removal, null handling, and business rule checks. Then I used Power Query for final transformation, datatype corrections, formatting, derived columns, and report-ready shaping before loading into Power BI.
>
> Additional transformations were done in Power Query including data type conversion, merges, appends, pivot/unpivot, conditional columns, and query folding optimization.
>
> On the SQL side, I optimized large-volume banking datasets using indexing, partitioning, query tuning, pre-aggregated summary tables, removing unnecessary joins, subqueries, using CTEs, DATE_TRUNC-based aggregations, and implementing incremental load logic.
>
> In Power BI, I created star schema models, advanced DAX measures like running totals, rolling averages, CASA growth, NPA ratio, churn analysis, and anomaly detection metrics, and built interactive dashboards for executives, operations teams, branch managers, and risk teams.”


“In the PepsiCo supply chain and sales analytics project, I worked as a Senior Power BI Developer handling complete end-to-end reporting lifecycle activities including business requirement gathering, SQL data extraction, validation, cleaning, Power Query transformations, data analysis, data modeling, DAX development, dashboard creation, optimization, testing, and deployment.

I worked extensively on supply chain and sales analytics areas such as sales performance analysis, inventory tracking, demand forecasting, order fulfillment analysis, distributor performance, customer retention, product category analysis, logistics KPI monitoring, stock availability analysis, and sales anomaly detection.

Before analysis, I performed SQL-based data validation activities such as null checks, duplicate validation, referential integrity validation, sales reconciliation, invalid date validation, missing value handling using COALESCE, anomaly detection using statistical methods, and data standardization.

I performed initial data validation and cleaning in SQL for large-scale filtering, joins, duplicate removal, null handling, and business rule checks. Then I used Power Query for final transformation, datatype corrections, formatting, derived columns, and report-ready shaping before loading into Power BI.

Additional transformations were done in Power Query including data type conversion, merges, appends, pivot/unpivot, conditional columns, and query folding optimization.

On the SQL side, I optimized large-volume sales and supply chain datasets using indexing, partitioning, query tuning, pre-aggregated summary tables, removing unnecessary joins, subqueries, using CTEs, DATE_TRUNC-based aggregations, and implementing incremental load logic.

In Power BI, I created star schema models, advanced DAX measures like running totals, rolling averages, sales growth analysis, inventory turnover ratio, customer retention analysis, demand variance tracking, and anomaly detection metrics, and built interactive dashboards for executives, sales teams, supply chain managers, distributors, and operations teams.”