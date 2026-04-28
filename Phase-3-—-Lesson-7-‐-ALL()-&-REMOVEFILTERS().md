# 🚀 Power BI Phase 3 — Lesson 7
# ALL() & REMOVEFILTERS() (Simple Version)

---

# 📘 Why This Lesson Matters

Sometimes boss asks:

```text
Show East sales
Also show East % of Total Company Sales
```

If slicer selects East only, normal total also becomes East.

Then % becomes wrong.

We need functions that can:

```text
Ignore filters
Show grand total
Compare part vs whole
```

That is where:

```text
ALL()
REMOVEFILTERS()
```

help.

---

# 🎯 What We Learn

✅ What is ALL()  
✅ What is REMOVEFILTERS()  
✅ How to ignore slicer filters  
✅ How to calculate % of total  
✅ Real examples

---

# 📊 Example Data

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

# 🔹 Part 1: What is ALL()?

Simple meaning:

```text
Remove filters from a table or column
```

---

# 📌 Syntax

```DAX
ALL(TableName)

ALL(TableName[ColumnName])
```

---

# 🔹 Example: Grand Total Sales

```DAX
Grand Total Sales =
CALCULATE(
    [Total Sales],
    ALL(Sales)
)
```

---

# 📘 Meaning

Even if slicer selects:

```text
East
```

This measure still returns:

```text
4300
```

---

# 🔹 Part 2: Sales % of Total

```DAX
Sales % =
DIVIDE(
    [Total Sales],
    CALCULATE(
        [Total Sales],
        ALL(Sales)
    )
)
```

---

# 📊 Example

If East selected:

```text
2700 / 4300 = 62.79%
```

---

# 🔹 Part 3: What is REMOVEFILTERS()?

Same purpose, cleaner wording.

---

# 📌 Syntax

```DAX
REMOVEFILTERS(TableName)

REMOVEFILTERS(TableName[ColumnName])
```

---

# 🔹 Example

```DAX
Grand Total Sales =
CALCULATE(
    [Total Sales],
    REMOVEFILTERS(Sales)
)
```

---

# 📘 Meaning

Ignore filters and give full total.

---

# 🔹 Part 4: ALL vs REMOVEFILTERS

| Function | Meaning |
|--------|--------|
| ALL() | Removes filters |
| REMOVEFILTERS() | Clears filters |

In many cases both give similar result.

---

# 🔹 Part 5: How to Create in Power BI

## Steps

1. Modeling tab  
2. Click:

```text
New Measure
```

3. Paste formula  
4. Press Enter

---

# 🔹 Part 6: Real Company Uses

## Boss asks:

```text
East sales as % of total company sales
```

Use:

```DAX
ALL()
```

---

## Finance asks:

```text
Show total revenue even when region slicer selected
```

Use:

```DAX
REMOVEFILTERS()
```

---

# 🔹 Part 7: Common Beginner Mistake

## Wrong ❌

```text
East selected = total becomes East only
```

Need ALL for company total.

---

# 🧪 Practice Tasks

Create:

```DAX
Grand Total Sales
Sales %
```

Then add Region slicer and test.

---

# 📌 Golden Rule

```text
Current filters giving wrong total?
Use ALL or REMOVEFILTERS.
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 8 — RELATED() & RELATEDTABLE()

You’ll learn:

✅ Bring Region into Sales table  
✅ Count child rows  
✅ Use relationships properly

Say:

```text
Next Lesson
```