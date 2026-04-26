# 🚀 Power BI Phase 3 — Lesson 1  
# Data Modeling Fundamentals (Relationships, Star Schema, Fact vs Dimension)

---

# 📘 Why Data Modeling Matters

Many beginners import tables and build charts immediately.

Then problems happen:

❌ Wrong totals  
❌ Duplicate counts  
❌ Filters not working  
❌ Slow dashboards  
❌ Confusing fields everywhere

Good **Data Modeling** fixes this.

---

# 🎯 In This Lesson You Will Learn

✅ What is Data Modeling  
✅ Relationships  
✅ Fact Table  
✅ Dimension Table  
✅ Star Schema  
✅ One-to-Many  
✅ Single vs Both filter direction  
✅ Common mistakes

---

# 📌 What is Data Modeling?

It means organizing multiple tables so they work together logically.

Example:

```text
Sales table
Customer table
Product table
Date table
```

Connected using keys.

---

# 🏢 Real Company Example

A company stores:

## Transactions

| Order ID | Date | Customer ID | Product ID | Sales |
|---------|------|------------|-----------|------|

## Customers

| Customer ID | Customer Name | Region |

## Products

| Product ID | Product Name | Category |

## Dates

| Date | Month | Quarter | Year |

These tables are related.

---

# 🔹 What is a Fact Table?

Large table containing measurable transactions.

Examples:

- Sales
- Orders
- Payments
- Clicks
- Tickets

---

# 📊 Example Fact Table

| Order ID | Customer ID | Product ID | Date | Sales |
|---------|------------|-----------|------|------|
| 1001 | C101 | P01 | 01-Jan | 120