# 🚀 Power BI Phase 4 — Lesson 2
# Previous Month / Previous Year / Growth %

---

# 📘 Why This Lesson Matters

Businesses rarely want only current sales.

They ask:

```text
How much vs last month?
How much vs last year?
Growth or decline %?
```

These comparisons are used in every dashboard.

---

# 🎯 What We Learn

✅ Previous Month Sales  
✅ Previous Year Sales  
✅ Month-over-Month Growth %  
✅ Year-over-Year Growth %  
✅ How to build KPI comparison cards

---

# 📌 Before Starting

You should already have:

```text
Dates2 table
Marked as Date Table
Relationship with Sales
Total Sales measure
```

---

# 🔹 Part 1: Previous Month Sales

## Meaning

If current month = March

```text
Return February sales
```

---

## Create Measure

1. Modeling → New Measure

```DAX
Previous Month Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(Dates2[Date])
)
```

---

# 📊 Example

| Month | Sales |
|------|------|
| Feb | 3000 |
| Mar | 3600 |

For March:

```text
Previous Month Sales = 3000
```

---

# 🔹 Part 2: Previous Year Sales

## Meaning

If selected year = 2026

```text
Return 2025 sales
```

---

## Create Measure

```DAX
Previous Year Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSYEAR(Dates2[Date])
)
```

---

# 📊 Example

| Year | Sales |
|-----|------|
| 2025 | 40000 |
| 2026 | 46000 |

For 2026:

```text
Previous Year Sales = 40000
```

---

# 🔹 Part 3: Month-over-Month Growth %

## Meaning

Compare current month vs previous month.

---

## Formula

```DAX
MoM Growth % =
VAR CurrentSales = [Total Sales]
VAR LastMonth = [Previous Month Sales]
RETURN
DIVIDE(CurrentSales - LastMonth, LastMonth)
```

---

# 📊 Example

Current:

```text
3600
```

Previous:

```text
3000
```

Growth:

```text
(3600 - 3000) / 3000 = 20%
```

---

# 📘 How MoM Growth % Gets Current Month Sales

---

# 🔹 Short Answer

In this formula:

```DAX
MoM Growth % =
VAR CurrentSales = [Total Sales]
VAR LastMonth = [Previous Month Sales]
RETURN
DIVIDE(CurrentSales - LastMonth, LastMonth)
```

```DAX
CurrentSales = [Total Sales]
```

means:

```text
Current month sales depends on current filter context
```

---

# 🎯 What Does That Mean?

Measure:

```DAX
Total Sales = SUM(Sales[Sales])
```

This always calculates sales for whatever month the visual is currently on.

---

# 📊 Example Table Visual

| Month | Total Sales |
|------|------------|
| Jan | 2000 |
| Feb | 3000 |
| Mar | 3600 |

When Power BI calculates March row:

```text
Current row filter = March
```

So:

```DAX
CurrentSales = [Total Sales] = 3600
```

For February row:

```DAX
CurrentSales = 3000
```

---

# 🔹 Why No Separate Current Month Formula Needed?

Because:

```text
[Total Sales]
```

already changes automatically by month in charts/tables.

That is the power of measures.

---

# 🔹 If You Want Explicit Current Month Formula

You can also create:

```DAX
Current Month Sales =
CALCULATE(
    [Total Sales],
    DATESMTD(Dates2[Date])
)
```

But for MoM in monthly chart/table, usually not needed.

---

# 🔹 Full MoM Example

| Month | Total Sales | Previous Month | Growth % |
|------|------------|---------------|---------|
| Jan | 2000 | Blank | Blank |
| Feb | 3000 | 2000 | 50% |
| Mar | 3600 | 3000 | 20% |

For March:

```text
CurrentSales = 3600
LastMonth = 3000
Growth = 20%
```

---

# 📌 Golden Rule

```text
Current month sales is usually just [Total Sales]
because current month is provided by visual/filter context.
```

---

# 🎯 If still confusing:

Think:

```text
Each row month tells Power BI:
calculate Total Sales only for me
```
---

# 📘 If Current Month = January, What Happens to Previous Month Sales?

---

# 🔹 Short Answer

If your table visual row is:

```text
January
```

Then measure:

```DAX
Previous Month Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(Dates2[Date])
)
```

will try to find:

```text
December of previous period
```

---

# 🎯 Two Possible Outcomes

---

# Case 1: December Data Exists in Model

Example data:

| Month | Sales |
|------|------|
| Dec 2025 | 2500 |
| Jan 2026 | 3000 |

Then January row returns:

```text
2500
```

Because previous month of Jan 2026 = Dec 2025.

---

# Case 2: No December Data Exists

If your data starts only from:

```text
Jan 2026
```

No Dec 2025 available.

Then January row returns:

```text
Blank
```

(Not zero)

---

# 📊 Example Table Visual

| Month | Total Sales | Previous Month Sales |
|------|------------|----------------------|
| Jan | 3000 | Blank |
| Feb | 3600 | 3000 |
| Mar | 4000 | 3600 |

(If no December data)

---

# 🔹 Why Blank?

Because Power BI found no previous month rows to calculate.

---

# 🔹 If You Want Zero Instead of Blank

Use:

```DAX
Previous Month Sales Safe =
COALESCE(
    [Previous Month Sales],
    0
)
```

---

# 📊 Then Result

| Month | Previous Month Sales Safe |
|------|----------------------------|
| Jan | 0 |
| Feb | 3000 |

---

# 📌 Important Understanding

```text
PREVIOUSMONTH does not mean previous visible row.
It means previous calendar month from Date table.
```

So January checks December.

---

# 🎯 Golden Rule

```text
If previous month data exists → returns value
If not exists → returns Blank
```
---

# 🔹 Part 4: Year-over-Year Growth %

```DAX
YoY Growth % =
VAR CurrentSales = [Total Sales]
VAR LastYear = [Previous Year Sales]
RETURN
DIVIDE(CurrentSales - LastYear, LastYear)
```

---

# 📊 Example

```text
(46000 - 40000) / 40000 = 15%
```

---

# 🔹 Part 5: How to Use in Report

## KPI Cards

Create cards for:

```text
Total Sales
Previous Month Sales
MoM Growth %
Previous Year Sales
YoY Growth %
```

---

## Table Visual

Add:

```text
Dates2[Month Name]
Total Sales
Previous Month Sales
MoM Growth %
```

---

# 🔹 Part 6: Real Company Uses

## Sales

```text
This month vs last month
```

## Finance

```text
This year vs last year
```

## Banking

```text
Transaction growth %
```

## HR

```text
Hiring trend vs last quarter
```

---

# 🔹 Part 7: Common Beginner Mistakes

## Blank previous month ❌

If no earlier month exists.

---

## Divide by zero ❌

Use DIVIDE() instead of /.

---

## Wrong date relationship ❌

Need proper Dates2 table.

---

# 🔹 Part 8: Interview Questions

## Q: How do you compare sales with previous month?

Use CALCULATE with PREVIOUSMONTH().

---

## Q: Why use VAR in growth formulas?

Makes formulas cleaner and reusable.

---

# 🧪 Practice Tasks

Create:

```DAX
Previous Month Sales
Previous Year Sales
MoM Growth %
YoY Growth %
```

---

# 📌 Golden Rule

```text
Current number alone is weak.
Comparison creates insight.
```

---

# 🚀 Next Lesson

# Phase 4 Lesson 3 — Running Total / Moving Average

You’ll learn:

✅ Cumulative sales  
✅ Trend smoothing  
✅ Better line charts

Say:

```text
Next Lesson
```