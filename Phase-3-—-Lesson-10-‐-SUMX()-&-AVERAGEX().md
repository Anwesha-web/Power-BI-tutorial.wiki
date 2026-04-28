# 🚀 Power BI Phase 3 — Lesson 10
# SUMX() & AVERAGEX() (Row by Row Power)

---

# 📘 Why This Lesson Matters

Sometimes normal functions are not enough.

Example:

```text
Need Qty × Price total
Need row profit average
Need weighted calculations
```

If you use only:

```DAX
SUM()
AVERAGE()
```

it may not solve row-based logic.

That is where:

```text
SUMX()
AVERAGEX()
```

help.

---

# 🎯 What We Learn

✅ What is SUMX()  
✅ What is AVERAGEX()  
✅ Why X functions exist  
✅ Row by row calculations  
✅ Real examples

---

# 📊 Example Sales Table

| Order ID | Qty | Price |
|---------|----|------|
| 1001 | 2 | 600 |
| 1002 | 3 | 300 |
| 1003 | 5 | 300 |

---

# 🔹 Part 1: Why Normal SUM Fails

Need total revenue:

```text
Qty × Price for each row, then total
```

Wrong thinking:

```DAX
SUM(Sales[Qty]) * SUM(Sales[Price])
```

This gives wrong answer.

---

# 🔹 Part 2: What is SUMX()?

Simple meaning:

```text
Calculate row by row, then sum results
```

---

# 📌 Syntax

```DAX
SUMX(
    TableName,
    Expression
)
```

---

# 🔹 Revenue Example

```DAX
Revenue =
SUMX(
    Sales,
    Sales[Qty] * Sales[Price]
)
```

---

# 📘 Row by Row Working

| Row | Calculation | Result |
|----|------------|------|
| 1 | 2 × 600 | 1200 |
| 2 | 3 × 300 | 900 |
| 3 | 5 × 300 | 1500 |

Then SUMX totals:

```text
1200 + 900 + 1500 = 3600
```

---

# 🔹 Part 3: What is AVERAGEX()?

Simple meaning:

```text
Calculate row by row, then average results
```

---

# 📌 Syntax

```DAX
AVERAGEX(
    TableName,
    Expression
)
```

---

# 🔹 Example

```DAX
Average Revenue Per Order =
AVERAGEX(
    Sales,
    Sales[Qty] * Sales[Price]
)
```

---

# 📊 Result

```text
(1200 + 900 + 1500) / 3 = 1200
```

---

# 🔹 Part 4: How to Create in Power BI

## Steps

1. Select table:

```text
Sales
```

2. Modeling tab  
3. Click:

```text
New Measure
```

4. Paste formula  
5. Press Enter

---

# 🔹 Part 5: SUM vs SUMX

| Function | Meaning |
|--------|--------|
| SUM() | Add one column |
| SUMX() | Row logic then add |

---

# 📌 Example

```DAX
SUM(Sales[Sales])
```

Adds stored Sales column.

```DAX
SUMX(Sales, Sales[Qty] * Sales[Price])
```

Creates calculation per row first.

---

# 🔹 Part 6: Real Company Uses

## Retail

```text
Qty × Price revenue
```

## Finance

```text
Units × Cost
```

## Logistics

```text
Distance × Rate
```

## HR

```text
Hours × Rate
```

---

# 🔹 Part 7: Common Beginner Mistake

## Wrong ❌

```DAX
SUM(Qty) * SUM(Price)
```

## Correct ✅

```DAX
SUMX(Table, Qty * Price)
```

---

# 🔹 Part 8: Interview Questions

## Q: Why use SUMX instead of SUM?

SUMX evaluates an expression row by row before summing.

---

## Q: What does X mean?

Iterator function. It loops through rows.

---

# 🧪 Practice Tasks

Create:

```DAX
Revenue
Average Revenue Per Order
```

---

# 📌 Golden Rule

```text
Need row-by-row formula first?
Use X functions.
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 11 — VAR / RETURN

You’ll learn:

✅ Cleaner formulas  
✅ Reuse calculations  
✅ Easier debugging

Say:

```text
Next Lesson
```