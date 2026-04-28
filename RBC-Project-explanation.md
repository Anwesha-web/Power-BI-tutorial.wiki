# Royal Bank of Canada (RBC) Client Project Experience – Data Analyst Interview Explanation

## Project Overview

I was working for the **Royal Bank of Canada (RBC)** client in the **Banking Operations / Business Intelligence / Reporting Analytics** domain.

The project focused on transforming raw operational and financial data into actionable insights for management, compliance teams, operations leaders, and senior stakeholders.

The main objective was to:

- Improve reporting accuracy  
- Automate manual MIS processes  
- Track KPIs  
- Identify operational risks  
- Monitor service levels  
- Support business decisions using data  

RBC being a large banking client, data came from multiple systems such as:

- Core banking transaction systems  
- Customer onboarding systems  
- Loan / mortgage systems  
- Credit card systems  
- CRM tools  
- Excel trackers  
- CSV flat files  
- SQL databases  
- Shared business reports  

My role was to collect, clean, validate, analyze, and visualize this data using **Excel, SQL, Power BI, and basic Python automation where required**.

---

# My Key Responsibilities

# Daily Activities

## 1. Daily MIS / Operations Reporting

Every morning, I prepared daily performance reports for operations managers.

### Examples:

- Number of customer requests processed  
- Pending cases backlog  
- SLA breached requests  
- TAT (Turnaround Time) performance  
- New accounts opened  
- Loan applications processed  
- Rejected transactions count  
- Region-wise service volumes  

### SQL Query Example

```sql
SELECT process_date,
       region,
       COUNT(*) AS total_cases,
       SUM(CASE WHEN status = 'Completed' THEN 1 ELSE 0 END) AS completed_cases,
       SUM(CASE WHEN sla_flag = 'Breached' THEN 1 ELSE 0 END) AS breached_cases
FROM operations_data
WHERE process_date = CURRENT_DATE
GROUP BY process_date, region;
```

### Excel Usage

Used formulas such as:

```excel
=SUMIFS()
=COUNTIFS()
=XLOOKUP()
=IFERROR()
=TEXT()
=TODAY()
```

### Example:

```excel
=COUNTIFS(Status,"Pending")
=SUMIFS(Amount,Region,"Ontario")
=XLOOKUP(A2,Employee_ID,Manager_Name)
```

---

## 2. Data Validation Checks

Before sending reports, I validated data accuracy.

### Checks Included:

- Duplicate records  
- Missing customer IDs  
- Negative amounts  
- Wrong dates  
- Null statuses  
- Reconciliation with previous day totals  

### Excel Example

```excel
=COUNTIF(A:A,A2)>1
```

(Detect duplicates)

```excel
=ISBLANK(B2)
```

---

## 3. Stakeholder Ad-hoc Requests

Managers often asked:

- Why backlog increased?  
- Which branch has highest pending cases?  
- Why SLA dropped this week?  
- Which team underperformed?  

I used quick Pivot reports / SQL extracts to answer these.

---

# Weekly Activities

## 1. Weekly Performance Dashboard

Prepared weekly management dashboard showing:

- Process volumes trend  
- SLA achievement %  
- Error rates  
- Top branches by requests  
- Lowest performing teams  
- Average TAT  
- Productivity per analyst  

### Power BI Usage

Built dashboards with:

- KPI Cards  
- Bar charts  
- Line charts  
- Slicers  
- Drill-down by branch / region  

### DAX Measures Example

```DAX
Total Requests = COUNTROWS(Table)
Completed % = DIVIDE([Completed Requests],[Total Requests])
Avg TAT = AVERAGE(Table[TAT_Hours])
```

---

## 2. Weekly Trend Analysis

Compared week-on-week performance.

```sql
SELECT week_no,
       COUNT(*) AS total_cases
FROM operations_data
GROUP BY week_no
ORDER BY week_no;
```

Then created charts in Excel / Power BI.

---

## 3. Root Cause Analysis

If SLA reduced or errors increased, I investigated:

- Staff shortage  
- System outage  
- High request volumes  
- Incorrect routing  
- Manual dependency  

Then shared findings with management.

---

# Monthly Activities

## 1. Executive MIS Pack

Created monthly reports for senior leadership.

### Included:

- Total processed volume  
- SLA achieved %  
- Operational efficiency  
- Error reduction %  
- Month vs previous month comparison  
- Cost saving from automation  
- Branch performance ranking  

---

## 2. Reconciliation Reports

Matched monthly transaction totals between systems.

```sql
SELECT SUM(source_amount),
       SUM(target_amount)
FROM reconciliation_table;
```

### Variance in Excel

```excel
=Source-Target
```

---

## 3. Forecasting & Capacity Planning

Used historical trends to estimate next month workload.

### Examples:

- Expected onboarding requests  
- Required staff capacity  
- Seasonal transaction spikes  

Used Excel Forecast Sheet / Trendline.

---

# Tools Used and How I Used Them

# 1. Excel

## Used For:

- Final MIS reports  
- Dashboards  
- Pivot tables  
- Data cleaning  
- Reconciliation  
- Quick analysis  

## Important Functions Used

```excel
XLOOKUP()
INDEX MATCH
SUMIFS()
COUNTIFS()
IF()
IFERROR()
TEXT()
LEFT()
RIGHT()
MID()
UNIQUE()
FILTER()
SORT()
```

### Example:

```excel
=SUMIFS(Amount,Region,"Toronto",Status,"Completed")
```

---

# 2. SQL

## Used For:

- Extracting large data  
- Joins between systems  
- KPI calculations  
- Trend reports  
- Backlog analysis  

### Example Join

```sql
SELECT a.customer_id,
       b.branch_name
FROM customers a
LEFT JOIN branches b
ON a.branch_id = b.branch_id;
```

---

# 3. Power BI

## Used For:

- Management dashboards  
- Interactive reporting  
- Weekly trend packs  
- Drill-through branch performance  

---

# 4. Python (If Asked)

Used basic Python / Pandas for repetitive tasks:

- Merge files  
- Clean CSVs  
- Remove duplicates  
- Monthly automation  

```python
df.drop_duplicates()
df.fillna(0)
```

---

# Automation Improvements I Delivered

Earlier many reports were manual.

I improved the process by:

- Using Power Query Refresh  
- Dynamic Excel templates  
- Scheduled SQL extracts  
- Auto-refresh dashboards  
- Formula-driven MIS packs  

### Result:

- Report preparation time reduced from 3 hours to 30 minutes  
- Manual errors reduced significantly  
- Faster management decisions  

---

# Banking Domain KPIs I Worked On

- SLA %  
- TAT  
- Backlog  
- Case volumes  
- Approval rate  
- Rejection rate  
- Customer turnaround time  
- Productivity per analyst  
- Branch performance  
- Error rate  

---

# Real Scenario Example

One month backlog increased by **18%**.

I analyzed using SQL and found two branches had unusually high loan application volume while staffing remained the same.

I recommended temporary workload redistribution.

### Result:

Next month backlog reduced by **11%**.

---

# Client Communication

I worked closely with RBC stakeholders through regular calls and email communication.

I gathered reporting requirements, clarified KPI definitions, shared dashboards, and supported ad-hoc analysis requests.

---

# Strong Closing Line

My role was not just preparing reports, but converting banking operational data into meaningful business insights, automation, and performance improvements for RBC leadership teams.

Real work experience 
https://chatgpt.com/share/69f0d389-41b0-8322-8e8a-b12ec679da91