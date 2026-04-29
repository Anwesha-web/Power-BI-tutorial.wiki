# 🚀 Power BI Phase 4 — Lesson 3
# Running Total / Moving Average

---

# 📘 Why This Lesson Matters

Businesses often ask:

```text
How much sales accumulated so far?
What is the smooth trend over time?
How are we progressing month by month?
```

Current month sales alone is not enough.

We need:

```text
Running Total
Moving Average
```

---

# 🎯 What We Learn

✅ What is Running Total  
✅ What is Moving Average  
✅ How to create in Power BI  
✅ Why companies use them  
✅ Better trend charts

---

# 📌 Before Starting

You should already have:

```text
Dates2 table
Marked as Date Table
Relationship with Sales
Total Sales measure
```

---

# 🔹 Part 1: What is Running Total?

Simple meaning:

```text
Keep adding values over time
```

---

# 📊 Example Monthly Sales

| Month | Sales |
|------|------|
| Jan | 1000 |
| Feb | 1500 |
| Mar | 2000 |

Running Total:

| Month | Running Total |
|------|--------------|
| Jan | 1000 |
| Feb | 2500 |
| Mar | 4500 |

---

# 🔹 Part 2: Create Running Total Measure

## Steps

1. Modeling tab  
2. Click:

```text
New Measure
```

3. Paste:

```DAX
Running Total =
CALCULATE(
    [Total Sales],
    FILTER(
        ALL(Dates2[Date]),
        Dates2[Date] <= MAX(Dates2[Date])
    )
)
```

4. Press Enter

---

# 📘 Meaning

For each row/month:

```text
Take all dates up to current date
Then sum sales
```

---

# 🔹 Part 3: What is Moving Average?

Simple meaning:

```text
Average of recent periods
```

Used to smooth spikes.

---

# 📊 Example 3-Month Average

| Month | Sales |
|------|------|
| Jan | 1000 |
| Feb | 3000 |
| Mar | 2000 |

Average:

```text
(1000 + 3000 + 2000) / 3 = 2000
```

---

# 🔹 Part 4: Create 3-Month Moving Average

```DAX
Moving Avg 3 Month =
AVERAGEX(
    DATESINPERIOD(
        Dates2[Date],
        MAX(Dates2[Date]),
        -3,
        MONTH
    ),
    [Total Sales]
)
```

---

# 📘 Meaning

Take last 3 months ending current row date, then average sales.

---

# 🔹 Part 5: How to Use in Report

## Line Chart

### Axis:

```text
Dates2[Month Name]
```

### Values:

```text
Total Sales
Running Total
Moving Avg 3 Month
```

---

# 📊 Result

```text
Sales line = ups and downs
Running total = rising curve
Moving average = smoother trend
```

---

# 🔹 Part 6: Real Company Uses

## Sales

```text
Cumulative target progress
```

## Finance

```text
Revenue trend smoothing
```

## Banking

```text
Transaction growth trend
```

## HR

```text
Monthly hiring trend average
```

---

# 🔹 Part 7: Common Beginner Mistakes

## Wrong sort order ❌

Sort Month Name by Month Number.

---

## No Date Table ❌

Needed for time functions.

---

## Expect moving average on first month ❌

Needs enough prior months.

---

# 🔹 Part 8: Interview Questions

## Q: What is Running Total?

Cumulative sum over time.

---

## Q: Why use Moving Average?

To smooth volatility and show trend direction.

---

# 🧪 Practice Tasks

Create:

```DAX
Running Total
Moving Avg 3 Month
```

Add line chart.

---

# 📌 Golden Rule

```text
Current month shows point.
Running total shows journey.
Moving average shows trend.
```

---

# 🚀 Next Lesson

# Phase 4 Lesson 4 — Contribution % / Market Share %

You’ll learn:

✅ Region share of total sales  
✅ Product contribution  
✅ Pie chart logic

Say:

```text
Next Lesson
```