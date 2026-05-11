# SECTION 1- Power Query
## 1. How Do You Optimize Power BI Performance?

### Techniques
**Data Model Optimization**
* Use star schema
* Remove unused columns
* Reduce cardinality

**Optimize DAX**
* Prefer measures instead of calculated columns
* Use variables in DAX

**Report Optimization**
* Reduce visuals
* Avoid heavy slicers
* Disable unnecessary interactions

**Refresh Optimization**
* Incremental refresh
* Aggregations
* Query folding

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
    SUM(Sales[SalesAmount]),
    ALLEXCEPT(Sales, Sales[Category])
)
```

## REMOVEFILTERS()
Modern alternative to `ALL`.

---


---

# SECTION 2- SQL