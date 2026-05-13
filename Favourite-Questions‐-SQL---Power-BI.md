# SECTION 1- Power BI
## 1. How Do You Optimize Power BI Performance?

### Techniques
**Data Model Optimization**
* Use star schema
* Remove unused columns
* Reduce cardinality

**Optimize DAX**
* Prefer measures instead of calculated columns
* Use variables in DAX
* Avoid heavy filters

**Report Optimization**
* Reduce visuals
* Avoid heavy slicers
* Disable unnecessary interactions

**Power Query Optimization**

I ensure:

* Query folding is working
* Heavy transformations happen in SQL instead of Power Query
* Remove unnecessary merge operations

**Aggregation Strategy**

For huge datasets:

* Incremental refresh
* Aggregation tables
* Composite models

**DirectQuery Optimization**

* If DirectQuery is used:

* Optimize source indexes
* Reduce visuals per page
* Avoid complex DAX
* Use aggregations

## 2. What is Power BI Architecture?

### Answer
Power BI architecture consists of multiple components working together for data ingestion, transformation, modeling, visualization, sharing, and governance.

## Main Components

### 1. Power BI Desktop
Used for:
- Data import
- Power Query transformations
- Data modeling
- DAX calculations
- Report development

### 2. Power BI Service (Cloud)
Used for:
- Publishing reports
- Dashboard sharing
- Scheduling refresh
- Security management
- Workspace collaboration

### 3. Power BI Gateway
Connects on-premise data sources to Power BI Service.

Types:
- Personal Gateway
- Enterprise Gateway

### 4. Data Sources
Examples:
- SQL Server
- Oracle
- Snowflake
- Excel
- SAP
- APIs
- Azure

### 5. Power Query Engine
ETL layer.

Performs:
- Cleansing
- Merge
- Append
- Filtering
- Transformation

### 6. VertiPaq Engine
- In-memory compression engine
- Stores imported data efficiently
- Enables fast query performance

### 7. DAX Engine
Handles calculations and business logic.

---

## 3. Difference Between SUM and SUMX

| SUM | SUMX |
|---|---|
| Aggregates single column | Iterates row by row |
| Faster | Flexible but slower |

## SUM Example
```DAX
SUM(Sales[Amount])
```

## SUMX Example
```DAX
SUMX(
    Sales,
    Sales[Qty] * Sales[Price]
)
```

---

## 4. Explain ALL(), ALLEXCEPT(), and REMOVEFILTERS()

## ALL()
Removes filters.

```DAX
Total Sales All =
CALCULATE(
    SUM(Sales[Amount]),
    ALL(Sales)
)
```

## ALLEXCEPT()
Removes all filters except specified columns.
```DAX
Category Total Sales =
CALCULATE(
    SUM(Sales[Amount]),
    ALLEXCEPT(Sales, Sales[Category])
)
```

## REMOVEFILTERS()
Modern alternative to `ALL`.

---

## 5. Explain Time Intelligence Functions

### PARALLELPERIOD
```DAX
Previous Month Sales =
CALCULATE(
    SUM(Sales[Amount]),
    PARALLELPERIOD(Calendar[Date], -1, MONTH)
)
```

> What It Does

> If current filter context is:

> 10 Jan 2025 → 20 Jan 2025

> PARALLELPERIOD returns:

> 1 Dec 2024 → 31 Dec 2024

> 👉 It returns the full previous month, not exact shifted dates.

### SAMEPERIODLASTYEAR
```DAX
Sales LY =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(Date[Date])
)
```

> What It Does

> If current selection is:

> 10 Jan 2025 → 20 Jan 2025

> It returns:

> 10 Jan 2024 → 20 Jan 2024

> 👉 Exact same date range last year.

### DATEADD
Shifts dates dynamically.
```DAX
Previous Month Sales =
CALCULATE(
    SUM(Sales[Amount]),
    DATEADD(Calendar[Date], -1, MONTH)
)
```

> What It Does

> If current filter context is:

> 10 Jan 2025 → 20 Jan 2025

> Then DATEADD shifts it exactly:

> 10 Dec 2024 → 20 Dec 2024* 

### Visual Comparison Including PARALLELPERIOD(-1, YEAR)

Suppose current selection is:

15 March 2025 → 20 March 2025
DATEADD(Calendar[Date], -1, MONTH)

Returns:

15 Feb 2025 → 20 Feb 2025

✅ Exact shifted dates preserved

PARALLELPERIOD(Calendar[Date], -1, MONTH)

Returns:

1 Feb 2025 → 28 Feb 2025

✅ Entire previous month

SAMEPERIODLASTYEAR(Calendar[Date])

Returns:

15 March 2024 → 20 March 2024

✅ Exact same dates last year

PARALLELPERIOD(Calendar[Date], -1, YEAR)

Returns:

1 Jan 2024 → 31 Dec 2024

✅ Entire previous year

