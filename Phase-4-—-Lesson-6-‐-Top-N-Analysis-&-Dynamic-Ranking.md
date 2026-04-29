# 🚀 Power BI Phase 4 — Lesson 6
# Top N Analysis & Dynamic Ranking

---

# 📘 Why This Lesson Matters

Business users constantly ask:

```text
Show top 5 customers
Show top 10 products
Show worst performing branches
Only top items in chart
```

Instead of showing hundreds of rows, show the most important ones.

That is where:

```text
Top N
Ranking
Dynamic filtering
```

help.

---

# 🎯 What We Learn

✅ Top N filtering  
✅ Dynamic ranking with RANKX()  
✅ Top customers chart  
✅ Top products table  
✅ Best practices

---

# 📌 Before Starting

You should already know:

```text
Total Sales
RANKX()
Basic visuals
```

---

# 🔹 Part 1: What is Top N?

Simple meaning:

```text
Show only highest N records
```

Example:

```text
Top 5 customers by sales
```

---

# 📊 Example Data

| Customer | Sales |
|---------|------|
| Ravi | 2700 |
| Amit | 1500 |
| Neha | 900 |
| John | 700 |
| Sara | 650 |
| Kiran | 500 |

Top 3:

```text
Ravi
Amit
Neha
```

---

# 🔹 Part 2: Create Customer Rank Measure

## Steps

1. Modeling tab  
2. Click:

```text
New Measure
```

3. Paste:

```DAX
Customer Rank =
RANKX(
    ALL(Customers[Customer Name]),
    [Total Sales],
    ,
    DESC,
    Dense
)
```

---

# 🔹 Part 3: Show Top 5 in Table Visual

Add fields:

```text
Customer Name
Total Sales
Customer Rank
```

Then in Filters pane:

```text
Customer Rank <= 5
```

Now only Top 5 customers shown.

---

# 🔹 Part 4: Direct Visual Top N Filter

## Steps

1. Select chart/table  
2. Filters pane  
3. Add:

```text
Customer Name
```

4. Change filter type:

```text
Top N
```

5. Show items:

```text
Top 5
```

6. By value:

```text
Total Sales
```

7. Apply filter

---

# 🔹 Part 5: Top Products Example

| Product | Sales |
|--------|------|
| Laptop | 5000 |
| Mouse | 2200 |
| Keyboard | 1800 |
| Monitor | 1500 |

Show:

```text
Top 3 Products
```

Same method.

---

# 🔹 Part 6: Worst Performing Items

Use:

```text
Bottom N
```

or rank ASC.

---

## Example

```DAX
Lowest Rank =
RANKX(
    ALL(Customers[Customer Name]),
    [Total Sales],
    ,
    ASC,
    Dense
)
```

---

# 🔹 Part 7: Real Company Uses

## Sales

```text
Top customers
Top SKUs
Worst branches
```

## Banking

```text
Top revenue branches
Lowest performing zones
```

## HR

```text
Top teams by performance
```

---

# 🔹 Part 8: Common Beginner Mistakes

## Ranking without ALL ❌

Only visible rows ranked.

---

## Wrong sort order ❌

Need top values?

```text
DESC
```

---

## Forget Apply Filter ❌

Top N filter needs apply.

---

# 🔹 Part 9: Interview Questions

## Q: How do you show Top 10 customers?

Use Top N visual filter or RANKX with filter.

---

## Q: Why use RANKX instead of sorting?

RANKX creates reusable ranking logic.

---

# 🧪 Practice Tasks

Create:

```DAX
Customer Rank
Product Rank
Top 5 Customer Table
Top 3 Product Chart
```

---

# 📌 Golden Rule

```text
Too many rows confuse.
Top N highlights action.
```

---

# 🚀 Next Lesson

# Phase 4 Lesson 7 — Conditional Measures & KPI Switch

You’ll learn:

✅ User selects Revenue / Profit / Orders  
✅ Dynamic KPI selector  
✅ Interactive dashboards

Say:

```text
Next Lesson
```