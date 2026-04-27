# 🚀 Power BI Phase 3 — Lesson 2  
# Cardinality, Many-to-Many & Cross Filter Direction Deep Dive

---

# 📘 Why This Lesson Matters

After creating relationships, Power BI asks:

```text
Cardinality?
Cross Filter Direction?
```

If chosen wrongly:

❌ Wrong totals  
❌ Filters fail  
❌ Duplicate values  
❌ Slow dashboards  
❌ Confusing reports

---

# 🎯 In This Lesson You Will Learn

✅ What is Cardinality  
✅ One-to-One  
✅ One-to-Many  
✅ Many-to-One  
✅ Many-to-Many  
✅ Cross Filter Direction  
✅ Best practices

---

# 📌 What is Cardinality?

Cardinality means:

```text
How many matching rows exist between two tables
```

---

# 🔹 Type 1: One-to-One (1:1)

One row matches one row.

## Example

### Employees

| Emp ID | Name |
|------|------|
| E101 | Ravi |
| E102 | Neha |

### Salary Master

| Emp ID | Salary |
|------|------|
| E101 | 50000 |
| E102 | 60000 |

Each ID appears once in both tables.

---

# 🔹 Type 2: One-to-Many (1:*)

Most common type.

One row in dimension matches many rows in fact table.

## Example

### Customers

| Customer ID | Name |
|------------|------|
| C101 | Ravi |

### Sales

| Order ID | Customer ID | Sales |
|---------|------------|------|
| 1001 | C101 | 1200 |
| 1002 | C101 | 900 |

One customer has many orders.

---

# 🔹 Type 3: Many-to-One (*:1)

Same as above, opposite direction.

If From table = Sales, To table = Customers:

```text
Many-to-One
```

Same logic.

---

# 🔹 Type 4: Many-to-Many (*:*)

Many rows on both sides.

## Example

### Students

| Student |
|--------|
| Ravi |
| Neha |

### Courses

| Course |
|------|
| Excel |
| SQL |

A student can take many courses.  
A course can have many students.

Need bridge table often.

---

# ⚠️ Why Many-to-Many Risky?

❌ Duplicate totals  
❌ Ambiguous filters  
❌ Harder DAX  
❌ Performance issues

Use only when needed.

---

# 📘 What is Cross Filter Direction?

Controls:

```text
Which table can filter the other table
```

---

# 🔹 Single Direction ✅ Best

```text
Customers → Sales
Products → Sales
Dates → Sales
```

Dimension filters Fact.

---

# 🔹 Both Direction

```text
Customers ↔ Sales
```

Used only special cases.

---

# ⚠️ Risks of Both

❌ Circular paths  
❌ Wrong totals  
❌ Slow model

---

# 📊 Real Example

If slicer:

```text
Region = East
```

Then:

```text
Customers → Sales
```

Sales visuals show East only.

---

# 🏢 Real Company Examples

## Retail

```text
Customer (1) → Sales (*)
Product (1) → Sales (*)
Date (1) → Sales (*)
```

## Banking

```text
Branch (1) → Transactions (*)
Customer (1) → Accounts (*)
```

---

# 💼 Interview Questions

## Q: What is Cardinality?

### Answer:

Defines uniqueness/matching rows between related tables.

---

## Q: Best relationship in Star Schema?

### Answer:

One-to-Many from Dimension to Fact.

---

## Q: Why avoid Many-to-Many?

### Answer:

Can create duplicate aggregations and complex filtering.

---

## Q: Single vs Both?

### Answer:

Single preferred. Both only when required.

---

# 🧪 Practice Tasks

1. Check Customer → Sales relationship type  
2. Check Product → Sales relationship type  
3. Change Cross Filter to Single  
4. Test slicers  
5. Observe Many-to-Many warning if duplicates created

---

# 📌 Golden Rule

```text
Most good Power BI models =
One-to-Many + Single Direction
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 3 — Date Table & Time Intelligence Setup

You’ll learn:

✅ Calendar table  
✅ Year / Month columns  
✅ Mark as Date Table  
✅ YTD / MTD / Previous Month logic

Say:

```text
Next Lesson
```