Important Interview Insight

Even if only a few days are selected:

15 March 2025 → 20 March 2025

PARALLELPERIOD(-1, YEAR) does NOT return:

15 March 2024 → 20 March 2024

Instead it expands to the full year:

1 Jan 2024 → 31 Dec 2024

because PARALLELPERIOD works on complete period boundaries.

### TOTALYTD
Year-to-date calculation.
```DAX
YTD Sales =
TOTALYTD(
    SUM(Sales[SalesAmount]),
    Sales[Date]
)
```

### DATESMTD
```DAX
MTD Sales =
CALCULATE(
    SUM(Sales[SalesAmount]),
    DATESMTD(Sales[Date])
)
```

### DATESQTD
```DAX
QTD Sales =
CALCULATE(
    SUM(Sales[SalesAmount]),
    DATESQTD(Sales[Date])
)
```

---

## 6. What is Context Transition?

## Answer
When `CALCULATE` converts row context into filter context.

## Example
```DAX
CALCULATE(SUM(Sales[Amount]))
```

Inside iterators/context rows.

---

## 7. What is Incremental Refresh?

## Answer
Incremental refresh refreshes only new/changed data instead of full dataset.

## Benefits
- Faster refresh
- Reduced resource usage
- Large dataset optimization

## Requirements
- RangeStart parameter
- RangeEnd parameter
- Date filtering


---

## 8. What Are Common DAX Optimization Techniques?

## Techniques
- Use variables
- Use Measures
- Avoid FILTER inside CALCULATE unnecessarily
- Reduce iterators
- Use SUM instead of SUMX when possible
- Minimize calculated columns

---

## 9. How Do You Troubleshoot Slow Reports?

## Process
- Performance Analyzer
- Check visuals
- Analyze DAX queries
- Optimize relationships
- Reduce cardinality
- Check DirectQuery bottlenecks
- Aggregation review
- Slow source queries

---

## 10. What is Query Folding?

### Answer
Power BI sends your transformation steps back to the original data source (SQL Server, Oracle, Snowflake, etc.) instead of doing the work inside Power BI itself.

So instead of:

```
Database → Full Data → Power BI does filtering/sorting
```

It becomes:

```
Database does filtering/sorting → Only required data comes to Power BI
```


### Example
```SQL
SELECT * FROM Sales WHERE Region='West'
```

Filtering happens in SQL itself.

## Benefits
- Faster refresh
- Lower memory usage

---

## 11. What Breaks Query Folding?

- Adding index columns
- Certain custom functions
- Complex transformations
- Merging incompatible sources

---

## 12. What is Aggregation in Power BI?

### Answer
Aggregation tables store summarized data.

### Example
Instead of querying 500M rows:
Use monthly summarized table.

### Benefits
- Faster queries
- Better performance

## 13. Difference Between Dashboard and Report

| Dashboard | Report |
|---|---|
| Single page | Multi-page |
| Created in Service | Created in Desktop |
| High-level summary | Detailed analysis |

---

## 14. What Are Workspaces?

## Answer
Collaboration environments for:
- Reports
- Dashboards
- Datasets
- Dataflows

---

## 15. What is a Dataflow?

## Answer
Reusable ETL layer in Power BI Service.

Built using Power Query online.

## Benefits
- Centralized transformations
- Reusability
- Reduced duplication

---

## 16. What is DAX Studio?

## Answer
External tool used for:
- Query analysis
- Performance tuning
- Server timings
- VertiPaq analysis

---

## 17. How Do You Handle Stakeholder Requirements?

## Answer Structure
- Requirement gathering
- KPI discussion
- Mockup/wireframe
- Agile sprint delivery
- UAT validation
- Performance tuning
- Documentation

---
## 18. Explain End-to-End Power BI Development Lifecycle

## Steps
- Requirement gathering
- Source analysis
- ETL using Power Query
- Data modeling
- DAX calculations
- Visualization
- Performance optimization
- Security implementation
- Testing/UAT
- Deployment
- Monitoring & maintenance

---

## 19. What Are the Most Important External Tools?

## Important Tools
- DAX Studio
- Tabular Editor
- ALM Toolkit
- VertiPaq Analyzer
- SQL Profiler

---

## 20. Explain Dynamic Measures

## Example
```DAX
Selected Metric =
SWITCH(
    SELECTEDVALUE(Metric[Name]),
    "Sales", [Sales],
    "Profit", [Profit]
)
```

---

## 21. What is a Semantic Model?

## Answer
Centralized reusable business data model.

Contains:
- Tables
- Relationships
- Measures
- Security

---




# SECTION 2- SQL

### When to use PARTITION BY with RANK
Use PARTITION BY When:

You hear phrases like:

within each
per customer
per branch
per region
inside every department
group-wise ranking
Do NOT Use PARTITION BY When:

You want:

overall top customers
overall highest sales
global ranking
company-wide comparison