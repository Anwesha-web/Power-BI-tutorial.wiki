# 🚀 Power BI Phase 3 — Lesson 13
# Debugging DAX Basics (Fix Errors Like a Pro)

---

# 📘 Why This Lesson Matters

Many beginners think:

```text
My formula is wrong
Power BI is broken
DAX is confusing
```

But most issues are small and fixable.

Examples:

```text
Blank result
Wrong total
Error message
Repeating values
Measure not changing with slicer
```

This lesson teaches how to troubleshoot calmly.

---

# 🎯 What We Learn

✅ Why DAX formulas fail  
✅ How to test measures  
✅ Blank vs Error  
✅ Wrong totals  
✅ Filter issues  
✅ Real debugging steps

---

# 🔹 Part 1: Most Common Problems

## 1. Syntax Error

```DAX
SUM(Sales[Sales]
```

Missing bracket.

---

## 2. Wrong Table / Column Name

```DAX
SUM(Sale[Amount])
```

Actual table is:

```text
Sales
```

---

## 3. Blank Result

Usually:

```text
No matching data
Filter removed rows
Relationship issue
```

---

## 4. Wrong Total

Often caused by:

```text
Need SUMX instead of SUM
Wrong context
```

---

# 🔹 Part 2: Read Error Messages

Examples:

## Cannot find name

Means typo in table/measure.

---

## Multiple values supplied

Using column where single value expected.

---

## Circular dependency

Formula depends on itself indirectly.

---

# 🔹 Part 3: Best Debug Method

Break formula into smaller parts.

---

## Example Problem Formula

```DAX
Growth % =
DIVIDE(
    [Total Sales] - [Previous Month Sales],
    [Previous Month Sales]
)
```

Not working?

Test separately:

```DAX
Test 1 = [Total Sales]

Test 2 = [Previous Month Sales]
```

Then identify which part fails.

---

# 🔹 Part 4: Use Card Visual for Testing

Create Card visuals for:

```text
Total Sales
Previous Month Sales
YTD Sales
```

Check numbers one by one.

Very effective.

---

# 🔹 Part 5: Blank vs Zero

## Blank

```text
No value returned
```

## Zero

```text
Value exists and equals 0
```

---

## Convert Blank to Zero

```DAX
Safe Sales =
COALESCE([Total Sales], 0)
```

---

# 🔹 Part 6: Relationship Problems

If measure looks wrong:

Check Model View.

Questions:

```text
Tables connected?
Correct columns joined?
One-to-many correct?
Date table connected?
```

---

# 🔹 Part 7: Filter Context Problems

Measure changes unexpectedly?

Check:

```text
Slicer selected?
Page filter active?
Visual filter active?
```

---

# 🔹 Part 8: Wrong Totals Example

## Wrong Thinking

```DAX
SUM(Sales[Qty]) * SUM(Sales[Price])
```

## Correct

```DAX
Revenue =
SUMX(
    Sales,
    Sales[Qty] * Sales[Price]
)
```

---

# 🔹 Part 9: Use VAR for Debugging

```DAX
Profit % =
VAR Revenue = [Total Sales]
VAR Cost = [Total Cost]
RETURN
DIVIDE(Revenue - Cost, Revenue)
```

Easy to inspect logic.

---

# 🔹 Part 10: Real Company Examples

## Boss says:

```text
Why East sales changed?
```

Check slicers.

---

## Finance says:

```text
Grand total wrong
```

Check row logic / SUMX.

---

## Dashboard blank after refresh

Check relationships / data load.

---

# 🔹 Part 11: Interview Questions

## Q: How do you debug DAX?

Break formula into smaller measures, validate filters, relationships, and intermediate outputs.

---

## Q: Why measure returns blank?

Missing data, filters, or no matching context.

---

# 🔹 Part 12: Practice Tasks

Fix these:

```DAX
SUM(Sales[Sales]
```

```DAX
SUM(Sale[Sales])
```

```DAX
SUM(Sales[Qty]) * SUM(Sales[Price])
```

---

# 📌 Golden Rule

```text
When DAX fails:
Check syntax
Check names
Check relationships
Check filters
Test step by step
```

---

# 🚀 Next Lesson

# Phase 4 — Advanced KPI Measures & Time Intelligence

You’ll learn:

✅ YTD / MTD / QTD  
✅ Previous Year  
✅ Growth %  
✅ Running totals  
✅ KPI dashboards

Say:

```text
Start Phase 4
```