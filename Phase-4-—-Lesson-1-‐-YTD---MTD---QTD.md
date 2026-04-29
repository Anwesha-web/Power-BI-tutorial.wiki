# 🚀 Power BI Phase 4 — Lesson 1
# YTD / MTD / QTD (Most Important Business Measures)

---

# 📘 Why This Lesson Matters

Almost every company asks time-based questions:

```text
How much sales this year so far?
How much sales this month so far?
How much sales this quarter so far?
Compare with last year?
```

These are core KPI measures.

That is where:

```text
YTD
MTD
QTD
```

help.

---

# 🎯 What We Learn

✅ What is YTD  
✅ What is MTD  
✅ What is QTD  
✅ How to create in Power BI  
✅ Real examples  
✅ Where companies use them

---

# 📌 Important Before Starting

You should already have:

```text
Dates2 table
Marked as Date Table
Relationship: Dates2[Date] → Sales[Date]
Total Sales measure
```

---

# 🔹 Part 1: What is YTD?

YTD means:

```text
Year To Date
```

Meaning:

```text
From Jan 1 till selected/current date
```

---

# 📊 Example

If today is March 15:

| Month | Sales |
|------|------|
| Jan | 1000 |
| Feb | 1500 |
| Mar | 2000 |

YTD:

```text
1000 + 1500 + 2000 = 4500
```

---

# 🔹 Part 2: Create YTD Measure

## Steps

1. Modeling tab  
2. Click:

```text
New Measure
```

3. Paste:

```DAX
YTD Sales =
TOTALYTD(
    [Total Sales],
    Dates2[Date]
)
```

4. Press Enter

---

# 🔹 Part 3: What is MTD?

MTD means:

```text
Month To Date
```

Meaning:

```text
From first day of current month till selected/current date
```

---

# 📊 Example

If today is March 15:

| Date Range | Sales |
|----------|------|
| Mar 1 to Mar 15 | 900 |

MTD:

```text
900
```

---

# 🔹 Part 4: Create MTD Measure

```DAX
MTD Sales =
TOTALMTD(
    [Total Sales],
    Dates2[Date]
)
```

---

# 🔹 Part 5: What is QTD?

QTD means:

```text
Quarter To Date
```

Meaning:

```text
From first day of current quarter till selected/current date
```

---

# 📊 Example

If today is May:

Quarter:

```text
Apr + May + Jun = Q2
```

QTD:

```text
Apr sales + May sales till date
```

---

# 🔹 Part 6: Create QTD Measure

```DAX
QTD Sales =
TOTALQTD(
    [Total Sales],
    Dates2[Date]
)
```

---

# 🔹 Part 7: How to Use in Report

## Card Visuals

Create 3 cards:

```text
YTD Sales
MTD Sales
QTD Sales
```

---

## Table Visual

Add:

```text
Dates2[Month Name]
Total Sales
YTD Sales
```

See running yearly growth.

---

# 🔹 Part 8: Real Company Uses

## Sales Team

```text
YTD Revenue Target
MTD Sales Progress
```

## Finance

```text
Quarter closing numbers
```

## Banking

```text
YTD transactions
```

## HR

```text
QTD hiring count
```

---

# 🔹 Part 9: Common Beginner Mistakes

## No Date Table ❌

These functions need proper calendar table.

---

## Wrong relationship ❌

Dates2 must connect to Sales date.

---

## Month Name sorted badly ❌

Sort by month number.

---

# 🔹 Part 10: Interview Questions

## Q: What is YTD?

Cumulative total from start of year to selected date.

---

## Q: Difference YTD vs MTD?

YTD = whole year till date.  
MTD = current month till date.

---

## Q: Why use Date Table?

Required for proper time intelligence.

---

# 🧪 Practice Tasks

Create:

```DAX
YTD Sales
MTD Sales
QTD Sales
```

Use them in cards.

---

# 📌 Golden Rule

```text
Need till-date business KPI?
Use YTD / MTD / QTD.
```

---

# 🚀 Next Lesson

# Phase 4 Lesson 2 — Previous Month / Previous Year / Growth %

You’ll learn:

✅ Compare current vs previous month  
✅ Compare vs last year  
✅ Growth % formulas

Say:

```text
Next Lesson
```