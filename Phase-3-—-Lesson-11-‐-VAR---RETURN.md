# 🚀 Power BI Phase 3 — Lesson 11
# VAR / RETURN (Write Clean DAX)

---

# 📘 Why This Lesson Matters

Many beginners write long messy formulas.

Example:

```DAX
Profit % =
DIVIDE(
    SUM(Sales[Sales]) - SUM(Sales[Cost]),
    SUM(Sales[Sales])
)
```

Works, but hard to read.

Better way:

```text
Store values first
Reuse them
Make formulas clean
```

That is where:

```text
VAR
RETURN
```

help.

---

# 🎯 What We Learn

✅ What is VAR  
✅ What is RETURN  
✅ Why use variables  
✅ Cleaner formulas  
✅ Faster understanding  
✅ Real examples

---

# 🔹 Part 1: What is VAR?

Simple meaning:

```text
Temporary storage inside formula
```

You save a value with a name.

Example:

```text
Revenue
Profit
CurrentYearSales
```

---

# 🔹 Part 2: What is RETURN?

Simple meaning:

```text
Final answer to output
```

---

# 📌 Basic Syntax

```DAX
Measure Name =
VAR Name1 = expression
VAR Name2 = expression
RETURN
final_expression
```

---

# 🔹 Part 3: Profit % Example

## Without VAR

```DAX
Profit % =
DIVIDE(
    SUM(Sales[Sales]) - SUM(Sales[Cost]),
    SUM(Sales[Sales])
)
```

---

## With VAR (Better)

```DAX
Profit % =
VAR Revenue = SUM(Sales[Sales])
VAR Cost = SUM(Sales[Cost])
VAR Profit = Revenue - Cost
RETURN
DIVIDE(Profit, Revenue)
```

---

# 📘 Meaning

1. Save Revenue  
2. Save Cost  
3. Calculate Profit  
4. Return Profit %

---

# 🔹 Part 4: Why Better?

```text
Easy to read
Easy to debug
Reuse values
Looks professional
```

---

# 🔹 Part 5: Growth Example

```DAX
Growth % =
VAR CurrentSales = [Total Sales]
VAR LastMonth = [Previous Month Sales]
RETURN
DIVIDE(CurrentSales - LastMonth, LastMonth)
```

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

# 🔹 Part 7: Real Company Uses

## Finance

```text
Revenue
Cost
Margin %
```

## Sales

```text
Current vs Previous Month Growth
```

## HR

```text
Headcount change %
```

---

# 🔹 Part 8: Common Beginner Mistakes

## Forget RETURN ❌

Every VAR formula needs final RETURN.

---

## Bad variable names ❌

Use:

```text
Revenue
Cost
Profit
```

not:

```text
x
y
a1
```

---

## Using same name twice ❌

Use unique variable names.

---

# 🔹 Part 9: Interview Questions

## Q: Why use VAR in DAX?

Improves readability, maintainability, and can improve performance.

---

## Q: What does RETURN do?

Outputs final result using variables.

---

# 🧪 Practice Tasks

Create:

```DAX
Profit Amount
Profit %
Growth %
```

using VAR / RETURN.

---

# 📌 Golden Rule

```text
Long formula becoming ugly?
Use VAR.
Need final result?
Use RETURN.
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 12 — RANKX()

You’ll learn:

✅ Top customers  
✅ Product ranking  
✅ Dynamic leaderboard

Say:

```text
Next Lesson
```