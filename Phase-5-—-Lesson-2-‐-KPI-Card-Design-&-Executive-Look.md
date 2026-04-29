# 🚀 Power BI Phase 5 — Lesson 2
# KPI Card Design & Executive Look

---

# 📘 Why This Lesson Matters

KPI cards are usually the first thing people see.

If cards look weak:

```text
Dashboard feels amateur
Important numbers get ignored
Executives lose interest
```

Good KPI cards create:

```text
Instant understanding
Premium feel
Fast decisions
```

---

# 🎯 What We Learn

✅ What makes a strong KPI card  
✅ Number formatting  
✅ Growth indicators  
✅ Color logic  
✅ Layout tips  
✅ Executive style design

---

# 🔹 Part 1: What is KPI Card?

Simple meaning:

```text
A visual showing one key metric
```

Examples:

```text
Total Sales
Profit
Orders
Growth %
Target %
```

---

# 🔹 Part 2: Best KPI Row Structure

Use top row with 3 to 6 cards.

Example:

```text
Sales | Profit | Orders | Growth %
```

Keep equal size and spacing.

---

# 🔹 Part 3: Card Elements

Strong card should contain:

```text
Metric Name
Main Number
Comparison / Change
Small subtitle (optional)
```

---

# 📊 Example

```text
Total Sales
₹ 4.3M
▲ +12% vs Last Month
```

---

# 🔹 Part 4: Number Formatting

Use readable numbers.

Instead of:

```text
4300000
```

Use:

```text
4.3M
```

Instead of:

```text
125000
```

Use:

```text
125K
```

---

# 🔹 How in Power BI

Measure formatting:

```text
Model view → Select measure → Format
```

Choose:

```text
Currency
Thousands separator
Decimal places
Display units (Auto/K/M)
```

---

# 🔹 Part 5: Growth Indicator

Create growth measure:

```DAX
MoM Growth %
```

Show:

```text
▲ Positive
▼ Negative
```

---

# Example

```DAX
Growth Arrow =
IF(
    [MoM Growth %] >= 0,
    "▲",
    "▼"
)
```

---

# 🔹 Part 6: Color Logic

Use:

```text
Green = good
Red = bad
Amber = warning
```

---

# Example

```DAX
Growth Color =
IF(
    [MoM Growth %] >= 0,
    "#008000",
    "#FF0000"
)
```

Apply with conditional formatting.

---

# 🔹 Part 7: Executive Design Tips

Use:

```text
Rounded corners
Soft shadow
Consistent fonts
Enough padding
Large number
Smaller label
```

---

# 🔹 Part 8: Real Company Example

## CFO Dashboard

Cards:

```text
Revenue
Gross Margin
Profit %
Cash Flow
```

Each card shows trend vs previous month.

---

# 🔹 Part 9: Common Beginner Mistakes

## Too many decimals ❌

Use:

```text
12.4%
```

not:

```text
12.438732%
```

---

## Long labels ❌

Use short names.

---

## Random colors ❌

Use business meaning colors.

---

## Huge card count ❌

Focus top metrics only.

---

# 🔹 Part 10: Interview Questions

## Q: What makes a good KPI card?

Clear label, readable number, comparison trend, clean design.

---

## Q: Why conditional colors?

Quick visual understanding of performance.

---

# 🧪 Practice Tasks

Create cards for:

```text
Total Sales
Profit
Orders
MoM Growth %
```

Add arrows/colors.

---

# 📌 Golden Rule

```text
KPI card should be understood in 2 seconds.
```

---

# 🚀 Next Lesson

# Phase 5 Lesson 3 — Slicers, Filters & Navigation Design

You’ll learn:

✅ Better slicer placement  
✅ Buttons  
✅ Easy page navigation  
✅ User-friendly reports

Say:

```text
Next Lesson
```