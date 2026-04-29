# 🚀 Power BI Phase 4 — Lesson 5
# Dynamic Titles & Smart KPI Cards

---

# 📘 Why This Lesson Matters

Executives don’t want boring static dashboards.

They ask:

```text
Show selected region in title
Show current month KPI
Highlight growth green/red
Make dashboard feel smart
```

This lesson makes reports professional.

---

# 🎯 What We Learn

✅ Dynamic Titles  
✅ Titles changing with slicers  
✅ KPI Cards  
✅ Up / Down indicators  
✅ Color logic  
✅ Executive dashboard polish

---

# 📌 Before Starting

You should already have:

```text
Total Sales
MoM Growth %
Region slicer
Basic card visuals
```

---

# 🔹 Part 1: What is Dynamic Title?

Simple meaning:

```text
Title changes based on filter selection
```

Example:

If Region = East

```text
East Sales Dashboard
```

If Region = West

```text
West Sales Dashboard
```

---

# 🔹 Part 2: Create Region Title Measure

## Steps

1. Modeling tab  
2. Click:

```text
New Measure
```

3. Paste:

```DAX
Dashboard Title =
"Sales Dashboard - " &
SELECTEDVALUE(
    Customers[Region],
    "All Regions"
)
```

---

# 📊 Result

| Slicer Selection | Title |
|-----------------|------|
| East | Sales Dashboard - East |
| West | Sales Dashboard - West |
| None | Sales Dashboard - All Regions |

---

# 🔹 Part 3: Apply Title to Visual

## Steps

1. Select chart/card visual  
2. Format pane  
3. Title → fx button  
4. Format by:

```text
Field value
```

5. Based on field:

```text
Dashboard Title
```

---

# 🔹 Part 4: Smart KPI Card

Use Card visual with:

```text
Total Sales
```

Then second card:

```text
MoM Growth %
```

---

# 🔹 Part 5: Arrow Indicator Measure

```DAX
Growth Arrow =
IF(
    [MoM Growth %] >= 0,
    "▲ Growth",
    "▼ Decline"
)
```

---

# 📊 Example

| Growth % | Arrow |
|--------|------|
| 12% | ▲ Growth |
| -5% | ▼ Decline |

---

# 🔹 Part 6: Color Logic Measure

```DAX
Growth Color =
IF(
    [MoM Growth %] >= 0,
    "#008000",
    "#FF0000"
)
```

---

# 🔹 How to Apply

1. Select KPI card  
2. Data label / Callout value color  
3. fx button  
4. Field value  
5. Choose:

```text
Growth Color
```

---

# 🔹 Part 7: Current Month KPI Title

```DAX
Current Month Title =
"Sales for " &
FORMAT(
    MAX(Dates2[Date]),
    "MMMM YYYY"
)
```

Example:

```text
Sales for March 2026
```

---

# 🔹 Part 8: Real Company Uses

## Sales Head Dashboard

```text
Revenue - East Region
Growth vs Last Month
```

## Banking Dashboard

```text
Loans Dashboard - North Zone
```

## HR Dashboard

```text
Hiring Status - Q1 2026
```

---

# 🔹 Part 9: Common Beginner Mistakes

## Multiple slicer values ❌

SELECTEDVALUE may show blank.

Use default:

```text
All Regions
```

---

## Hardcoded titles ❌

Use dynamic measures.

---

## Too many colors ❌

Use simple green/red logic.

---

# 🔹 Part 10: Interview Questions

## Q: What is dynamic title?

A title driven by DAX measure that changes with filter context.

---

## Q: How to color KPI based on growth?

Use conditional formatting with a color measure.

---

# 🧪 Practice Tasks

Create:

```DAX
Dashboard Title
Growth Arrow
Growth Color
Current Month Title
```

Apply to cards/charts.

---

# 📌 Golden Rule

```text
Static dashboard informs.
Dynamic dashboard impresses.
```

---

# 🚀 Next Lesson

# Phase 4 Lesson 6 — Top N Analysis & Dynamic Ranking

You’ll learn:

✅ Top 5 customers  
✅ Top products by slicer  
✅ Dynamic leaderboards

Say:

```text
Next Lesson
```