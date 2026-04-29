# 🚀 Power BI Phase 4 — Lesson 4
# Contribution % / Market Share %

---

# 📘 Why This Lesson Matters

Businesses often ask:

```text
Which region contributes most sales?
What % of total comes from each product?
Which branch has highest share?
What is market share by brand?
```

Raw sales numbers alone are not enough.

We need:

```text
Contribution %
Share %
Part of Total %
```

---

# 🎯 What We Learn

✅ What is Contribution %  
✅ How to calculate share of total  
✅ Region / Product examples  
✅ How to use in charts  
✅ Real company use cases

---

# 📌 Before Starting

You should already have:

```text
Total Sales measure
Basic understanding of CALCULATE()
ALL() / REMOVEFILTERS()
```

---

# 🔹 Part 1: What is Contribution %?

Simple meaning:

```text
How much one part contributes to full total
```

---

# 📊 Example Region Sales

| Region | Sales |
|-------|------|
| East | 2700 |
| West | 900 |
| North | 700 |

Grand Total:

```text
4300
```

---

# 🔹 Part 2: Formula Logic

For East:

```text
2700 / 4300 = 62.79%
```

For West:

```text
900 / 4300 = 20.93%
```

For North:

```text
700 / 4300 = 16.28%
```

---

# 🔹 Part 3: Create Measure

## Steps

1. Modeling tab  
2. Click:

```text
New Measure
```

3. Paste:

```DAX
Sales Contribution % =
DIVIDE(
    [Total Sales],
    CALCULATE(
        [Total Sales],
        ALL(Sales)
    )
)
```

4. Press Enter

---

# 📘 Meaning

Numerator:

```text
Current selected row sales
```

Denominator:

```text
Grand total sales ignoring filters
```

---

# 🔹 Part 4: Use in Table Visual

Add:

```text
Region
Total Sales
Sales Contribution %
```

---

# 📊 Result

| Region | Sales | Contribution % |
|-------|------|---------------|
| East | 2700 | 62.79% |
| West | 900 | 20.93% |
| North | 700 | 16.28% |

---

# 🔹 Part 5: Product Share Example

Same formula works by Product table row context.

| Product | Sales | Share % |
|--------|------|--------|
| Laptop | 5000 | 55% |
| Mouse | 2200 | 24% |
| Keyboard | 1800 | 21% |

---

# 🔹 Part 6: Use in Pie / Donut Chart

## Legend:

```text
Region
```

## Values:

```text
Total Sales
```

## Tooltip:

```text
Sales Contribution %
```

---

# 🔹 Part 7: Real Company Uses

## Sales

```text
Top region contribution
```

## FMCG

```text
Brand market share
```

## Banking

```text
Branch revenue share
```

## HR

```text
Department headcount %
```

---

# 🔹 Part 8: Common Beginner Mistakes

## Denominator filtered too ❌

Then every row becomes:

```text
100%
```

Need:

```text
ALL()
```

---

## Using normal divide operator ❌

Use:

```DAX
DIVIDE()
```

Safer.

---

# 🔹 Part 9: Interview Questions

## Q: How do you calculate contribution % in Power BI?

Current value divided by grand total using CALCULATE with ALL.

---

## Q: Why use ALL()?

To remove row/filter context from denominator.

---

# 🧪 Practice Tasks

Create:

```DAX
Sales Contribution %
Product Share %
Region Share %
```

---

# 📌 Golden Rule

```text
Big number shows size.
Contribution % shows importance.
```

---

# 🚀 Next Lesson

# Phase 4 Lesson 5 — Dynamic Titles & Smart KPI Cards

You’ll learn:

✅ Titles changing with slicers  
✅ KPI arrows/colors  
✅ Executive dashboard polish

Say:

```text
Next Lesson
```