# Senior Power BI Developer Interview Questions & Answers

---

# 1. What is Power BI Architecture?

## Answer
Power BI architecture consists of:
- Power BI Desktop
- Power BI Service
- Power BI Gateway
- Data Sources
- Power Query Engine
- VertiPaq Engine
- DAX Engine

### Power BI Desktop
Used for:
- Data import
- Data transformation
- Data modeling
- DAX creation
- Report development

### Power BI Service
Used for:
- Publishing reports
- Sharing dashboards
- Scheduling refresh
- Security management

### Gateway
Connects on-premise data sources with Power BI Service.

---

# 2. Difference Between Import Mode and DirectQuery

| Import | DirectQuery |
|---|---|
| Data stored in Power BI | Data remains in source |
| Faster | Slower |
| Requires refresh | Real-time |
| Full DAX support | Limited DAX |

---

# 3. What is Live Connection?

## Answer
Live Connection connects Power BI directly to:
- SSAS
- Azure Analysis Services
- Existing semantic models

No data is imported into Power BI.

---

# 4. What is Star Schema?

## Answer
Star schema is a dimensional modeling approach.

### Components
- Fact table
- Dimension tables

### Benefits
- Better performance
- Simpler relationships
- Easier DAX calculations

---

# 5. Difference Between Fact Table and Dimension Table

| Fact Table | Dimension Table |
|---|---|
| Stores numeric values | Stores descriptive attributes |
| Large table | Smaller table |
| Transactional data | Reference data |

---

# 6. Difference Between Calculated Column and Measure

| Calculated Column | Measure |
|---|---|
| Stored physically | Calculated dynamically |
| Uses row context | Uses filter context |
| Increases model size | Lightweight |

### Calculated Column
```DAX
Profit = Sales[Sales] - Sales[Cost]
```

### Measure
```DAX
Total Sales = SUM(Sales[Sales])
```

---

# 7. Explain Row Context

## Answer
Row context evaluates calculations row by row.

Example:
```DAX
Profit = Sales[Sales] - Sales[Cost]
```

---

# 8. Explain Filter Context

## Answer
Filter context is created by:
- Filters
- Slicers
- Visuals
- CALCULATE()

---

# 9. What Does CALCULATE() Do?

## Answer
`CALCULATE()` modifies filter context.

Example:
```DAX
West Sales =
CALCULATE(
    SUM(Sales[Amount]),
    Sales[Region] = "West"
)
```

---

# 10. Difference Between SUM and SUMX

| SUM | SUMX |
|---|---|
| Aggregates column | Iterates row by row |
| Faster | Flexible |

### SUM
```DAX
SUM(Sales[Amount])
```

### SUMX
```DAX
SUMX(
    Sales,
    Sales[Qty] * Sales[Price]
)
```

---

# 11. Explain ALL() Function

## Answer
ALL removes filters.

Example:
```DAX
Total Sales =
CALCULATE(
    SUM(Sales[Amount]),
    ALL(Sales)
)
```

---

# 12. Difference Between ALL and ALLEXCEPT

| ALL | ALLEXCEPT |
|---|---|
| Removes all filters | Keeps specified filters |

---

# 13. What is REMOVEFILTERS()?

## Answer
Modern alternative to ALL().

---

# 14. Difference Between RELATED and LOOKUPVALUE

| RELATED | LOOKUPVALUE |
|---|---|
| Requires relationship | No relationship needed |
| Faster | Slower |

---

# 15. Explain SAMEPERIODLASTYEAR

```DAX
Sales LY =
CALCULATE(
    [Sales],
    SAMEPERIODLASTYEAR(Date[Date])
)
```

Used for year-over-year analysis.

---

# 16. Explain DATEADD()

## Answer
Shifts dates dynamically.

---

# 17. Explain TOTALYTD()

## Answer
Calculates Year-To-Date values.

---

# 18. What is Context Transition?

## Answer
When CALCULATE converts row context into filter context.

---

# 19. What is Query Folding?

## Answer
Power Query pushes transformations to source database.

Benefits:
- Faster refresh
- Better performance

---

# 20. What Breaks Query Folding?

- Index columns
- Complex transformations
- Custom functions
- Certain merges

---

# 21. What is Incremental Refresh?

## Answer
Refreshes only new/changed data.

Benefits:
- Faster refresh
- Reduced resource usage

---

# 22. Explain Composite Models

## Answer
Combines:
- Import mode
- DirectQuery

in same dataset.

---

# 23. What is Aggregation?

## Answer
Uses summarized tables for faster queries.

---

# 24. What is Cardinality?

## Answer
Number of unique values in a column.

High cardinality impacts performance.

---

# 25. What is Bidirectional Filtering?

## Answer
Filters flow both directions.

Can create:
- Ambiguous relationships
- Performance issues

---

# 26. Difference Between USERELATIONSHIP and CROSSFILTER

| USERELATIONSHIP | CROSSFILTER |
|---|---|
| Activates inactive relationship | Changes filter direction |

---

# 27. Explain Row-Level Security (RLS)

