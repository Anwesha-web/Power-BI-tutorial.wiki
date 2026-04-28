# 🚀 Power BI Phase 3 — Lesson 4
# Measures vs Columns (Most Important DAX Foundation)

---

# 📘 Why This Lesson Matters

Many beginners create wrong things in Power BI because they don’t know:

```text
When to create Column?
When to create Measure?
```

This causes:

❌ Slow reports  
❌ Wrong totals  
❌ Duplicate logic  
❌ Confusion in interviews

---

# 🎯 In This Lesson You Will Learn

✅ What is Column  
✅ What is Measure  
✅ Difference clearly  
✅ When to use each  
✅ Real examples  
✅ Interview questions

---

# 🔹 Part 1: What is a Column?

A Column stores value **for every row**.

Example Sales table:

| Order ID | Sales |
|---------|------|
| 1001 | 1200 |
| 1002 | 900 |
| 1003 | 1500 |

If we create:

```DAX
Tax = Sales[Sales] * 0.10
```

Result:

| Order ID | Sales | Tax |
|---------|------|----|
| 1001 | 1200 | 120 |
| 1002 | 900 | 90 |
| 1003 | 1500 | 150 |

📌 Stored row by row.

---

# 🔹 Part 2: What is a Measure?

A Measure calculates result **when needed**.

Example:

```DAX
Total Sales = SUM(Sales[Sales])
```

Result:

```text
3600
```

If slicer changes, result changes automatically.

---

# 🔥 Easy Memory Trick

```text
Column = Stored data
Measure = Calculated answer
```

---

# 🔹 Part 3: Real Difference

| Topic | Column | Measure |
|------|--------|--------|
| Stored in table | Yes | No |
| Row by row | Yes | No |
| Changes with filter | Usually No | Yes |
| Use in slicer | Yes | No |
| Use in Axis | Yes | Usually No |
| Use in Card visual | Sometimes | Best use |

---

# 🔹 Part 4: How to Create Column

## Steps

1. Select table  
2. Modeling tab  
3. Click:

```text
New Column
```

4. Formula:

```DAX
Profit = Sales[Sales] - Sales[Cost]
```

Press Enter

---

# 🔹 Part 5: How to Create Measure

## Steps

1. Select table  
2. Modeling tab  
3. Click:

```text
New Measure
```

4. Formula:

```DAX
Total Sales = SUM(Sales[Sales])
```

Press Enter

---

# 🔹 Part 6: When to Use Column

Use Column when you need:

✅ Category labels  
✅ Row-level logic  
✅ Sorting fields  
✅ Slicers  
✅ Relationships  
✅ Static calculations

Examples:

```DAX
Month Name
Profit per row
Region Group
Risk Flag
```

---

# 🔹 Part 7: When to Use Measure

Use Measure when you need:

✅ Totals  
✅ Averages  
✅ Growth %  
✅ Rankings  
✅ YTD  
✅ Dynamic KPIs

Examples:

```DAX
Total Sales
Avg Sales
YTD Sales
Profit %
Top Customer Rank
```

---

# 🔥 Example with Filter

If slicer selects January:

## Column Tax

Still same row values.

## Measure Total Sales

Changes to January total only.

---

# 🔹 Part 8: Common Beginner Mistake

## Wrong ❌

Create column:

```DAX
Total Sales = SUM(Sales[Sales])
```

This repeats total on every row.

---

## Correct ✅

Create as Measure.

---

# 🔹 Part 9: Interview Questions

## Q: Difference between Column and Measure?

### Answer:

Column stores row-level data in memory. Measure calculates aggregated results dynamically based on filter context.

---

## Q: Can measure be used in slicer?

### Answer:

Usually no. Slicers need columns.

---

## Q: Which is faster?

### Answer:

Depends on use case, but unnecessary columns increase model size.

---

# 🔹 Part 10: Practice Tasks

Create Column:

```DAX
Discount = Sales[Sales] * 0.05
```

Create Measure:

```DAX
Average Sales = AVERAGE(Sales[Sales])
```

Create Measure:

```DAX
Max Sales = MAX(Sales[Sales])
```

---

# 📌 Golden Rule

```text
If each row needs value = Column
If report needs answer = Measure
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 5 — Filter Context vs Row Context

You’ll finally understand:

✅ Why same formula gives different result  
✅ How slicers affect measures  
✅ Why DAX feels magical/confusing

Say:

```text
Next Lesson
```