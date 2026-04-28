# 🚀 Power BI Phase 3 — Lesson 8
# RELATED() & RELATEDTABLE() (Very Simple)

---

# 📘 Why This Lesson Matters

In Power BI, data usually comes in multiple tables.

Example:

## Customers Table

| Customer ID | Customer Name | Region |
|------------|--------------|-------|
| C101 | Ravi | East |
| C102 | Neha | West |

## Sales Table

| Order ID | Customer ID | Sales |
|---------|------------|------|
| 1001 | C101 | 1200 |
| 1002 | C102 | 900 |
| 1003 | C101 | 1500 |

Sometimes you need:

```text
Bring Region into Sales table
Count orders per customer
Use connected tables properly
```

That is where:

```text
RELATED()
RELATEDTABLE()
```

help.

---

# 🎯 What We Learn

✅ What is RELATED()  
✅ What is RELATEDTABLE()  
✅ Parent vs Child tables  
✅ Step-by-step examples  
✅ Real company usage

---

# 🔹 Part 1: What is RELATED()?

Simple meaning:

```text
Bring one value from connected parent table
```

Use when:

```text
You are in child table
Need value from parent table
```

---

# 📌 Example

We are in:

```text
Sales table
```

Need:

```text
Region from Customers table
```

---

# 📌 Syntax

```DAX
RELATED(TableName[ColumnName])
```

---

# 🔹 Create Region Column in Sales Table

## Steps

1. Select:

```text
Sales
```

2. Modeling tab  
3. Click:

```text
New Column
```

4. Paste:

```DAX
Region = RELATED(Customers[Region])
```

5. Press Enter

---

# 📊 Result in Sales Table

| Order ID | Customer ID | Sales | Region |
|---------|------------|------|-------|
| 1001 | C101 | 1200 | East |
| 1002 | C102 | 900 | West |
| 1003 | C101 | 1500 | East |

---

# 📘 Meaning

Power BI uses relationship:

```text
Sales[Customer ID] → Customers[Customer ID]
```

and fetches matching Region.

---

# 🔹 Part 2: What is RELATEDTABLE()?

Simple meaning:

```text
Get related child rows
```

Use when:

```text
You are in parent table
Need child rows/count
```

---

# 📌 Example

We are in:

```text
Customers table
```

Need:

```text
How many sales/orders each customer has
```

---

# 📌 Syntax

```DAX
RELATEDTABLE(TableName)
```

---

# 🔹 Create Order Count in Customers Table

## Steps

1. Select:

```text
Customers
```

2. Modeling tab  
3. Click:

```text
New Column
```

4. Paste:

```DAX
Order Count =
COUNTROWS(
    RELATEDTABLE(Sales)
)
```

5. Press Enter

---

# 📊 Result

| Customer Name | Order Count |
|--------------|------------|
| Ravi | 2 |
| Neha | 1 |

---

# 📘 Meaning

Power BI checks all Sales rows linked to each customer.

---

# 🔹 Part 3: Easy Memory Trick

```text
RELATED() = Parent → Child column fetch

RELATEDTABLE() = Parent asks child rows
```

---

# 🔹 Part 4: Real Company Uses

## Banking

```text
Bring branch name into transaction table
```

## Retail

```text
Bring category into sales table
```

## HR

```text
Count employees under each manager
```

---

# 🔹 Part 5: Common Errors

## Error: No relationship ❌

Need proper relationship first.

---

## Wrong direction confusion ❌

Remember:

```text
RELATED() uses many-to-one path
```

---

# 🔹 Part 6: Interview Questions

## Q: What is RELATED()?

Fetches a single value from a related table.

---

## Q: What is RELATEDTABLE()?

Returns child rows related to current parent row.

---

## Q: Difference?

```text
RELATED = bring one column value
RELATEDTABLE = bring related rows/table
```

---

# 🧪 Practice Tasks

Create:

```DAX
Region in Sales
Order Count in Customers
```

---

# 📌 Golden Rule

```text
Need one value from connected table? RELATED()

Need related rows/count? RELATEDTABLE()
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 9 — LOOKUPVALUE()

You’ll learn:

✅ VLOOKUP style logic  
✅ Fetch values by matching key  
✅ When no relationship exists

Say:

```text
Next Lesson
```