## Answer
Restricts data access by user.

Example:
```DAX
[Email] = USERPRINCIPALNAME()
```

---

# 28. What is Dynamic RLS?

## Answer
RLS based on logged-in user dynamically.

---

# 29. Difference Between Dashboard and Report

| Dashboard | Report |
|---|---|
| Single page | Multi-page |
| Service | Desktop |
| Summary view | Detailed analysis |

---

# 30. What is Drillthrough?

## Answer
Navigate from summary to detailed page.

---

# 31. Difference Between Drill Down and Drill Through

| Drill Down | Drill Through |
|---|---|
| Hierarchy navigation | Separate detail page |

---

# 32. What are Bookmarks?

## Answer
Used for:
- Navigation
- Storytelling
- Show/hide visuals

---

# 33. What are Tooltips?

## Answer
Provide additional information on hover.

---

# 34. What is a Dataflow?

## Answer
Reusable ETL process in Power BI Service.

---

# 35. What are Workspaces?

## Answer
Collaboration areas for:
- Reports
- Dashboards
- Datasets

---

# 36. What is Data Gateway?

## Answer
Secure bridge between:
- On-premise data
- Power BI Service

---

# 37. Difference Between Pro and Premium

| Pro | Premium |
|---|---|
| Shared capacity | Dedicated capacity |
| Smaller datasets | Large datasets |

---

# 38. Explain Deployment Pipelines

## Stages
- Development
- Test
- Production

---

# 39. How Do You Optimize Power BI Performance?

## Techniques
- Star schema
- Reduce visuals
- Optimize DAX
- Remove unused columns
- Use aggregations
- Incremental refresh

---

# 40. What is VertiPaq Engine?

## Answer
In-memory compression engine.

---

# 41. What is VertiPaq Compression?

## Answer
Compresses imported data efficiently.

---

# 42. What is DAX Studio?

## Answer
Performance optimization tool.

Used for:
- Query analysis
- Server timings
- VertiPaq analysis

---

# 43. What is Tabular Editor?

## Answer
External tool for:
- Bulk measure creation
- Calculation groups
- Model scripting

---

# 44. What are Calculation Groups?

## Answer
Reduce repetitive measures.

---

# 45. What are Dynamic Measures?

Example:
```DAX
Selected Metric =
SWITCH(
    SELECTEDVALUE(Metric[Name]),
    "Sales", [Sales],
    "Profit", [Profit]
)
```

---

# 46. What is a Semantic Model?

## Answer
Centralized reusable business model.

Contains:
- Tables
- Measures
- Relationships
- Security

---

# 47. Explain Many-to-Many Relationships

## Answer
Occurs when both tables contain duplicate values.

Best Practice:
Use bridge tables.

---

# 48. What is a Bridge Table?

## Answer
Resolves many-to-many relationships.

---

# 49. What are KPIs?

## Answer
Key Performance Indicators used to measure business performance.

---

# 50. KPI Design Best Practices

- Minimal visuals
- Consistent colors
- Business-focused metrics
- Proper hierarchy

---

# 51. What is Real-Time Dashboarding?

## Methods
- Streaming datasets
- Push datasets
- DirectQuery

---

# 52. Common Power BI Performance Issues

- Too many visuals
- Complex DAX
- High cardinality
- Bidirectional filters

---

# 53. How Do You Troubleshoot Slow Reports?

## Steps
1. Performance Analyzer
2. DAX Studio
3. Optimize visuals
4. Reduce cardinality
5. Improve relationships

---

# 54. Explain End-to-End Power BI Lifecycle

1. Requirement gathering
2. Source analysis
3. Data transformation
4. Modeling
5. DAX development
6. Visualization
7. Security
8. Testing
9. Deployment
10. Maintenance

---

# 55. Explain Stakeholder Management

## Process
- Requirement gathering
- KPI discussion
- Wireframing
- UAT validation
- Feedback incorporation

---

# 56. Explain a Challenging Project

## Sample Answer
“I worked on a Power BI solution handling 150M+ records from SQL Server and SAP sources. We implemented star schema modeling, incremental refresh, query folding, aggregation tables, and optimized DAX measures, reducing report load time from 40 seconds to under 8 seconds.”

---

# 57. Explain Power BI Security Best Practices

- Implement RLS
- Workspace roles
- Least privilege access
- Secure gateways
- Sensitivity labels

---

# 58. Important External Tools in Power BI

- DAX Studio
- Tabular Editor
- ALM Toolkit
- SQL Profiler
- VertiPaq Analyzer

---

# 59. Why Should We Hire You?

## Sample Answer
“I have strong experience in enterprise Power BI development involving advanced DAX, large-scale datasets, performance optimization, incremental refresh, star schema modeling, security implementation, and stakeholder-facing dashboard delivery.”

---

# 60. What Makes a Good Power BI Dashboard?

## Best Practices
- Business-focused KPIs
- Minimal clutter
- Fast performance
- Interactive filtering
- Mobile-friendly design
- Consistent formatting
- Proper navigation