# 🚀 Power BI Phase 3 — Lesson 5
# Filter Context vs Row Context (The Secret of DAX)

---

# 📘 Why This Lesson Matters

Many beginners say:

```text
Same formula… different result. Why?
```

Example:

```DAX
Total Sales = SUM(Sales[Sales])
```

Sometimes shows:

```text
4300
```

Sometimes:

```text
2100
```

Sometimes:

```text
700
```

Why?

Because of:

```text
Filter Context
Row Context
```

This is one of the most important Power BI concepts.

---

# 🎯 In This Lesson You Will Learn

✅ What is Filter Context  
✅ What is Row Context  
✅ Difference simply  
✅ How slicers affect measures  
✅ Why columns behave differently  
✅ Real examples

---

# 🔹 Part 1: What is Filter Context?

Filter Context means:

```text
Current filters applied to data
```

Examples:

- Slicer = Year 2026  
- Chart bar = January only  
- Table row = Customer Ravi  
- Page filter = Region East

These filters change measure results.

---

# 📊 Example Data

| Customer | Month | Sales |
|---------|------|------|
| Ravi | Jan | 1200 |
| Neha | Jan | 900 |
| Ravi | Feb | 1500 |
| Amit | Feb | 700 |

Measure:

```DAX
Total Sales = SUM(Sales[Sales])
```

---

# 🔥 Result Changes by Filter Context

## No filters

```text
4300
```

## Month = Jan

```text
2100
```

## Customer = Ravi

```text
2700
```

## Month = Feb and Customer = Amit

```text
700
```

Same measure. Different context.

---

# 🎯 Easy Meaning

```text
Filter Context = What portion of data Power BI is looking at right now
```

---

# 🔹 Part 2: What is Row Context?

Row Context means:

```text
Current row being processed
```

Used mostly in:

- Calculated Columns  
- Iterators like SUMX, AVERAGEX

---

# 📊 Example Column

Create column:

```DAX
Tax = Sales[Sales] * 0.10
```

Power BI reads each row:

Row 1:

```text
1200 × 10% = 120
```

Row 2:

```text
900 × 10% = 90
```

That is Row Context.

---

# 🎯 Easy Meaning

```text
Row Context = Power BI thinking row by row
```

---

# 🔹 Part 3: Biggest Difference

| Concept | Filter Context | Row Context |
|--------|---------------|------------|
| Used in | Measures | Columns |
| Focus | Group of rows | Current row |
| Triggered by | Filters, visuals, slicers | Formula processing |
| Example | Jan sales only | Tax for row 1 |

---

# 🔥 Real Visual Example

## Table Visual

| Customer | Total Sales |
|---------|------------|
| Ravi | 2700 |
| Neha | 900 |
| Amit | 700 |

Why different totals?

Each row creates filter context:

```text
Customer = Ravi
Customer = Neha
Customer = Amit
```

---

# 🔹 Part 4: Why Measures Feel Magical

Measure:

```DAX
Total Sales = SUM(Sales[Sales])
```

On Card visual:

```text
4300
```

On Ravi row:

```text
2700
```

On Jan chart bar:

```text
2100
```

Same formula.

Different filter context.

---

# 🔹 Part 5: Common Beginner Mistake

## Thinking measure is broken ❌

Actually:

```text
Context changed
```

---

# 🔹 Part 6: How to Remember Forever

```text
Column asks:
What is this row value?

Measure asks:
What is result for currently filtered data?
```

---

# 🔹 Part 7: Practice Tasks

Create:

```DAX
Total Sales = SUM(Sales[Sales])
```

Then test:

1. Card visual  
2. Table by Customer  
3. Chart by Month  
4. Add Region slicer

Watch result change.

---

# 🔹 Part 8: Interview Question

## Q: What is Filter Context?

### Answer:

The set of filters applied by visuals, slicers, rows, or page/report filters that determine what data a measure calculates over.

---

## Q: What is Row Context?

### Answer:

The current row being evaluated in a calculated column or iterator function.

---

# 📌 Golden Rule

```text
Measures respond to filter context.
Columns calculate in row context.
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 6 — CALCULATE() Function (King of DAX)

You’ll learn:

✅ Most powerful DAX function  
✅ Change filter context manually  
✅ Sales for East only  
✅ Last year sales  
✅ Custom KPI logic

Say:

```text
Next Lesson
```