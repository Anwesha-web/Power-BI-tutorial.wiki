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

- SQL Server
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

# 5. Data Sources Used

We used multiple data sources:

| Data Source | Example Tables / Files Used | Purpose |
|---|---|---|
| SQL Server | Transactions, Accounts, Loans, ATM_Status, Branch_Master | Core transactional banking data |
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
| SQL Server | Transactional data |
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
    OR Transaction_Date IS NULL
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
FROM Customers
```

### Purpose

Used for:

- Replacing NULL values
- Preventing blank dashboard fields
- Standardizing reporting output
- Improving data quality

---

## C. Replacing Missing Numeric Values

### Example Query

```sql
SELECT
    Transaction_ID,
    COALESCE(Transaction_Amount,0) AS TransactionAmount
FROM Transactions
```

### Purpose

Used to avoid NULL values affecting:

- Revenue calculations
- KPI metrics
- Aggregations
- Dashboard visuals

---

## D. Duplicate Validation

### Query

```sql
SELECT
    Transaction_ID,
    COUNT(*) AS DuplicateCount
FROM Transactions
GROUP BY Transaction_ID
HAVING COUNT(*) > 1
```

---

## E. Referential Integrity Validation

### Query

```sql
SELECT *
FROM Transactions T
LEFT JOIN Customers C
ON T.Customer_ID = C.Customer_ID
WHERE C.Customer_ID IS NULL
```

---

## F. Invalid Date Validation

### Query

```sql
SELECT *
FROM Transactions
WHERE Transaction_Date > GETDATE()
```

---

## G. Negative Amount Validation

### Query

```sql
SELECT *
FROM Transactions
WHERE Transaction_Amount < 0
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
WITH DuplicateCTE AS
(
    SELECT *,
           ROW_NUMBER() OVER
           (
               PARTITION BY Transaction_ID
               ORDER BY Load_Date DESC
           ) AS RN
    FROM Transactions
)

DELETE
FROM DuplicateCTE
WHERE RN > 1
```

---

## B. Standardizing Text Values

### Problem

Values existed as:

- success
- Success
- SUCCESS

### Query

```sql
UPDATE Transactions
SET Transaction_Status = UPPER(Transaction_Status)
```

---

## C. Trimming Extra Spaces

### Query

```sql
UPDATE Customers
SET Customer_Name = LTRIM(RTRIM(Customer_Name))
```

---

## D. Date Conversion

### Query

```sql
SELECT
    CAST(Transaction_Date AS DATE)
FROM Transactions
```

---

## E. DATE_TRUNC for Date Extraction

`DATE_TRUNC()` is commonly used in PostgreSQL, Snowflake, Databricks, and modern SQL platforms to extract or truncate date parts.

### Example Query

```sql
SELECT
    DATE_TRUNC('day', Transaction_Date) AS TransactionDay,
    COUNT(*) AS TotalTransactions,
    SUM(Transaction_Amount) AS TotalAmount
FROM Transactions
GROUP BY DATE_TRUNC('day', Transaction_Date)
```

### Business Use

Used for:

- Daily trend analysis
- Monthly reporting
- Time-series analysis
- Dashboard aggregations
- Financial reporting

---

## F. Monthly Aggregation Using DATE_TRUNC

### Example Query

```sql
SELECT
    DATE_TRUNC('month', Transaction_Date) AS TransactionMonth,
    SUM(Transaction_Amount) AS MonthlyRevenue
FROM Transactions
GROUP BY DATE_TRUNC('month', Transaction_Date)
ORDER BY TransactionMonth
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
    DATE_TRUNC('month', Transaction_Date)
```

### Business Use

Used to analyze:

- Monthly branch performance
- Revenue trends
- Seasonal transaction patterns
- Operational KPIs

---

## H. Replacing Null Values

### Query

```sql
UPDATE Customers
SET Email='UNKNOWN'
WHERE Email IS NULL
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

Transformations were pushed back to SQL source instead of Power BI processing locally.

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
GROUP BY Branch_ID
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
WHERE Transaction_Date >= DATEADD(DAY,-90,GETDATE())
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
GROUP BY Customer_ID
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
WHERE Transaction_Date >= DATEADD(MONTH,-6,GETDATE())

EXCEPT

SELECT DISTINCT Customer_ID
FROM Transactions
WHERE Transaction_Date >= DATEADD(MONTH,-3,GETDATE())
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
    WHERE Transaction_Date >= DATEADD(MONTH,-6,GETDATE())
) T1

INNER JOIN

(
    SELECT DISTINCT Customer_ID
    FROM Transactions
    WHERE Transaction_Date >= DATEADD(MONTH,-3,GETDATE())
) T2

ON T1.Customer_ID = T2.Customer_ID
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
GROUP BY Branch_ID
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
FROM Loans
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
GROUP BY Customer_ID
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
WHERE Credit_Score < 600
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

## K. Handling / Replacing Anomalies

### Method 1 — Capping Extreme Values

#### Example Query

```sql
SELECT
    Transaction_ID,
    CASE
        WHEN amount > (
            SELECT AVG(amount) + 3 * STDDEV(amount)
            FROM transactions
        )
        THEN (
            SELECT AVG(amount) + 3 * STDDEV(amount)
            FROM transactions
        )

        WHEN amount < (
            SELECT AVG(amount) - 3 * STDDEV(amount)
            FROM transactions
        )
        THEN (
            SELECT AVG(amount) - 3 * STDDEV(amount)
            FROM transactions
        )

        ELSE amount
    END AS Cleaned_Amount
FROM transactions
```

### Purpose

Used to:

- Reduce impact of outliers
- Stabilize reporting
- Improve ML/data analysis quality
- Prevent skewed KPIs

---

### Method 2 — Removing Anomalies

#### Example Query

```sql
SELECT *
FROM transactions
WHERE amount BETWEEN
(
    SELECT AVG(amount) - 3 * STDDEV(amount)
    FROM transactions
)
AND
(
    SELECT AVG(amount) + 3 * STDDEV(amount)
    FROM transactions
)
```

### Business Use

Used when:

- Building clean analytical datasets
- Creating financial reports
- Performing trend analysis
- Training predictive models

---

### Method 3 — Flagging Anomalies Instead of Removing

#### Example Query

```sql
SELECT
    Transaction_ID,
    amount,
    CASE
        WHEN amount > (
            SELECT AVG(amount) + 3 * STDDEV(amount)
            FROM transactions
        )
        OR amount < (
            SELECT AVG(amount) - 3 * STDDEV(amount)
            FROM transactions
        )
        THEN 'ANOMALY'

        ELSE 'NORMAL'
    END AS TransactionFlag
FROM transactions
```

### Business Use

Used for:

- Fraud monitoring
- Compliance reporting
- Risk analysis
- Suspicious activity detection
- Audit reporting