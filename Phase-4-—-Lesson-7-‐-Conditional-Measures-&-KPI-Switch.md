# 🚀 Power BI Phase 4 — Lesson 7
# Conditional Measures & KPI Switch

---

# 📘 Why This Lesson Matters

Business users often ask:

```text
Can I switch between Sales / Profit / Orders?
Can one chart show different KPIs?
Can dashboard be interactive?
```

Instead of creating many charts, use one smart chart.

That is where:

```text
Conditional Measures
KPI Switch
```

help.

---

# 🎯 What We Learn

✅ What is KPI Switch  
✅ How users choose KPI  
✅ Dynamic measures  
✅ Interactive charts  
✅ Executive dashboard design

---

# 📌 Before Starting

You should already have:

```text
Total Sales
Total Profit
Order Count
Basic slicers
```

---

# 🔹 Part 1: What is KPI Switch?

Simple meaning:

```text
User selects what metric to see
```

Example:

Dropdown:

```text
Sales
Profit
Orders
```

Chart changes automatically.

---

# 🔹 Part 2: Create KPI Selector Table

## Steps

1. Home tab  
2. Click:

```text
Enter Data
```

Create table:

| KPI |
|----|
| Sales |
| Profit |
| Orders |

Name it:

```text
KPI Selector
```

Load it.

---

# 🔹 Part 3: Add Slicer

Use slicer visual.

Add:

```text
KPI Selector[KPI]
```

Now user can choose KPI.

---

# 🔹 Part 4: Create Measures

## Example Measures

```DAX
Total Sales = SUM(Sales[Sales])

Total Profit = SUM(Sales[Profit])

Order Count = COUNTROWS(Sales)
```

---

# 🔹 Part 5: Create Dynamic KPI Measure

## Steps

Modeling → New Measure

```DAX
Selected KPI Value =
SWITCH(
    SELECTEDVALUE('KPI Selector'[KPI]),
    "Sales", [Total Sales],
    "Profit", [Total Profit],
    "Orders", [Order Count],
    BLANK()
)
```

---

# 📘 Meaning

If user selects:

```text
Sales
```

Show:

```text
[Total Sales]
```

If selects:

```text
Profit
```

Show profit.

---

# 🔹 Part 6: Use in Chart

## Axis:

```text
Dates2[Month Name]
```

## Values:

```text
Selected KPI Value
```

Now chart changes based on slicer.

---

# 🔹 Part 7: Dynamic Title

```DAX
KPI Title =
SELECTEDVALUE(
    'KPI Selector'[KPI],
    "KPI"
) & " Trend"
```

Example:

```text
Sales Trend
Profit Trend
Orders Trend
```

---

# 🔹 Part 8: Real Company Uses

## Sales Dashboard

```text
Revenue / Units / Margin switch
```

## Banking

```text
Loans / Deposits / Accounts switch
```

## HR

```text
Headcount / Hiring / Attrition switch
```

---

# 🔹 Part 9: Common Beginner Mistakes

## No default value ❌

Use:

```text
"KPI"
```

inside SELECTEDVALUE.

---

## Wrong text spelling ❌

Must match selector values exactly.

---

## Using many visuals ❌

One smart visual is cleaner.

---

# 🔹 Part 10: Interview Questions

## Q: What is KPI Switch in Power BI?

A dynamic measure using slicer selection to switch metrics.

---

## Q: Which function is commonly used?

```DAX
SWITCH()
SELECTEDVALUE()
```

---

# 🧪 Practice Tasks

Create selector for:

```text
Sales
Profit
Orders
```

Build dynamic line chart.

---

# 📌 Golden Rule

```text
Many charts clutter.
One smart chart wins.
```

---

# 🚀 Next Lesson

# Phase 5 — Dashboard Design & Storytelling

You’ll learn:

✅ Layout design  
✅ Executive dashboards  
✅ Better colors / spacing  
✅ Storytelling with charts

Say:

```text
Start Phase 5
```