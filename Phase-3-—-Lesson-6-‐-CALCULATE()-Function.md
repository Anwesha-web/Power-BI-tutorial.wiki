# 🚀 Power BI Phase 3 — Lesson 6
# CALCULATE() Function (King of DAX)

---

# 📘 Why This Lesson Matters

Many Power BI users know:

```DAX
SUM(Sales[Sales])
```

But strong analysts know:

```DAX
CALCULATE()
```

This is one of the most powerful DAX functions.

It allows you to:

✅ Change filters manually  
✅ Create custom KPIs  
✅ Calculate East region sales  
✅ Calculate last year sales  
✅ Ignore slicers when needed  
✅ Build advanced measures

---

# 🎯 In This Lesson You Will Learn

✅ What CALCULATE does  
✅ Syntax explained  
✅ Filter context change  
✅ Real business examples  
✅ How to create measures step-by-step

---

# 🔹 Part 1: What is CALCULATE?

Simple meaning:

```text
Calculate result after applying new filters
```

Think:

```text
Normal measure = calculate on current filters
CALCULATE = calculate after changing filters
```

---

# 📊 Example Data

| Customer | Region | Sales |
|---------|--------|------|
| Ravi | East | 1200 |
| Neha | West | 900 |
| Amit | East | 1500 |
| John | North | 700 |

---

# 🔹 Part 2: Normal Total Sales

```DAX
Total Sales = SUM(Sales[Sales])
```

Result:

```text
4300
```

---

# 🔹 Part 3: East Region Sales

```DAX
East Sales =
CALCULATE(
    [Total Sales],
    Sales[Region] = "East"
)
```

---

# 📊 Result

```text
1200 + 1500 = 2700
```

---

# 🎯 Meaning

Even if report has many regions, this measure specifically calculates East only.

---

# 🔹 Part 4: West Region Sales

```DAX
West Sales =
CALCULATE(
    [Total Sales],
    Sales[Region] = "West"
)
```

Result:

```text
900
```

---

# 🔹 Part 5: Syntax Explained

```DAX
CALCULATE(
    expression,
    filter1,
    filter2
)
```

## expression