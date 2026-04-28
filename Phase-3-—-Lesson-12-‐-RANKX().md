# 🚀 Power BI Phase 3 — Lesson 12
# RANKX() (Top Customers / Product Ranking)

---

# 📘 Why This Lesson Matters

Businesses often ask:

```text
Top 5 customers
Best selling products
Highest revenue region
Lowest performing branch
```

For this we need ranking.

That is where:

```text
RANKX()
```

helps.

---

# 🎯 What We Learn

✅ What is RANKX()  
✅ Syntax  
✅ Rank customers by sales  
✅ ASC vs DESC  
✅ Dense vs Skip ties  
✅ Real examples

---

# 📊 Example Customer Sales

| Customer | Sales |
|---------|------|
| Ravi | 2700 |
| Neha | 900 |
| Amit | 1500 |
| John | 700 |

---

# 🔹 Part 1: What is RANKX()?

Simple meaning:

```text
Give rank based on expression
```

Example:

```text
Highest sales = Rank 1
Second highest = Rank 2
```

---

# 📌 Syntax

```DAX
RANKX(
    table,
    expression,
    [value],
    [order],
    [ties]
)
```

---

# 📘 Meaning of Arguments

## table

Who to rank.

```text
All customers
All products
All regions
```

## expression

Based on what value.

```text
[Total Sales]
```

## order

```text
DESC = highest first
ASC = lowest first
```

## ties

```text
Skip
Dense
```

---

# 🔹 Part 2: Rank Customers by Sales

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

# 📊 Result

| Customer | Sales | Rank |
|---------|------|-----|
| Ravi | 2700 | 1 |
| Amit | 1500 | 2 |
| Neha | 900 | 3 |
| John | 700 | 4 |

---

# 🔹 Part 3: Why Use ALL()?

Without ALL():

Current filters may rank only visible rows.

With ALL():

```text
Rank against full customer list
```

---

# 🔹 Part 4: ASC Example

```DAX
Lowest Rank =
RANKX(
    ALL(Customers[Customer Name]),
    [Total Sales],
    ,
    ASC
)
```

Now lowest sales gets Rank 1.

---

# 🔹 Part 5: Ties Example

## Data

| Customer | Sales |
|---------|------|
| Ravi | 2700 |
| Amit | 1500 |
| Neha | 1500 |

---

## Dense

```text
1,2,2,3
```

## Skip

```text
1,2,2,4
```

---

# 🔹 Part 5.1: Product Ranking Example

## Data

| Product | Sales |
|--------|------|
| Laptop | 5000 |
| Mouse | 2200 |
| Keyboard | 2200 |
| Monitor | 1800 |

---

## Formula

```DAX
Product Rank =
RANKX(
    ALL(Products[Product Name]),
    [Total Sales],
    ,
    DESC,
    Dense
)
```

---

## Result

| Product | Sales | Rank |
|--------|------|-----|
| Laptop | 5000 | 1 |
| Mouse | 2200 | 2 |
| Keyboard | 2200 | 2 |
| Monitor | 1800 | 3 |

---

# 🔹 Part 6: How to Create in Power BI

## Steps

1. Modeling tab  
2. Click:

```text
New Measure
```

3. Paste formula  
4. Press Enter

---

# 🔹 Part 7: Use in Table Visual

Add:

```text
Customer Name
Total Sales
Customer Rank
```

Sort by Rank ascending.

---

# 🔹 Part 8: Real Company Uses

## Sales

```text
Top customers
Top products
Top regions
```

## HR

```text
Top performing teams
```

## Banking

```text
Top branches by revenue
```

---

# 🔹 Part 9: Common Beginner Mistakes

## Ranking without ALL ❌

Ranks only filtered rows.

---

## Using wrong order ❌

Need highest first?

Use:

```text
DESC
```

---

## Ranking column instead of measure ❌

Prefer ranking by measure like:

```text
[Total Sales]
```

---

# 🔹 Part 10: Interview Questions

## Q: What is RANKX()?

Returns ranking of rows based on an expression.

---

## Q: Why use ALL with RANKX?

To rank against complete dataset, not only filtered rows.

---

# 🧪 Practice Tasks

Create:

```DAX
Customer Rank
Product Rank
Region Rank
```

---

# 📌 Golden Rule

```text
Need Top N or leaderboard?
Use RANKX().
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 13 — Debugging DAX Basics

You’ll learn:

✅ Why formulas fail  
✅ How to test measures  
✅ Blank vs Error issues  
✅ Troubleshooting like pro

Say:

```text
Next Lesson
```